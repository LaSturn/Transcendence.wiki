# Game Engine and Server

This document describes how a Pong session moves from the browser to the Go
game service, how online matches are simulated, and how matchmaking and
tournaments are coordinated.

## Architecture at a glance

The project has two gameplay paths:

- **Online and tournament matches:** `gamesvc` is authoritative. It receives
  player input, simulates the match, determines scores and winners, and sends
  state snapshots to both browsers.
- **AI matches:** the Phaser client simulates the match and AI opponent locally.
  It opens a game-service WebSocket to register the player's in-game presence,
  but the Go service does not simulate the AI match.

Relevant source files:

| File | Responsibility |
|---|---|
| `frontend/src/features/game/game/game.ts` | Phaser scene, local AI game, rendering and browser input |
| `frontend/src/features/game/socket/socket.ts` | Browser WebSocket message types, dispatch and input sending |
| `gamesvc/main.go` | Redis startup check and HTTP routes |
| `gamesvc/ws/websockets.go` | JWT-authenticated WebSocket session, mode routing and client message reading |
| `gamesvc/matchmaking/matchManager.go` | Active sessions, random queue, private rooms, matches and disconnect handling |
| `gamesvc/engine/gameloop.go` | Authoritative match tick, countdown and win condition |
| `gamesvc/models/gameModels.go` | Match, player, action, scene and game-state structures |
| `gamesvc/models/gameModels-utils.go` | Physics, collision detection, input application and WebSocket output |
| `gamesvc/matchmaking/tournamentManager.go` | Tournament queue, ready check, bracket and final result |
| `gamesvc/internalapi/backendClient.go` | Internal HTTP calls to create, cancel and finish backend tournaments |

## Starting the game service

At startup, `gamesvc/main.go` verifies that the configured tournament size is
valid and that Redis responds to `PING`. The service exits if either check
fails. It then exposes:

- `GET /game/health` for the health check.
- `GET /game/ws` for the WebSocket connection.

The service listens on port `8080` inside the container. NGINX proxies those
routes to `gamesvc`; it also forwards the WebSocket upgrade headers. The browser
connects through the same site origin, using `wss:` on HTTPS and `ws:` on HTTP.

## WebSocket session and mode selection

The browser connects to `/game/ws?mode=<mode>`, optionally with `room=<code>`
for a private online room. The WebSocket handler:

1. Reads the `jwt` cookie and verifies its HMAC signature with `JWT_SECRET`.
   The numeric `sub` claim becomes the player's ID; the client cannot choose
   the server-side player ID.
2. Registers one active WebSocket session per player ID. A duplicate session
   is rejected.
3. Routes the session according to `mode`:

| Mode | Server behavior |
|---|---|
| `online` without `room` | Adds the player to the random 1v1 queue. The first player waits; the next player is paired with them. |
| `online` with `room` | Creates or joins a private two-player room. Room codes are trimmed, limited to 1–12 ASCII letters/digits, and normalized to uppercase. |
| `ai` | Adds the player ID to Redis `ingame_users`. The Phaser client runs the match locally. |
| `tournament` | Adds the player to the tournament queue. The configured tournament size is currently 4. |

For private rooms, the first player waits until another player joins. An
additional player is rejected once both room slots are occupied.

## Client input protocol

For online and tournament matches, the browser sends a JSON message when the
requested paddle direction changes:

```json
{ "direction": "up", "seq": 1 }
```

`direction` is `up`, `down`, or `stop`; `seq` is a monotonically increasing
sequence number for that client session. When the browser loses focus, becomes
hidden, or is leaving the page, it sends `stop` to avoid leaving a paddle moving.

The server reads each message in the receive loop in
`gamesvc/ws/websockets.go` with `websocket.JSON.Receive`. It overwrites the
message's player ID with the authenticated session's ID. Tournament ready
responses use the `actions` field instead:

```json
{ "actions": "tournament_accept", "tournament_id": "<uuid>" }
```

The handler routes those accept/decline messages to the tournament manager.
Other messages are offered to the player's current match only while that match
is playing.

`Match.AcceptLatestAction` stores at most one pending action per player. It
rejects an action whose sequence is not greater than that player's last
accepted sequence. Since the game loop consumes this map once per tick, a burst
of input messages is reduced to the newest direction rather than building an
unbounded gameplay-input queue. `ApplyPlayerAction` maps the three supported
directions to paddle movement; an unknown direction sets the paddle to `stop`.

## Authoritative online game loop

When two players are paired, `MatchManager` creates a match, initializes its
scene, associates both players with it, and starts `engine.RunGameLoop` in a
goroutine. Tournament matches use the same scene and game loop.

The game loop:

1. Sends each client its assigned side (`left` or `right`).
2. Sends a three-second countdown.
3. Runs on a 60 Hz ticker with a fixed physics delta of `1/60` second.
4. On each tick, applies each player's latest input, advances the scene,
   broadcasts the new state, and checks whether the match has ended.
5. After a goal, sends goal notifications and starts another three-second
   countdown unless the goal ended the match.

