# Blockchain — tournament scores on Avalanche

*Owner: Dibran (P1). Module: **Blockchain — store tournament scores** (Major, 2 pts). Source of truth: `blockchain/` (contract) and `blockchain-service/` (writer + read API).*

## TL;DR

- When a tournament final ends, its result is **written on the Avalanche Fuji testnet** by the `TournamentScores` smart contract. Once written it can never be changed or deleted.
- The backend publishes the result on Redis, **blockchain-service** writes it with the project wallet, and the site shows it with a link to the transaction on Snowtrace.
- The contract only accepts writes from its owner wallet, refuses a second write for the same tournament, refuses ties.
- Without the wallet key, the service runs **read-only**: everything works, nothing is written. That is the default for everyone but the wallet owner.

| | |
|---|---|
| Network | Avalanche **Fuji C-Chain** testnet, chain id **43113** (EVM, no real money) |
| Official contract | [`0xBfb7AD84BFdc8F454ef18C6ae368C040d497eB24`](https://testnet.snowtrace.io/address/0xBfb7AD84BFdc8F454ef18C6ae368C040d497eB24) |
| Owner (only writer) | `0x5Aef8CeC19Ee54a08dDFa281bBd2ac3E98d5E9B9` |
| Verified source | [Sourcify — exact match](https://sourcify.dev/server/repo-ui/43113/0xBfb7AD84BFdc8F454ef18C6ae368C040d497eB24) |
| Test contract (same owner) | `0x9C52A4A20906492C7934b72eA912AA8514e22014` — for every write test |

![From a finished tournament to the blockchain](assets/tournament-to-blockchain.svg)

---

## Why a blockchain, and why Fuji

The module asks for tournament scores that are **public, permanent and verifiable**: anyone can read them on a block explorer, and not even the team can rewrite them. Avalanche's C-Chain is EVM-compatible, so the contract is plain Solidity and the tooling is the standard one (Hardhat, ethers). Fuji is its public testnet: same behaviour as mainnet, free test AVAX from a faucet.

---

## The contract — `blockchain/contracts/TournamentScores.sol`

Solidity 0.8.28, optimizer on. One write per tournament: the **final**, with both players.

```solidity
struct Player { uint64 id; string name; uint32 score; }   // id = User.id, name = username at match time
struct Result { Player player1; Player player2; uint64 recordedAt; }

function recordResult(uint256 tournamentId, Player calldata player1, Player calldata player2) external onlyOwner;
function getResult(uint256 tournamentId) external view returns (Result memory);
function getWinner(uint256 tournamentId) external view returns (Player memory);
function isRecorded(uint256 tournamentId) external view returns (bool);
function tournamentCount() external view returns (uint256);
function getTournamentIds() external view returns (uint256[] memory);

event TournamentResultRecorded(uint256 indexed tournamentId, uint64 indexed winnerId,
                               Player player1, Player player2, uint64 recordedAt);
```

| Rule | Error |
|---|---|
| Only the owner (the deployer) can write | `NotOwner()` |
| A tournament is written once, never overwritten | `AlreadyRecorded(id)` |
| Both players need a name and an id > 0 | `EmptyPlayerName()`, `InvalidPlayerId()` |
| Two different players | `SamePlayer(id)` |
| No tie: a final always has a winner | `TieNotAllowed()` |
| Reading an unknown tournament | `ResultNotFound(id)` |

**Tournament id:** the backend's tournament UUID, stored as a `uint256` (128 bits fit easily). A UUID never repeats, so a reset database can never collide with a tournament already on-chain.

---

## How a result gets on-chain

1. **gamesvc** ends the final and calls the backend: `POST /internal/tournaments/:id/finish` (secret header, unreachable from outside).
2. **backend** checks the result (no tie, two existing players), stores it in PostgreSQL (`FINISHED`), then publishes on Redis:
   ```json
   { "type": "tournament_finished", "tournament_id": "<uuid>",
     "player_1": { "id": 1, "username": "alice", "score": 3 },
     "player_2": { "id": 2, "username": "bob",   "score": 1 } }
   ```
3. **blockchain-service** (subscribed to `tournament_events`) validates the message and puts it in its **write queue**: one transaction at a time, never two in parallel.
4. It skips the tournament if `isRecorded` is already true, otherwise sends `recordResult` signed with the owner wallet, then waits for the receipt.
5. The **frontend** polls `GET /blockchain/tournaments/<uuid>`: **202** while the transaction is on its way, then **200** with the result and the Snowtrace links.

### The Redis link: channel `tournament_events`

The backend and blockchain-service never call each other: they only share a Redis channel.

| | |
|---|---|
| Publisher | backend, `RedisService.publishTournamentFinished` — called **after** the database update, so a result is always in PostgreSQL first |
| Subscriber | blockchain-service (`src/subscriber.ts`), channel name from `TOURNAMENT_CHANNEL` (default `tournament_events`) |
| Format | JSON, the message shown above. `type` decides what it is |
| Redis down when publishing | the backend logs `Could not publish the tournament result`; the tournament stays `FINISHED` in the database |
| Redis down on the subscriber side | the client reconnects and subscribes again on its own; the outage is logged once |

What blockchain-service does with each message (`src/message.ts`, `src/handler.ts`):

| Message | Result |
|---|---|
| `type` other than `tournament_finished` | ignored silently: the channel can carry other events |
| not JSON, no `type`, `tournament_id` not a UUID | rejected, logged as `message rejected (<reason>)` |
| player: `id` not a positive integer, `username` empty or longer than 32 characters, `score` not an integer between 0 and 2³²−1 | rejected (the contract types could not store it) |
| same player twice, or a tie | rejected (the contract would revert anyway) |
| valid | logged as `tournament <id> finished: alice 3 - 1 bob`, then queued for writing |

To test the link by hand, without playing a tournament (only on a test contract):

```bash
docker compose --env-file infra/.env -f infra/docker-compose.yml exec redis \
  redis-cli PUBLISH tournament_events '{"type":"tournament_finished","tournament_id":"<uuid>","player_1":{"id":1,"username":"alice","score":3},"player_2":{"id":2,"username":"bob","score":1}}'
```

`redis-cli` answers with the number of subscribers that received it: **1** means blockchain-service is listening, **0** means the message is lost.

### What makes the write path safe

| Situation | What happens |
|---|---|
| Fuji RPC slow, down or rate-limiting (429/503) | retried: **7 attempts over ~90 s** (2, 4, 8, 16, 30, 30 s) |
| Transaction sent but not mined yet | the next attempt waits for **the same** transaction: no double send |
| Transaction dropped by the network | its nonce is freed and reused: later writes are not blocked |
| Same message received twice | `isRecorded` → "already recorded, skipped", no transaction |
| Recorded by another transaction in between | `AlreadyRecorded` → treated as already recorded |
| Contract revert, wallet without funds | not retried (it would fail the same way), logged as `NOT recorded` |
| `RPC_URL` answers for another chain than the contract's | the service **stops at startup** with a clear message |
| `docker compose stop` during a write | it finishes the writes in progress (up to 25 s) before exiting |
| A malformed URL on the read API | 400, the service keeps running |

---

## Read API (through nginx)

All `GET`, rate-limited by nginx to 10 requests/s per IP.

| Route | Answer |
|---|---|
| `/blockchain/tournaments/<uuid>` | **200** result · **202** being written · **404** not recorded · **400** not a UUID · **502** chain unreachable |
| `/blockchain/tournaments` | **200** `{ total, count, tournaments }`, most recent first, 10 per page |
| `/blockchain/tournaments?player=<user id>` | only that player's tournaments |
| `/blockchain/tournaments?limit=<1-50>&offset=<n>` | another page |
| `/blockchain/health` | mode (`read-only` / `read-write`), chain id, contract, wallet, Redis, pending writes, last failure |

A recorded tournament:

```json
{
  "status": "recorded",
  "tournamentId": "3f2b8c1e-9a4d-4e7b-8c21-5d6e7f8a9b0c",
  "player1": { "id": 1, "username": "alice", "score": 3 },
  "player2": { "id": 2, "username": "bob", "score": 1 },
  "winner":  { "id": 1, "username": "alice", "score": 3 },
  "recordedAt": "2026-11-21T12:00:00.000Z",
  "transaction": { "hash": "0x…", "blockNumber": 61424144, "url": "https://testnet.snowtrace.io/tx/0x…" },
  "contract": { "address": "0xBfb7…eB24", "url": "https://testnet.snowtrace.io/address/0xBfb7…eB24" }
}
```

The result always comes from the contract itself. The transaction is looked up in the chain's history and cached; if it cannot be found, `transaction` is `null` but the result is still returned.

---

## Configuration (`infra/.env`)

| Variable | Default | Meaning |
|---|---|---|
| `WALLET_PRIVATE_KEY` | empty → **read-only** | owner wallet key. Never committed, never logged |
| `CONTRACT_ADDRESS` | official contract (`blockchain/deployments/fuji.json`) | a test contract |
| `CHAIN_ID` | from the deployment file | **required** with `CONTRACT_ADDRESS` (43113 Fuji, 31337 local) |
| `CONTRACT_START_BLOCK` | deployment block | with `CONTRACT_ADDRESS`: its deployment block |
| `RPC_URL` | public Fuji RPC | another endpoint |

> **Never write tests on the official contract.** Every write there is permanent. Point the service at the test contract instead:
> `CONTRACT_ADDRESS=0x9C52A4A20906492C7934b72eA912AA8514e22014`, `CHAIN_ID=43113`, `CONTRACT_START_BLOCK=59408544`.

---

## Tests

| Suite | Command | What it covers |
|---|---|---|
| Contract (16) | `cd blockchain && npx hardhat test` | owner check, every validation error, no overwrite, events, listing |
| blockchain-service unit tests | `cd blockchain-service && npm test` | message validation, routing, API, retries, nonce handling, receipt polling, transaction lookup |
| End to end on a local chain | `cd blockchain-service && npm run test:integration` | Redis + local Hardhat node + real service: publish → written → served by the API; clean stop during a write |
| Stack smoke test | `./infra/smoke-test.sh` | `/blockchain/health`, the list, a malformed URL through nginx |
| CI | every pull request | contract tests + service tests + the stack |

**Last real-wallet test (2026-11-21, test contract):** a tournament finished through the backend's internal route was written by blockchain-service with the owner wallet ([transaction](https://testnet.snowtrace.io/tx/0x8825955c88261dcb9650eb1b105243e7643c193c595e89f89bc6f07c9c391c23), block 61424144). The API answered 202, then 200 after ~9 s. Republishing the same message gave "already recorded, skipped", with no second transaction.

---

## Evaluation demo

Goal: show a tournament played in the app ending up on Fuji and on the site.

1. **Before:** fresh stack (`make re`), `WALLET_PRIVATE_KEY` set in `infra/.env` for the official contract. Check `https://localhost:8443/blockchain/health` → `"mode": "read-write"`, `chainId` 43113, the official contract.
2. Open the official contract on [Snowtrace](https://testnet.snowtrace.io/address/0xBfb7AD84BFdc8F454ef18C6ae368C040d497eB24): note the number of transactions.
3. Play a 4-player tournament to the end.
4. On the tournament page: "pending", then the result with its **Snowtrace transaction link**.
5. Open the link: the transaction is from the owner wallet to the contract, method `recordResult`. Refresh the contract page: one more transaction.
6. Show that it cannot be changed: the contract has no update or delete function, and a second `recordResult` for the same id reverts with `AlreadyRecorded`.
7. Show the source is the one deployed: [Sourcify, exact match](https://sourcify.dev/server/repo-ui/43113/0xBfb7AD84BFdc8F454ef18C6ae368C040d497eB24).

---

## Deploying a contract

```bash
cd blockchain
cp .env.example .env            # set WALLET_PRIVATE_KEY (gitignored) — or: npx hardhat keystore set WALLET_PRIVATE_KEY
npm run deploy:fuji             # deploys, writes deployments/fuji.json and the ABI
npx hardhat verify sourcify --network fuji <address>
```

Hardhat refuses to send if the RPC answers for another chain than 43113, and the script stops before sending if the wallet has no funds. **Redeploying creates a new, empty contract** and replaces `deployments/fuji.json`: only do it on purpose. Test AVAX: [Fuji faucet](https://build.avax.network/console/primary-network/faucet).

---

## Known limits

| Limit | Impact | Possible fix |
|---|---|---|
| Redis pub/sub keeps nothing | a result published while blockchain-service is down, or that fails 7 times, stays in PostgreSQL but never reaches the chain | at startup, ask the backend for `FINISHED` tournaments and replay them (`isRecorded` makes it safe) |
| Read-only by default | without the key, results are logged, not written | set `WALLET_PRIVATE_KEY` on the machine used for the demo |
| One test tournament on the official contract (`tdbwtu_1` vs `tdbwtu_3`, 2026-11-18) | cannot be removed | redeploy a fresh official contract before the evaluation, if wanted |
| Public Fuji RPC rate limit | cold list requests are slower | the service caches results and transactions |

---

*Related: [[Infrastructure]] · [[Redis]] · repo READMEs: `blockchain/README.md`, `blockchain-service/README.md`*
