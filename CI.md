# CI

*Maintained by sedto. The workflow is `.github/workflows/ci.yml`, the smoke test is `infra/smoke-test.sh`.*

## In short

The CI runs on GitHub Actions for every pull request to `develop` or `main`, and for every push on those branches. You can also start it by hand from the Actions tab (CI, then "Run workflow").

To save time, each service is only checked when its folder changed. If you touch the workflow itself, everything runs.

The most useful job is the Docker stack test. It builds and starts the 7 containers the same way `make` does, then checks the whole site through nginx.

At the end, one check called **CI result** sums up all the others. That's the one to look at before merging. It isn't enforced by GitHub, because branch protection isn't turned on for the repository, so it's up to us to check it.

![CI pipeline](assets/ci-pipeline.svg)

---

## The jobs

![Which jobs run for a change](assets/ci-path-filters.svg)

| Job | Runs when this changes | What it really checks |
|---|---|---|
| Basic repository checks | always | `README.md`, `.gitignore` and `infra/.env.example` exist, no `.env` file is committed, the compose file is valid |
| Detect changed services | always | looks at what changed and decides which jobs below run |
| Backend | `backend/` | it compiles. There's no test script yet, and lint runs but doesn't block |
| Frontend | `frontend/` | lint and the production build |
| Chat service | `chat-service/` | it compiles. No test script yet |
| Game service | `gamesvc/` | it compiles and `go vet` is happy. No Go tests yet |
| Blockchain | `blockchain/` | type checks and the 16 contract tests, on a chain that only exists in memory |
| Blockchain service | `blockchain-service/` | type checks, the 82 unit tests and the build |
| Docker stack | `backend/`, `frontend/`, `chat-service/`, `gamesvc/`, `blockchain-service/`, `infra/` or `blockchain/deployments/` | the whole site starts and answers through nginx |
| CI result | always, at the end | fails if any job failed or was cancelled. A job that was skipped because nothing changed in its folder counts as passed |

The CI uses the same versions as our Dockerfiles: Node from the `.nvmrc` files, Go from `gamesvc/go.mod`.

---

## The Docker stack test

It goes like this:

1. `make -C .. infra/.env` creates the config file with random secrets, exactly like on a fresh clone.
2. `docker compose up -d --build --wait --wait-timeout 300` builds every image and waits until every container is healthy (nginx has no healthcheck, so for it, running is enough), for up to 5 minutes.
3. `./smoke-test.sh` runs the checks below.
4. If something failed, it prints the logs of every container so you can see why.
5. In every case, `docker compose down -v` cleans up.

### The smoke test

`infra/smoke-test.sh` runs 18 checks against the running site, all through nginx, the same way a browser would. You can run it on your machine too:

```bash
make && ./infra/smoke-test.sh
```

![Smoke test map](assets/smoke-test-map.svg)

| Part | What it checks |
|---|---|
| nginx | the home page (200), `http://` redirected to `https://` (301), reloading a game page (200, served by React), a missing avatar (404) |
| Internal routes | `/api/internal/...` blocked (404), also in upper case (404) |
| backend | `/api/auth/me` without being logged in (204), a protected route without being logged in (401) |
| backend and database | register (201), login (200), then the profile with the login cookie (200) |
| gamesvc | `/game/health` (200) |
| chat-service | Socket.IO polling (200) and the WebSocket upgrade (101) |
| blockchain-service | `/blockchain/health` (200), the tournament list (200), a broken URL (400), and the service is still up after it (200) |

On macOS, the system bash is version 3.2, which breaks the JSON bodies of the register and login requests. Run the script with a recent bash (`brew install bash`, then `/opt/homebrew/bin/bash infra/smoke-test.sh`).

---

## Good to know

- The CI has no secrets. It can only read the code. The blockchain tests use a local chain and the stack test uses random secrets, so the CI never touches Fuji or our wallet.
- If you push again on a pull request, the run that was still going is cancelled. On `develop` and `main`, each merge keeps its own run, so no merged commit goes unchecked.
- If a job failed because of the network (`npm ci` or Docker Hub having a bad moment), open the run and click "Re-run failed jobs".
- To reproduce a job on your machine, run its commands in the service's folder. Node comes from that folder's `.nvmrc` if it has one (chat-service, blockchain-service), otherwise from the one at the root. Go comes from `gamesvc/go.mod`.

*See also: [[Infrastructure]], [[Blockchain]]*
