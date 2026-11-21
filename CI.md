# CI — GitHub Actions

*Owner: sedto (P1). Source of truth: `.github/workflows/ci.yml`, `infra/smoke-test.sh`.*

## TL;DR

- Every **pull request** to `develop` or `main`, and every **push** on them, runs the CI. It can also be started by hand (*Actions → CI → Run workflow*).
- Each service job **only runs when its folder changed**. A change to the workflow itself runs everything.
- The **Docker stack** job builds and starts the 7 containers like `make` does, then checks them through nginx with the smoke test.
- **CI result** sums up every job into a single check. It is the one to require before merging. Branch protection is **not enabled** on the repository today, so GitHub does not block a merge: the team checks it before merging.

![CI pipeline](assets/ci-pipeline.svg)

---

## Jobs

![Which jobs run for a change](assets/ci-path-filters.svg)

| Job | Runs when this changed | Commands | What is really checked |
|---|---|---|---|
| Basic repository checks | always | file checks, `git ls-files`, `docker compose config` | `README.md`, `.gitignore`, `infra/.env.example` exist · **no `.env` file committed** (only `.env.example`) · the compose file is valid |
| List changed folders | always | `git diff` of the PR or the push | decides which jobs below run |
| Backend | `backend/` | `npm ci`, `prisma generate`, `npm run build`, `npm test --if-present`, eslint | it compiles. No test script yet; lint is shown but **not blocking** |
| Frontend | `frontend/` | `npm ci`, `npm run lint`, `npm run build` | lint and production build |
| Chat service | `chat-service/` | `npm ci`, `npm run build`, `npm test --if-present` | it compiles. No test script yet |
| Game service | `gamesvc/` | `go build`, `go vet`, `go test ./...` | it compiles, `vet` finds no suspicious code. No Go test file yet |
| Blockchain | `blockchain/` | `npm ci`, `npm run typecheck`, `npm test` | **16 contract tests** on a local in-memory chain |
| Blockchain service | `blockchain-service/` | `npm ci`, `npm run typecheck`, `npm test`, `npm run build` | **82 unit tests** (message validation, API, retries, nonce, receipts) |
| Docker stack | `backend/`, `frontend/`, `chat-service/`, `gamesvc/`, `infra/`, `blockchain-service/`, `blockchain/deployments/` | see below | the whole site starts and answers through nginx |
| **CI result** | always, after all the others | reads their results | fails if any job **failed or was cancelled**. A job skipped because its folder did not change counts as passed |

Node versions come from the `.nvmrc` files, Go from `gamesvc/go.mod`: the CI uses the same versions as the Dockerfiles.

---

## The Docker stack job

1. `make -C .. infra/.env` — the same rule as on a fresh clone: copies `infra/.env.example` and fills the secrets with random values.
2. `docker compose up -d --build --wait --wait-timeout 300` — builds every image and waits until every container is healthy (5 min max).
3. `./smoke-test.sh` — the checks below.
4. On failure only: `docker compose logs` of every container, to read the error in the job output.
5. Always: `docker compose down -v`.

### Smoke test — `infra/smoke-test.sh [base_url]`

18 checks, all **through nginx**, like a browser. Run it locally after `make`:

![Smoke test map](assets/smoke-test-map.svg)

```bash
make && ./infra/smoke-test.sh
```

| Area | Checks |
|---|---|
| nginx | frontend `/` (200), plain HTTP redirected to HTTPS (301), game page reload served by React (200), missing avatar (404) |
| Internal routes | `/api/internal/...` blocked (404), also in upper case (404) |
| backend | `/api/auth/me` without session (204), protected route without session (401) |
| backend + PostgreSQL | register (201) → login (200) → profile with the session cookie (200) |
| gamesvc | `/game/health` (200) |
| chat-service | Socket.IO polling (200), WebSocket upgrade (101) |
| blockchain-service | `/blockchain/health` (200), tournament list (200), malformed URL (400), service still up after it (200) |

On macOS, the system bash is 3.2: the script builds its JSON bodies outside `$(...)` so that bash's brace expansion does not cut them.

---

## Good to know

- **No secret in the CI.** The workflow only has `contents: read`. The blockchain tests use a local chain, the stack uses random test secrets: nothing ever touches Fuji or the wallet.
- **A new push on a PR cancels the run still in progress** for that PR. On `develop` and `main`, every merge keeps its own run, so no merged commit stays unchecked.
- **Re-run a failed job:** *Actions → the run → Re-run failed jobs* (useful when `npm ci` or Docker Hub had a network hiccup).
- **Reproduce a job locally:** run its commands from the table above in the service folder, with the Node version from `.nvmrc`.

---

*Related: [[Infrastructure]] · [[Blockchain]]*
