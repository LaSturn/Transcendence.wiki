# Infrastructure

*Maintained by sedto. The code lives in `infra/` and the `Makefile`.*

## In short

You start the whole project with one command: `make`. It builds the images, creates the secrets the first time, and starts 7 containers. The site is then on https://localhost:8443.

nginx is the only way in. The other containers (backend, gamesvc, chat-service, blockchain-service, PostgreSQL, Redis) sit on a private Docker network and can't be reached from your machine directly.

Two Docker volumes keep data between restarts: the database and the uploaded avatars. Redis is kept in memory on purpose.

![Infrastructure architecture](assets/infra-architecture.svg)

---

## Getting started

```bash
make
open https://localhost:8443
```

The certificate is self-signed, so your browser will warn you the first time. Accept it once and you're good.

| Command | What it does |
|---|---|
| `make` (or `make all`, `make prod`) | Creates `infra/.env` if it doesn't exist, builds the images, starts everything |
| `make dev` | Starts the existing containers without rebuilding, then the Vite dev server on http://localhost:5173 |
| `make logs` | Shows the logs of every container, live |
| `make clean` (or `make infra-down`) | Stops and removes the containers. Your data stays |
| `make fclean` | Same, but also deletes the database, the avatars and the built images |
| `make re` | `fclean` then `make`: a fresh stack with an empty database |
| `make check` | Lints and builds the frontend, builds chat-service |

---

## The containers

| Service | Built from | Port inside Docker | What it does |
|---|---|---|---|
| nginx | `infra/nginx` (also builds the React app) | 443, published as 8443 | HTTPS, serves the frontend, forwards requests |
| backend | `backend/` (NestJS) | 3000 | REST API: accounts, users, friends, tournaments |
| gamesvc | `gamesvc/` (Go) | 8080 | Pong server, matchmaking, tournaments (WebSocket) |
| chat-service | `chat-service/` (Socket.IO) | 3100 | Private chat and who's online |
| blockchain-service | `blockchain-service/` | 3200 | Writes tournament results on Avalanche, serves them back |
| db | official `postgres` 17 image | 5432 | The database. Only the backend talks to it |
| redis | official `redis` 7.4 image | 6379 | Online status and the tournament signal |

Every container except nginx has a healthcheck, a small command Docker runs to know the service is really ready and not just started. The startup order relies on it:

![Startup order](assets/startup-order.svg)

nginx waits for the backend, gamesvc and chat to be healthy. It doesn't wait for blockchain-service to be healthy, only started: the site works fine without it.

If a container crashes, Docker restarts it (`restart: unless-stopped`). If you stop it yourself, it stays stopped.

---

## How requests are routed

Everything goes through nginx. It decides where a request goes from the start of its URL:

| URL | Goes to | Good to know |
|---|---|---|
| `/` and `/assets/` | the React app | an unknown path gets `index.html`, so React can handle the page |
| `/api/` | backend | nginx removes `/api`: `/api/auth/me` reaches the backend as `/auth/me` |
| `/api/internal/...` | nowhere (404) | these routes are only for gamesvc, from inside Docker |
| `/uploads/` | the avatars volume, read-only | a missing avatar gives a real 404 |
| `/game/ws`, `/game/health` | gamesvc | WebSocket. Any other `/game/...` is a React page |
| `/chat/socket.io/` | chat-service | WebSocket |
| `/blockchain/` | blockchain-service | limited to 10 requests per second per IP (a burst of 20 is tolerated), then 429 |

If you open `http://localhost:8443` instead of `https://`, nginx redirects you (301). Nothing listens on port 80.

nginx looks up the service names while it runs, not only at startup. So if one service is down, nginx still starts, and only that service's URLs fail (502 or 504). When the service comes back, even with a new IP, nginx finds it without a restart.

One detail that bit us: each upstream gets a small shared-memory zone, and nginx needs at least 8 memory pages for it. With `64k`, nginx crashed at startup on machines with 16 KB pages (Asahi Linux, Raspberry Pi 5). The zones are now `1m`.

---

## Showing the microservices during the evaluation

Every service has its own Dockerfile and its own dependencies, and none of them imports another one's code. They talk through nginx, through Redis, or over HTTP inside Docker: gamesvc calls the backend's three internal tournament routes, and chat-service asks the backend whether two users are friends. Only the backend has a database client.

These commands show it live (tested on 2026-11-21):

