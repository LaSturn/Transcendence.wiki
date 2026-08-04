# Infra architecture — flow & persistence

## TL;DR

5 containers, 1 door in. **nginx** is the only one exposed to the outside (port `8443`) —
it terminates TLS and routes by path to two independent services: **backend** (NestJS, handles `/api/`) and 
**gamesvc** (Go, handles `/game/`). Neither talks to the other directly. Downstream,
**backend** depends on **db** (Postgres, stores users) and **redis** (shared live state);
**gamesvc** only depends on **redis**. Two named volumes (`pgdata`, `avatars_data`) keep data across restarts; everything else is disposable. A planned sixth piece — the **smart contract**
module — will eventually receive tournament results from backend, but isn't wired in yet.


## Terms
- **HTTPS** — HTTP run over TLS: everything between browser and server is encrypted, and the
  connection is authenticated with a certificate. In this stack it's the only protocol exposed
  to the outside, on port `8443`.
- **TLS** — the encryption protocol behind HTTPS. Needs a certificate + private key pair; here
  it's a self-signed pair generated at image build time (see `nginx` below).
- **TLS termination** — the point in the infra where encrypted traffic gets decrypted. nginx is
  that point: the browser's HTTPS connection ends at nginx, and everything past it
  (nginx → backend, nginx → gamesvc) travels as plain, unencrypted HTTP — but only inside the
  private Docker network, never reachable from outside.
- **Reverse proxy** — a server sitting in front of other servers, forwarding each incoming
  request to the right one based on rules, so the client only ever talks to one address and never
  sees the internal topology. nginx plays this role here.
- **`/api/`, `/game/`** — path-based routing rules: nginx reads the URL prefix and decides which
  internal service handles the request (`/api/` → backend, `/game/` → gamesvc). Not a folder on
  disk, just a routing rule in `infra/nginx/conf/default.conf`.
- **`index.html` placeholder** — a single static HTML file baked directly into the nginx image
  (`COPY index.html` in `infra/nginx/Dockerfile`), served for any request that doesn't match
  `/api/` or `/game/`. Stands in for Christian's real frontend build, which isn't wired into
  nginx yet — once it is, this gets replaced by the actual compiled frontend.

<img width="720" alt="ARCHITECTURE_DIAGRAM" src="https://github.com/user-attachments/assets/02381b00-cca2-4f1e-a404-ed9a8b67787f" />

Solid arrows = request/data flow **and** `depends_on` order (nginx waits on backend + gamesvc backend waits on db + redis; gamesvc waits on redis).
Dashed arrows = a write to a persistence target, not a startup dependency.

**Legend**
- 🟧 Persistent — has a named volume
- 🟪 Ephemeral by design — no volume, data loss on restart is expected
- 🟥 Only container with a host-mapped port
- ⬜ (dashed) Planned, not implemented yet

## Component notes — big picture to small details

Ordered the way a request actually travels: in from the browser, through the only exposed door, out to the two independent services, down to what each of them depends on.

**Client** — Whatever hits the stack from outside (browser, evaluator's machine). Only ever talks
to one address: `https://<host>:8443`. It has no idea backend, gamesvc, db, or redis exist 
that's the whole point of routing everything through a single reverse proxy.

**nginx** — The one and only door in. Only service with a port published to the host
(`8443:443`). Terminates TLS with a self-signed cert generated at image build time
(`openssl req -x509 …` in `infra/nginx/Dockerfile`). Routes by path: `/api/` → backend, `/game/` →
gamesvc, everything else falls through to a static `index.html` placeholder (the real frontend
build isn't wired in yet).

**backend** — NestJS, port 3000, internal only, unreachable except through nginx. Owns two
things downstream: the Postgres connection, and the `avatars_data` volume mount
(`/app/uploads`).

**gamesvc** — Go, port 8080, internal only, unreachable except through nginx. Independent build,
independent deploy, no direct Postgres connection. Never talks to backend directly — the two only
ever meet at nginx's routing layer. This separation is the actual evidence for module #5, not just
"two Dockerfiles."

**redis** — Shared by both backend and gamesvc, the only thing they have in common downstream. No
volume, on purpose: holds `is_online`, matchmaking, and live game state, all meant to reset on
restart. Confirmed team decision, not a gap.

**db** — Backend's own dependency, not shared with gamesvc. Postgres, one volume covering every
table — users, friendships, and whatever matches/tournaments schema lands later.

**pgdata** — The volume behind `db`. One volume per storage backend, not one per data type, so
this single volume is where every current and future Postgres table lives.

**avatars_data** — The volume behind `backend`'s own filesystem writes, separate from `pgdata`
because avatar uploads are files, not DB rows. Mount path `/app/uploads` is provisional, pending
confirmation from Leotrim on where NestJS actually writes.

**smart contract (module #11)** — The deepest, not-yet-real edge of the diagram. Backend (or
gamesvc, tbd) will eventually write finished tournament scores on-chain and expose the tx hash to
the frontend. Shown here, dashed, so the diagram doesn't silently pretend the blockchain module
already has an integration point.

## Why this counts as "microservices," not folders

backend and gamesvc have separate Dockerfiles, separate build contexts, separate runtimes (Node
vs Go), and no direct connection to each other — they only ever meet through nginx's routing
rules. Neither can reach the other's dependencies directly: gamesvc has no Postgres client,
backend has no game-state logic. If gamesvc crashes, backend and the API keep responding; that's
the property the module is actually asking to see demonstrated.

## How to prove it live (infra-level — this is provable today, before any real service code exists)

A diagram *claims* the separation. These commands *demonstrate* it, and can be run live at the
eval:

**Independent failure** — kill one service, the other keeps serving:
   ```bash
   docker compose stop gamesvc
   curl -vk https://localhost:8443/api/            # still responds
   curl -vk https://localhost:8443/game/           # now fails — expected, isolated
   ```
**Network isolation** — db and redis are unreachable from the host, only from inside the
   compose network:
   ```bash
   docker network ls                               # find the network (defaults to infra_default)
   docker network inspect infra_default             # confirm db/redis have no published ports
   ```
**Independent build** — rebuilding one service doesn't touch or restart the other:
   ```bash
   docker compose build backend                     # gamesvc container untouched, still running
   ```
**Independent restart** — one service's crash loop doesn't take down the stack:
   ```bash
   docker compose restart gamesvc                   # backend, db, redis, nginx unaffected
   ```

## What's still missing — code-level depth (not infra's job)

This document can only prove separation at the **deployment** level: separate containers,
separate networks, separate builds, no shared runtime. It cannot prove separation **inside**
backend or gamesvc's own code — that a route handler in one doesn't quietly import logic that
belongs to the other's domain, that internal modules are actually decoupled, etc.

Currently `backend/` and `gamesvc/` are still placeholders, so there's nothing to point at yet.