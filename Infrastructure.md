# Infrastructure

*Owner: Dibran (P1 — Infra / Docker / Blockchain). Source of truth: `infra/`, `Makefile`, `.github/workflows/ci.yml`.*

## TL;DR

- **One command:** `make` builds every image, generates the secrets and starts the whole site on **https://localhost:8443**.
- **One door in:** nginx is the only container with a published port. It serves the React build and forwards each path prefix to one service.
- **7 containers** on one private Docker network: nginx, backend, gamesvc, chat-service, blockchain-service, PostgreSQL, Redis.
- **Two volumes keep data:** `pgdata` (database) and `avatars_data` (uploaded avatars). Redis is in memory on purpose.
- **Every pull request** is built, started and smoke-tested by the CI before it can be merged.

![Infrastructure architecture](assets/infra-architecture.svg)

---

## Quick start

```bash
make            # build and start everything (same as "make all" / "make prod")
open https://localhost:8443
```

The certificate is self-signed: accept the browser warning once.

| Command | What it does |
|---|---|
| `make` / `make all` / `make prod` | Create `infra/.env` if missing, build the images, start the stack |
| `make infra-up` | Same, explicit name |
| `make dev` | Start the existing containers without rebuilding, then the Vite dev server on http://localhost:5173 |
| `make logs` | Follow the logs of every container |
| `make infra-down` / `make clean` | Stop and remove the containers. **Data is kept** |
| `make fclean` | Also delete the volumes (database, avatars) and the images |
| `make re` | `fclean` then `all`: a brand-new stack with an empty database |
| `make check` | Frontend lint + build, chat-service build |

---

## Containers

| Service | Image / build | Internal port | Role | Healthy when |
|---|---|---|---|---|
| **nginx** | `infra/nginx` (nginx 1.30, builds the frontend) | 443 → host **8443** | TLS, static React app, reverse proxy | (started after the others are healthy) |
| **backend** | `backend/` (NestJS, Node 24) | 3000 | REST API, auth, users, friends, tournaments, Prisma | the API answers (after the migrations) |
| **gamesvc** | `gamesvc/` (Go 1.26) | 8080 | Pong server, matchmaking, tournament orchestration (WebSocket) | `/game/health` answers 200 |
| **chat-service** | `chat-service/` (Socket.IO, Node 24) | 3100 | Private chat and website presence | Socket.IO answers |
| **blockchain-service** | `blockchain-service/` (Node 24, ethers) | 3200 | Writes tournament results on Avalanche Fuji, serves them back | `/blockchain/health` answers |
| **db** | official `postgres` image (17.x) | 5432 | PostgreSQL, owned by the backend only | `pg_isready` |
| **redis** | official `redis` image (7.4.x) | 6379 | Online status, `tournament_events` channel | `redis-cli ping` |

Only nginx has a `ports:` entry. Every other service is reachable **only from the Docker network**, so only through nginx.

### Startup order

```
db, redis ──healthy──▶ backend ──healthy──┐
redis ────healthy──▶ gamesvc ──healthy────┤
redis ────healthy──▶ chat-service ─healthy┼──▶ nginx   (make returns: the site works)
redis ────healthy──▶ blockchain-service ──┘   (only "started": the site works without it)
```

Every service has `restart: unless-stopped`: it comes back after a crash, but not after a manual `stop`.

---

## Routing (nginx)

| Path | Goes to | Notes |
|---|---|---|
| `/`, `/assets/` | static React build | any unknown path returns `index.html` (SPA routing) |
| `/api/` | backend | prefix removed: `/api/auth/me` → `/auth/me` |
| `/api/internal/*` | **404** | blocked, case-insensitive. Internal routes are for gamesvc only |
| `/uploads/` | `avatars_data` volume (read-only) | a missing avatar is a real 404, not the SPA page |
| `/game/ws`, `/game/health` | gamesvc | WebSocket upgrade. Every other `/game/...` is a React page |
| `/chat/socket.io/` | chat-service | WebSocket upgrade, path kept |
| `/blockchain/` | blockchain-service | path kept, **10 requests/s per IP** (burst 20), then 429 |

Plain HTTP sent to the HTTPS port (`http://localhost:8443`) is redirected to HTTPS (301).

### Resilience

- nginx resolves the service names **at runtime** (`resolve` + Docker DNS, re-checked every 10 s). It starts even if a service is missing, answers 502/504 only on that service's routes, and follows a service recreated with a new IP, without a restart.
- Upstream zones are `1m`. nginx needs at least 8 memory pages per zone: `64k` crashed nginx at startup on machines with 16 KB pages (Asahi Linux, Raspberry Pi 5) with `zone "backend" is too small`.

---

## Microservices — proving it live

Each service has its own Dockerfile, build, runtime (Node, Go) and dependencies. They never call each other's code: the browser reaches them through nginx, and they talk through Redis or one internal HTTP route (gamesvc → backend). Only the backend has a database client.

These commands show it during the evaluation (checked on 2026-11-21):

```bash
C="docker compose --env-file infra/.env -f infra/docker-compose.yml"

# Only nginx is reachable from the host: it is the only line with "->" (0.0.0.0:8443->443/tcp)
$C ps --format '{{.Service}}  {{.Ports}}'

# One service down, the rest keeps working
$C stop gamesvc
curl -sk -o /dev/null -w '%{http_code}\n' https://localhost:8443/api/auth/me       # 204: backend fine
curl -sk -o /dev/null -w '%{http_code}\n' https://localhost:8443/blockchain/health  # 200: blockchain fine
curl -sk -o /dev/null -w '%{http_code}\n' https://localhost:8443/game/health        # 504: only the game is down
$C start gamesvc                                                                    # back to 200, nginx not restarted

# Rebuild one service without touching the others
$C up -d --build --no-deps chat-service
```

