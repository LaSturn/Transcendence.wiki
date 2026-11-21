# Tournament results, from the final to the chain

*Maintained by sedto. This page follows one result through four services: gamesvc, the backend, Redis and blockchain-service. The code is in `backend/src/tournaments/`, `backend/src/redis/`, `backend/src/guards/internal.guard.ts`, `backend/prisma/schema.prisma`, `gamesvc/internalapi/` and `blockchain-service/src/`.*

## In short

gamesvc runs the tournament itself. It asks the backend to create the tournament when 4 players are found, and later sends the result of the final. If a player doesn't confirm they're ready, it asks the backend to cancel instead.

The backend owns the `Tournament` table. It checks the result, saves it, and then sends a single signal through Redis.

Redis passes that signal to whoever is listening at that moment, which is blockchain-service. It doesn't keep a copy.

blockchain-service checks the signal and writes the result on the chain. That part is on the [[Blockchain]] page.

![From a finished tournament to the blockchain](assets/tournament-to-blockchain.svg)

---

## 1. gamesvc talks to the backend

gamesvc calls three backend routes. They're internal: they only work from inside Docker, and they need the shared secret in the `X-Internal-Secret` header. gamesvc waits at most 5 seconds for an answer.

| When | Call | What the backend does |
|---|---|---|
| 4 players are found | `POST /internal/tournaments` | creates the row (`IN_PROGRESS`) and answers `201 { "id": "<uuid>" }` |
| a player fails the ready check | `POST /internal/tournaments/:id/cancel` | marks it `CANCELLED`, answers 200 |
| the final is over | `POST /internal/tournaments/:id/finish` with `{ player1: {id, score}, player2: {id, score} }` | marks it `FINISHED`, sends the Redis signal, answers 200 |

If creating the tournament fails, gamesvc puts the 4 players back in the queue. A tournament never starts without its row in the database.

From outside, nginx answers 404 on anything under `/api/internal`, whatever the letter case.

---

## 2. What the `finish` route checks

![POST /internal/tournaments/:id/finish](assets/finish-route.svg)

The checks run in this order, and the first one that fails stops everything:

| | Check | If it fails |
|---|---|---|
| 1 | the `X-Internal-Secret` header matches `INTERNAL_SECRET` | 401 Invalid internal secret |
| 2 | `:id` is a UUID | 400 uuid is expected |
| 3 | the body has `player1` and `player2`, each with a whole number `id` of at least 1 and a whole number `score` of at least 0, both at most 2147483647 (the largest PostgreSQL integer), and nothing else | 400, with the field that's wrong |
| 4 | the tournament exists | 404 Tournament doesn't exist |
| 5 | it's still in progress | 409 Tournament is finished, or is cancelled |
| 6 | two different players, and no tie | 400 Wrong id or result |
| 7 | both players exist | 400 Wrong player id |

If everything is fine, the backend:

1. updates the row: `FINISHED`, both players, both scores, the winner (the higher score) and the time. The update only goes through if the row is still `IN_PROGRESS` at that very moment: if two calls arrive together (two `finish`, or a `finish` and a `cancel`), only the first one wins and the other gets 409 Tournament is no longer in progress;
2. sends the signal on Redis (section 4).

If Redis fails at that point, the backend only logs it. The result is already saved, and gamesvc still gets its 200.

We tried every one of these refusals on the running stack on 2026-11-21, and each answered as described.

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
  // player1, player2 and winner are links to User
}
```

We only store the final: the two finalists, their scores and the winner. The earlier matches aren't kept.

The player columns stay empty until the tournament is finished, because the row is created before anyone knows who will reach the final.

The UUID is also the tournament's id on the chain. It never repeats, so a reset database can't produce an id that's already on the chain.

What each call does depending on the current status:

| Call | When `IN_PROGRESS` | When `FINISHED` | When `CANCELLED` |
|---|---|---|---|
| `finish` | becomes `FINISHED` and sends the signal | 409 | 409 |
| `cancel` | becomes `CANCELLED` | 409 | 200, nothing changes |

The table was added in the migrations `20261105101806_add_tournament` and `20261112162406_add_tournament_cancelled`.

---

## 4. The Redis signal

![Redis pub/sub: one signal, no storage](assets/redis-pubsub.svg)

The backend and blockchain-service never call each other. They only share a Redis channel called `tournament_events`.

This uses Redis pub/sub. When the backend publishes a message, Redis hands it once to every client listening on the channel at that moment, and then forgets it. There's no queue and no history. Our other use of Redis is different: the set `site_online_users`, which holds who's online, is real stored data.

The message looks like this:

```json
{ "type": "tournament_finished",
  "tournament_id": "3f2b8c1e-9a4d-4e7b-8c21-5d6e7f8a9b0c",
  "player_1": { "id": 1, "username": "alice", "score": 3 },
  "player_2": { "id": 2, "username": "bob",   "score": 1 } }
```

The backend adds the usernames from the `User` table, because the contract stores the name each player had when they played.

A few things worth knowing:

- The backend publishes after saving to the database. So a result is always in PostgreSQL first.
- If Redis is down when the backend publishes, the backend logs `Could not publish the tournament result`. The tournament stays `FINISHED`.
- If Redis goes down, blockchain-service reconnects and listens again on its own. It logs the outage once.
- If blockchain-service is down when the message is sent, the message is lost. See the known limits on the [[Blockchain]] page.

When blockchain-service receives a message, it checks it again:

| The message | What happens |
|---|---|
| has a `type` other than `tournament_finished` | ignored without a word, the channel may carry other events one day |
| isn't JSON, has no `type`, or its `tournament_id` isn't a UUID | rejected and logged as `message rejected (<reason>)` |
| has a player whose `id` isn't a positive whole number, whose `username` is empty or longer than 32 characters, or whose `score` doesn't fit the contract | rejected, the contract couldn't store it |
| has the same player twice, or a tie | rejected, the contract would refuse it anyway |
| is fine | logged as `tournament <id> finished: alice 3 - 1 bob` and queued for writing |

The backend already refuses ties and duplicate players, so why check again? Because anything inside the Docker network can publish on Redis, not just the backend.

---

## 5. Trying it yourself

```bash
C="docker compose --env-file infra/.env -f infra/docker-compose.yml"

# Is blockchain-service listening? 1 means yes, 0 means a message now would be lost
$C exec redis redis-cli PUBSUB NUMSUB tournament_events

# Watch the signals live, in a second terminal
$C exec redis redis-cli SUBSCRIBE tournament_events

# The last tournaments in the database
$C exec db psql -U transcendence -d transcendence \
  -c 'select id, status, "player1Id", score1, score2, "player2Id", "winnerId", "finishedAt" from "Tournament" order by "createdAt" desc limit 5'

# Follow what blockchain-service does with a result
$C logs -f blockchain-service
```

You can also send a signal by hand, without playing a tournament. Careful: if `WALLET_PRIVATE_KEY` is set, this writes a real result on our contract, forever. Without the key, the service only logs it:

```bash
$C exec redis redis-cli PUBLISH tournament_events \
  '{"type":"tournament_finished","tournament_id":"<uuid>","player_1":{"id":1,"username":"alice","score":3},"player_2":{"id":2,"username":"bob","score":1}}'
```

`redis-cli` answers with the number of listeners that got it.

*See also: [[Blockchain]], [[Infrastructure]], [[Redis]], [[DATABASE]]*