```bash
C="docker compose --env-file infra/.env -f infra/docker-compose.yml"

# Only nginx is published: it's the only line with "->" (0.0.0.0:8443->443/tcp)
$C ps --format '{{.Service}}  {{.Ports}}'

# Stop the game: the rest keeps working
$C stop gamesvc
curl -sk -o /dev/null -w '%{http_code}\n' https://localhost:8443/api/auth/me       # 204, backend is fine
curl -sk -o /dev/null -w '%{http_code}\n' https://localhost:8443/blockchain/health  # 200, blockchain is fine
curl -sk -o /dev/null -w '%{http_code}\n' https://localhost:8443/game/health        # 504, only the game is down
$C start gamesvc                                                                    # back to 200, no nginx restart

# Rebuild one service without touching the others
$C up -d --build --no-deps chat-service
```

---

## Secrets and configuration

![Secrets and configuration](assets/secrets-config.svg)

The first time you run `make`, it copies `infra/.env.example` to `infra/.env` and fills `JWT_SECRET` and `INTERNAL_SECRET` with random values. After that it never touches the file again, so your secrets and your wallet key stay.

| Variable | Used by | What it's for |
|---|---|---|
| `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB` | db, backend | the database login. The backend gets a `DATABASE_URL` built from them |
| `JWT_SECRET` | backend, gamesvc, chat-service | signs the login cookie. Required: compose won't start without it |
| `INTERNAL_SECRET` | backend, gamesvc | protects the internal routes. Required too |
| `WALLET_PRIVATE_KEY` | blockchain-service | empty means read-only. Only the wallet owner sets it |
| `CONTRACT_ADDRESS`, `CHAIN_ID`, `CONTRACT_START_BLOCK`, `RPC_URL` | blockchain-service | only for development, to use a test contract. Leave empty for the real one |

`infra/.env` is ignored by git, and the CI fails if someone commits a `.env` file. If you need a new secret by hand: `openssl rand -hex 32`.

---

## Where the data lives

![What each make command keeps](assets/data-lifecycle.svg)

- `pgdata` holds the whole database: users, friendships, tournaments and the migrations.
- `avatars_data` holds the uploaded avatars. The backend writes to it, nginx reads from it to serve `/uploads/`.
- Redis has no volume. We decided that online status and tournament signals should start fresh every time.

`make clean` keeps both volumes. `make fclean` and `make re` delete them, so you get an empty database. `infra/.env` is never deleted by `make`.

---

## Security

- HTTPS only. Plain HTTP is redirected.
- nginx hides its version and sends a few safety headers (`nosniff`, `X-Frame-Options`).
- The internal routes are blocked from outside, in any letter case.
- Request bodies are limited to 3 MB by nginx, and the backend only accepts PNG or JPEG avatars up to 2 MB.
- The public blockchain API is rate-limited.
- No application service runs as root. The backend starts as root only to fix the owner of the avatars folder, then switches to the `node` user.
- Image and dependency versions are pinned, and we update them when a vulnerability comes out.
- Secrets are generated by `make` and never committed.

---

## CI

Every pull request to `develop` or `main`, and every merge on them, runs the CI. When a service or `infra/` changes, it builds the stack, starts it and runs a smoke test. Everything is on the [[CI]] page.

---

## When something goes wrong

| What you see | Why | What to do |
|---|---|---|
| `JWT_SECRET is empty, run make…` | `infra/.env` exists but a secret is empty | fill it with `openssl rand -hex 32`. Don't delete the file: you'd lose your wallet key too |
| nginx keeps restarting with `zone "backend" is too small` | an old config on a machine with 16 KB pages | pull `develop`, the zones are now `1m` |
| 502 or 504 on one part of the site only | that service is stopped or unhealthy | check `make logs`, then `docker compose … up -d <service>` |
| 429 on `/blockchain/` | more than 10 requests per second from your IP, past a burst of 20 | wait a second |
| Smoke test fails on register and login, on macOS | macOS ships bash 3.2, which mangles the JSON bodies | run it with a recent bash (`brew install bash`, then `/opt/homebrew/bin/bash infra/smoke-test.sh`) |
| `make` hangs and containers stay `Created` | the Docker Desktop VM crashed | Docker Desktop, Troubleshoot, Restart. Not "Clean / Purge data" |

---

## A few words

- **TLS / HTTPS**: the encryption between your browser and nginx.
- **Reverse proxy**: a server that receives every request and passes it to the right service. nginx does that here.
- **TLS termination**: the place where HTTPS is decrypted, nginx. Behind it, traffic is plain HTTP, but only inside the private Docker network.
- **Healthcheck**: a command Docker runs to know if a container is really ready.
- **Volume**: storage managed by Docker that survives when a container is recreated.
- **Pub/sub**: a Redis feature to send a message to whoever is listening right now. Nothing is stored.

*See also: [[CI]], [[Tournament-Results]], [[Blockchain]], [[Redis]], [[DATABASE]]*