The server stops the loop when the match is finished or its quit channel is
closed. It sends `game_over` with the winner, final scores, and reason. In a
tournament match, the winner ID is also sent on the match's completion channel
so the bracket manager can advance.

### Arena and physics

The server scene uses an `800 × 600` coordinate space:

- Each paddle is `10 × 60`, starts centered vertically, and moves at 400
  coordinate units per second.
- The ball is `10 × 10`, starts at the arena center, and begins at speed 250.
- Paddle movement is clamped so it cannot leave the top or bottom of the arena.
- A ball/paddle overlap changes the horizontal direction and sets the vertical
  direction from the impact point on the paddle. Ball speed increases by 50
  per paddle hit, up to 600.
- A top or bottom wall collision reverses the ball's vertical direction.
- Crossing the left or right edge awards a point to the other player. The ball
  and paddles are reset, and ball speed returns to 250.

The first player to reach `MaxScore` (currently 3) wins. If a player disconnects
during an active match, the match manager ends the match and awards the
remaining player a forfeit win.

### State and event messages

The server broadcasts a `state` snapshot to both clients on every game tick.
It contains the paddle Y positions, ball coordinates, scores, and match status.
Other gameplay messages include:

| Message type | Purpose |
|---|---|
| `side` | Assigns the client's left/right side |
| `pause` | Displays the match countdown |
| `state` | Authoritative positions and scores for rendering |
| `goal` | Triggers the goal effect |
| `collision` | Identifies a wall or paddle collision for client-side effects |
| `result` | Legacy win/lose notification |
| `game_over` | Final authoritative winner, scores, and end reason |

The browser uses incoming snapshots to render online and tournament games. It
interpolates between recent snapshots with a short rendering delay to smooth
network timing; that interpolation changes only presentation, not the
authoritative simulation.

## AI mode

AI mode intentionally runs locally in `frontend/src/features/game/game/game.ts`.
Phaser handles the ball, paddles, collisions, scoring, countdown and local AI
behavior. The player controls one paddle and the `ai_opponent` module controls
the other. The client ends the local match when either score reaches 3 and
notifies the React UI of the result.

The AI WebSocket is opened to register the player with the game service and
track `ingame_users` in Redis. Unlike online/tournament play, the client does
not send paddle directions for the server to simulate and does not receive
authoritative game-state snapshots for this local match.

## Matchmaking and presence

`MatchManager` owns the in-memory active-player registry, random queue, and
match registry. It prevents multiple active WebSocket sessions for one player,
starts online matches when a pair is ready, and removes disconnected players
from queues and matches.

Redis set `ingame_users` tracks players considered in a game. Online matches
add both players when started; AI sessions add their player while connected;
tournament participants are added for the bracket and removed at its end. The
backend reads this set to report in-game presence. Redis is not the source of
truth for match scores or tournament results.

## Tournament lifecycle

The tournament size is `TournMaxPlayers` in
`gamesvc/models/tournamentModels.go` (currently 4). The service validates at
startup that it is at least 4 and a power of two.

1. **Queue and creation:** when enough connected players have joined, the
   tournament manager removes a batch from its queue and calls the backend's
   internal `POST /internal/tournaments` endpoint. If creation fails, active
   players are returned to the front of the queue.
2. **Ready check:** the service broadcasts a ready-check message and waits up
   to 15 seconds. Every participant must accept. A decline or disconnect aborts
   that ready check; accepted/remaining connected participants are requeued
   according to the outcome. On timeout, only players who accepted are
   requeued. The service asks the backend to cancel the created tournament.
3. **Bracket:** accepted players are paired into single-elimination rounds.
   Matches in the same round run concurrently, and the next round starts after
   that round's matches complete. With four participants, the rounds are
   semifinals and then a final. With larger valid configurations, the service
   produces the corresponding earlier rounds.
4. **Disconnects:** a player whose opponent disconnected before a non-final
   match advances by a bye. If both players in a pair are gone, that bracket
   slot is empty. If no valid final can be played, the tournament is cancelled.
   A finalist who disconnects before the final forfeits to the active finalist.
5. **Completion:** after a final winner is known, the service notifies connected
   participants and calls the backend's internal
   `POST /internal/tournaments/:id/finish` endpoint with the finalists' IDs and
   scores. The backend records the result and publishes it for the
   blockchain-service. Cancellation and completion calls include the shared
   `INTERNAL_SECRET`.

## Configuration and dependencies

| Variable | Use |
|---|---|
| `JWT_SECRET` | Verifies the browser's JWT cookie |
| `INTERNAL_SECRET` | Authenticates internal tournament calls to the backend |
| `REDIS_ADDR` | Redis address; defaults to `redis:6379` |
| `BACKEND_INTERNAL_URL` | Backend base URL; defaults to `http://backend:3000` |

The service checks Redis at startup. Backend tournament calls use a five-second
HTTP timeout. The `ai` mode and multiplayer presence tracking rely on Redis;
online gameplay state itself is held in the Go service's in-memory match
objects.


# Appendix

[[Render time gaps measurements]]