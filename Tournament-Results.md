# Tournament results — from the final to the chain

*Owner: sedto (P1). Covers the path of a result across 4 services: gamesvc → backend → Redis → blockchain-service. Code: `backend/src/tournaments/`, `backend/src/redis/`, `backend/src/guards/internal.guard.ts`, `backend/prisma/schema.prisma`, `gamesvc/internalapi/`, `blockchain-service/src/`.*

## TL;DR

- **gamesvc** runs the tournament. It asks the backend to **create** the tournament row, then sends the **final's result**, or a **cancel** if a player fails the ready check.
- **backend** owns the `Tournament` table. Its internal route checks the result, saves it (`FINISHED`), then sends **one signal** on Redis.
- **Redis pub/sub** delivers that signal once to whoever listens **right now**: blockchain-service. Nothing is stored in Redis.
- **blockchain-service** validates the signal and writes the result on Avalanche Fuji → see [[Blockchain]].

![From a finished tournament to the blockchain](assets/tournament-to-blockchain.svg)

---

## 1. gamesvc talks to the backend (internal routes)

gamesvc (Go, `internalapi/backendClient.go`) calls three backend routes, with the shared secret in the `X-Internal-Secret` header and a 5 s timeout:

| When | Call | Backend answer |
|---|---|---|
| 4 players found in the tournament queue | `POST /internal/tournaments` | `201 { "id": "<uuid>" }`: the row is created, `IN_PROGRESS` |
| a player fails the ready check | `POST /internal/tournaments/:id/cancel` | `200`, row → `CANCELLED` |
| the final is over | `POST /internal/tournaments/:id/finish` with `{ player1: {id, score}, player2: {id, score} }` | `200`, row → `FINISHED`, then the Redis signal |

If creating the row fails, gamesvc puts the 4 players back in the queue: a tournament never starts without its row.

These routes live on the Docker network only. From outside, nginx answers **404** on anything under `/api/internal` (case-insensitive).

---

## 2. The `finish` route — every check, in order

![POST /internal/tournaments/:id/finish](assets/finish-route.svg)

| # | Check | Where | Refused with |
|---|---|---|---|
| 1 | `X-Internal-Secret` equals `INTERNAL_SECRET` (constant-time comparison) | `InternalGuard` | **401** Invalid internal secret |
| 2 | `:id` is a UUID | `ParseUUIDPipe` | **400** uuid is expected |
| 3 | body: `player1` and `player2`, each `{ id: int ≥ 1, score: int ≥ 0 }`, no other field | DTOs + global `ValidationPipe` (`whitelist`, `forbidNonWhitelisted`) | **400** with the field at fault |
| 4 | the tournament exists | `TournamentsService` | **404** Tournament doesn't exist |
| 5 | it is still `IN_PROGRESS` | `TournamentsService` | **409** Tournament is finished / cancelled |
| 6 | two different players, no tie | `TournamentsService` | **400** Wrong id or result |
| 7 | both users exist | `TournamentsService` | **400** Wrong player id |

Then, in this order:

1. **UPDATE** the row: `status = FINISHED`, both players, both scores, `winnerId` (higher score), `finishedAt = now`.
2. **PUBLISH** the signal on Redis (section 4). If Redis fails, the error is **logged only**: the result is already saved, and gamesvc still gets **200**.

Every refusal above was checked on the running stack on 2026-11-21.

---

## 3. The `Tournament` table

![Life of a Tournament row](assets/tournament-lifecycle.svg)

```prisma
enum TournamentStatus { IN_PROGRESS  FINISHED  CANCELLED }

model Tournament {
  id         String           @id @default(uuid())
  status     TournamentStatus @default(IN_PROGRESS)
  player1Id  Int?             // the two finalists
  player2Id  Int?
  score1     Int?             // the final's score
  score2     Int?
  winnerId   Int?
  createdAt  DateTime         @default(now())
  finishedAt DateTime?
  // player1, player2, winner → User (3 relations)
}
```