---

## Glossary

- **TLS / HTTPS** — encryption between the browser and nginx. The certificate is self-signed, generated when the nginx image is built.
- **TLS termination** — the point where HTTPS is decrypted: nginx. Behind it, traffic is plain HTTP, but only inside the private Docker network.
- **Reverse proxy** — nginx receives every request and forwards it to the right service by URL prefix. The browser only ever sees `https://localhost:8443`.
- **Healthcheck** — a command Docker runs inside a container to know when it is really ready, not just started. The startup order relies on it.
- **Named volume** — storage managed by Docker that survives container recreation (`pgdata`, `avatars_data`).
- **Pub/sub** — Redis publish/subscribe: a message goes to whoever is subscribed **at that moment**, and is not stored.

---

## Secrets and configuration

`make` creates `infra/.env` from `infra/.env.example` **once** and fills the two secrets with 64 random hex characters. It never overwrites an existing `infra/.env`.

| Variable | Used by | Notes |
|---|---|---|
| `POSTGRES_USER` / `POSTGRES_PASSWORD` / `POSTGRES_DB` | db, backend | the backend gets `DATABASE_URL` built from them |
| `JWT_SECRET` | backend, gamesvc, chat-service | signs the session cookie. **Required**: compose refuses to start if it is empty |
| `INTERNAL_SECRET` | backend, gamesvc | header `X-Internal-Secret` on `/internal/...`. **Required** |
| `WALLET_PRIVATE_KEY` | blockchain-service | empty = read-only. Only the wallet owner sets it |
| `CONTRACT_ADDRESS`, `CHAIN_ID`, `CONTRACT_START_BLOCK`, `RPC_URL` | blockchain-service | development only: point at a test contract. Empty = official contract |

- `infra/.env` is gitignored, and the CI fails if any `.env` file is committed.
- To set a secret by hand: `openssl rand -hex 32`.

---

## Data

| Volume | Mounted in | Content | Survives `make clean` | Survives `make fclean` |
|---|---|---|---|---|
| `pgdata` | db | every table (users, friendships, tournaments, migrations) | ✅ | ❌ |
| `avatars_data` | backend (rw `/app/uploads`), nginx (ro `/uploads/`) | uploaded avatars | ✅ | ❌ |

Redis has **no persistence** (team decision): online status and pub/sub messages are meant to reset with the container.

---

## Security

| Measure | Where |
|---|---|
| HTTPS only, HTTP → HTTPS redirect | nginx |
| `server_tokens off`, `X-Content-Type-Options: nosniff`, `X-Frame-Options: SAMEORIGIN` | nginx |
| Internal routes unreachable from outside | nginx `location ~* ^/api/+internal` → 404 |
| Upload size limit (3 MB) | nginx `client_max_body_size` |
| Rate limit on the public blockchain API | nginx `limit_req` |
| Application services never run as root | `USER node` (chat, blockchain), `USER nobody` (gamesvc); the backend fixes the volume owner, then drops to `node` |
| Pinned image and dependency versions, patched regularly | Dockerfiles, `package-lock.json`, `go.mod` |
| Secrets generated, never committed | `make`, CI check |

---

## CI (GitHub Actions)

Every push and pull request runs `.github/workflows/ci.yml`. Jobs only run for the folders that changed, and **CI result** is the single required check.

| Job | Runs when | What it checks |
|---|---|---|
| Basic repository checks | always | required files, no committed `.env`, valid compose file |
| Backend | `backend/` | build, tests, lint (lint not blocking) |
| Frontend | `frontend/` | lint, build |
| Chat service | `chat-service/` | build, tests |
| Game service | `gamesvc/` | build, vet, tests |
| Blockchain | `blockchain/` | typecheck, 16 contract tests |
| Blockchain service | `blockchain-service/` | typecheck, unit tests, build |
| Docker stack | any service, `infra/`, deployments | `make infra/.env`, builds and starts the 7 containers, runs `infra/smoke-test.sh` |

### Smoke test

`infra/smoke-test.sh [base_url]` checks the running stack **through nginx only**, like a browser: 18 checks covering the frontend, every service's route, the WebSocket upgrades, the blocked internal routes, register → login → profile (nginx → backend → PostgreSQL), and the blockchain API (including a malformed URL that used to crash the service).

```bash
make && ./infra/smoke-test.sh
```

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `JWT_SECRET is empty, run make…` | `infra/.env` exists with an empty secret | set it with `openssl rand -hex 32` (deleting the file also loses `WALLET_PRIVATE_KEY`) |
| nginx restarts with `zone "backend" is too small` | old config with 64k zones on a 16 KB-page kernel | pull `develop` (zones are 1m) |
| `502` / `504` on one prefix only | that service is stopped or unhealthy | `make logs`, then `docker compose … up -d <service>` |
| `429` on `/blockchain/` | more than 10 requests/s from one IP | wait one second |
| Smoke test fails on register/login on macOS | macOS bash 3.2 brace expansion (fixed in the script) | update `infra/smoke-test.sh` |
| `make` hangs, containers stay `Created` | Docker Desktop VM crashed | Docker Desktop → Troubleshoot → Restart (not "Clean / Purge data") |

---

*Related: [[Blockchain]] · [[Redis]] · [[DATABASE]]*