- **Only the final is stored**: the 2 finalists, their scores, the winner. Earlier matches are not kept.
- Player columns are empty (`NULL`) until the tournament is finished: the row is created before the final is known.
- The **UUID** is also the tournament's id on the blockchain. It never repeats, even after a database reset, so it can never collide with a result already on-chain.
- Migrations: `20261105101806_add_tournament`, `20261112162406_add_tournament_cancelled`.

| Call | On `IN_PROGRESS` | On `FINISHED` | On `CANCELLED` |
|---|---|---|---|
| `finish` | → `FINISHED` + signal | **409** | **409** |
| `cancel` | → `CANCELLED` | **409** | **200**, nothing changes |

---

## 4. The Redis signal — channel `tournament_events`

![Redis pub/sub: one signal, no storage](assets/redis-pubsub.svg)

The backend and blockchain-service never call each other: they only share a Redis channel.

**How pub/sub works:** `PUBLISH` hands the message to every client subscribed to the channel **at that moment**, once each, then forgets it. There is no queue and no history. That is different from the other Redis use in the project, the set `site_online_users` (online status), which is real stored data.

The message (`RedisService.publishTournamentFinished`):

```json
{ "type": "tournament_finished",
  "tournament_id": "3f2b8c1e-9a4d-4e7b-8c21-5d6e7f8a9b0c",
  "player_1": { "id": 1, "username": "alice", "score": 3 },
  "player_2": { "id": 2, "username": "bob",   "score": 1 } }
```

The backend adds the **usernames** from the `User` table: the contract stores the name at match time, so the record stays readable on the block explorer even if the user renames.

| | |
|---|---|
| Publisher | backend, **after** the database update: a result is always in PostgreSQL first |
| Subscriber | blockchain-service (`src/subscriber.ts`), channel from `TOURNAMENT_CHANNEL` (default `tournament_events`) |
| Redis down when publishing | the backend logs `Could not publish the tournament result`; the row stays `FINISHED` |
| Redis down on the subscriber side | the client reconnects and subscribes again on its own; the outage is logged once |
| blockchain-service down when publishing | **the signal is lost** (see Known limits on [[Blockchain]]) |

What blockchain-service does with each message (`src/message.ts`, `src/handler.ts`):

| Message | Result |
|---|---|
| `type` other than `tournament_finished` | ignored silently: the channel can carry other events |
| not JSON, no `type`, `tournament_id` not a UUID | rejected, logged as `message rejected (<reason>)` |
| player: `id` not a positive integer, `username` empty or longer than 32 characters, `score` not an integer between 0 and 2³²−1 | rejected (the contract types could not store it) |
| same player twice, or a tie | rejected (the contract would revert anyway) |
| valid | logged as `tournament <id> finished: alice 3 - 1 bob`, then queued for writing → [[Blockchain]] |

The backend already refuses ties and duplicate players; blockchain-service checks again because **anything** on the Docker network can publish on Redis.

---

## 5. Try it by hand

```bash
C="docker compose --env-file infra/.env -f infra/docker-compose.yml"

# Is blockchain-service listening? (1 = yes, 0 = a message now would be lost)
$C exec redis redis-cli PUBSUB NUMSUB tournament_events

# Watch the signals live in a second terminal
$C exec redis redis-cli SUBSCRIBE tournament_events

# The table
$C exec db psql -U transcendence -d transcendence \
  -c 'select id, status, "player1Id", score1, score2, "player2Id", "winnerId", "finishedAt" from "Tournament" order by "createdAt" desc limit 5'

# Follow a result through blockchain-service
$C logs -f blockchain-service
```

To send a signal without playing a tournament (**only with blockchain-service pointed at a test contract**):

```bash
$C exec redis redis-cli PUBLISH tournament_events \
  '{"type":"tournament_finished","tournament_id":"<uuid>","player_1":{"id":1,"username":"alice","score":3},"player_2":{"id":2,"username":"bob","score":1}}'
```

`redis-cli` answers with the number of subscribers that received it.

---

*Related: [[Blockchain]] · [[Infrastructure]] · [[Redis]] · [[DATABASE]]*
