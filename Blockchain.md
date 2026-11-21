# Blockchain

*Maintained by sedto. Module: store tournament scores on a blockchain (major, 2 points). The code lives in `blockchain/` (the smart contract) and `blockchain-service/` (the service that writes and reads it).*

## In short

When a tournament ends, we write the result of the final on the Avalanche Fuji test network. Once it's there, nobody can change it or delete it, not even us. Anyone can check it on a block explorer.

The flow is simple. The backend saves the result and sends a signal through Redis. blockchain-service picks it up and writes the result with the project's wallet. The tournament page then shows the result with a link to the transaction on Snowtrace.

The contract only accepts results from our wallet, never twice for the same tournament, and never a tie.

Without the wallet's private key, blockchain-service runs in read-only mode: everything works, but nothing gets written. That's what everyone gets by default. Only the wallet owner adds the key.

| | |
|---|---|
| Network | Avalanche Fuji (test network, chain id 43113, no real money) |
| Our contract | [`0xBfb7AD84BFdc8F454ef18C6ae368C040d497eB24`](https://testnet.snowtrace.io/address/0xBfb7AD84BFdc8F454ef18C6ae368C040d497eB24) |
| The only wallet allowed to write | `0x5Aef8CeC19Ee54a08dDFa281bBd2ac3E98d5E9B9` |
| Source code check | [Sourcify, exact match](https://sourcify.dev/server/repo-ui/43113/0xBfb7AD84BFdc8F454ef18C6ae368C040d497eB24) |
| Test contract, same wallet | [`0x9C52A4A20906492C7934b72eA912AA8514e22014`](https://testnet.snowtrace.io/address/0x9C52A4A20906492C7934b72eA912AA8514e22014), for every test that writes. Same code, also [verified on Sourcify](https://sourcify.dev/server/repo-ui/43113/0x9C52A4A20906492C7934b72eA912AA8514e22014) |

![From a finished tournament to the blockchain](assets/tournament-to-blockchain.svg)

---

## Why a blockchain, and why Fuji

The subject wants tournament scores that are public, permanent and verifiable. A blockchain gives exactly that.

We picked Avalanche because its main chain works like Ethereum. The contract is plain Solidity and we use the usual tools (Hardhat to build and test, ethers to talk to it). Fuji is Avalanche's test network: it behaves like the real one, and the test AVAX you pay fees with is free.

---

## The contract

The file is `blockchain/contracts/TournamentScores.sol` (Solidity 0.8.28). It stores one result per tournament: the final, with both players.

![TournamentScores contract](assets/contract-storage.svg)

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

Before writing anything, `recordResult` checks a few rules. If one fails, the whole transaction is cancelled with an error:

| Rule | Error |
|---|---|
| only the wallet that deployed the contract can write | `NotOwner()` |
| a tournament can be written only once | `AlreadyRecorded(id)` |
| each player needs a name and an id above 0 | `EmptyPlayerName()`, `InvalidPlayerId()` |
| the two players must be different | `SamePlayer(id)` |
| no tie, a final always has a winner | `TieNotAllowed()` |

Reading a tournament that isn't there gives `ResultNotFound(id)`.

We use the backend's tournament UUID as the id on the chain. A UUID never repeats, so even if we reset the database, a new tournament can't collide with one that's already on the chain.

We store the player's username as it was at match time. If someone renames themselves later, the record still shows the name they played with.

---

## How a result gets on the chain

The backend part (the route gamesvc calls, the `Tournament` table and the Redis signal) has its own page: [[Tournament results, from the final to the chain|Tournament-Results]].

1. gamesvc finishes the final and sends the result to the backend.
2. The backend checks it, saves it in PostgreSQL, then publishes a message on the Redis channel `tournament_events`:
   ```json
   { "type": "tournament_finished", "tournament_id": "<uuid>",
     "player_1": { "id": 1, "username": "alice", "score": 3 },
     "player_2": { "id": 2, "username": "bob",   "score": 1 } }
   ```
3. blockchain-service listens to that channel. It checks the message and puts it in a queue. It sends one transaction at a time, never two together, because a wallet's transactions have to go out in order.
4. It asks the contract whether the tournament is already recorded. If not, it calls `recordResult` signed with our wallet, then waits until the transaction is in a block.
5. Meanwhile the tournament page keeps asking for the result. It gets 202 ("on its way") and then 200 with the result and the Snowtrace link.

### When things go wrong

![Writing one result](assets/blockchain-write-path.svg)

The public Fuji server we talk to isn't always reliable. Here's how the service copes:

- **The server is slow, down or refuses us (429, 503).** The service tries again, up to 7 times over about a minute and a half, waiting a bit longer each time (2, 4, 8, 16, 30, 30 seconds).
- **The transaction is sent but not in a block yet.** The next attempt waits for that same transaction instead of sending a second one.
- **The network drops the transaction.** The service forgets it and reuses its slot (the nonce). Otherwise every later transaction would be stuck behind it.
- **The same message arrives twice.** The contract says it's already recorded, so the service skips it and sends nothing.
- **The contract refuses the result, or the wallet has no funds left.** Trying again wouldn't help, so the service doesn't. It logs `NOT recorded` and shows the error in `/blockchain/health`.
- **`RPC_URL` points to the wrong network.** The service stops as soon as the server answers with another chain id, and says why.
- **Someone runs `docker compose stop` in the middle of a write.** The service finishes what it's writing (up to 25 seconds) before it stops.

---

## Reading the results

Everything goes through nginx, with a limit of 10 requests per second per IP (a burst of 20 is tolerated).

![Reading a result](assets/blockchain-read-api.svg)

| Route | Answer |
|---|---|
| `/blockchain/tournaments/<uuid>` | 200 with the result, 202 while it's being written, 404 if it isn't recorded, 400 if it's not a UUID, 502 if the chain can't be reached |
| `/blockchain/tournaments` | 200 with `{ total, count, tournaments }`, newest first, 10 per page |
| `/blockchain/tournaments?player=<user id>` | only that player's tournaments |
| `/blockchain/tournaments?limit=<1-50>&offset=<n>` | another page |
| `/blockchain/health` | the mode (read-only or read-write), the network, the contract, the wallet, Redis, writes waiting, the last failure |

A recorded tournament looks like this:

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

The result always comes straight from the contract. The service then looks for the matching transaction in the chain's history, so it can give you the Snowtrace link. If it can't find it, `transaction` is `null`, but you still get the result.

On the tournament page, the frontend asks every 2 seconds. It treats 202 and 404 the same way, as "not yet", because the signal may not have reached the service. It gives up after 45 tries (about 90 seconds), long enough for a write while Fuji is struggling, and then shows a Retry button. If blockchain-service itself is down (nginx answers 502, 503 or 504), the page says "Blockchain service unavailable."

---

## Configuration

These go in `infra/.env`:

| Variable | If left empty | What it's for |
|---|---|---|
| `WALLET_PRIVATE_KEY` | read-only mode | the wallet's private key. Never committed, never printed in the logs |
| `CONTRACT_ADDRESS` | our contract (from `blockchain/deployments/fuji.json`) | use another contract, e.g. the test one |
| `CHAIN_ID` | taken from the same file | needed when you set `CONTRACT_ADDRESS` (43113 for Fuji, 31337 for a local chain) |
| `CONTRACT_START_BLOCK` | the deployment block, or 0 if you set `CONTRACT_ADDRESS` without it | with `CONTRACT_ADDRESS`: the block where that contract was deployed |
| `RPC_URL` | the public Fuji server | use another server |

> **Never test on our real contract.** Everything written there stays forever. To test, point the service at the test contract:
> `CONTRACT_ADDRESS=0x9C52A4A20906492C7934b72eA912AA8514e22014`, `CHAIN_ID=43113`, `CONTRACT_START_BLOCK=59408544`.

---

## Tests

| What | Command | What it checks |
|---|---|---|
| The contract (16 tests) | `cd blockchain && npx hardhat test` | who can write, every rule above, no overwriting, the event, the listing |
| blockchain-service (82 tests) | `cd blockchain-service && npm test` | message checks, the API, retries, nonces, waiting for blocks, finding transactions |
| End to end, on a local chain | `cd blockchain-service && npm run test:integration` | real Redis, a local chain and the real service: publish, write, read back through the API, and a clean stop in the middle of a write |
| The whole stack | `./infra/smoke-test.sh` | `/blockchain/health`, the list, and a broken URL, through nginx |

The CI runs the contract tests and the service tests when their folder changes, and the whole stack when a service, `infra/` or the deployed contract files change. See [[CI]].

Last test with the real wallet (2026-11-21, on the test contract): we finished a tournament through the backend, and blockchain-service wrote it ([the transaction](https://testnet.snowtrace.io/tx/0x8825955c88261dcb9650eb1b105243e7643c193c595e89f89bc6f07c9c391c23), block 61424144). The API answered 202, then 200 about 9 seconds later. We sent the same message again: the service skipped it and sent nothing.

---

## Demo for the evaluation

The goal is to show a tournament played in the app ending up on Fuji and on the site.

The server we use for the evaluation writes on the **test contract**. It's the exact same code, deployed by the same wallet and verified on Sourcify too, so the demo works the same on both. The only difference: the test contract's list also shows the tournaments we wrote while testing (names like `smoke_…` or `e2e_…`).

| | Test contract (evaluation server) | Our contract (default of the repo) |
|---|---|---|
| Address | `0x9C52…2014` | `0xBfb7…eB24` |
| Snowtrace | [open](https://testnet.snowtrace.io/address/0x9C52A4A20906492C7934b72eA912AA8514e22014) | [open](https://testnet.snowtrace.io/address/0xBfb7AD84BFdc8F454ef18C6ae368C040d497eB24) |
| Sourcify | [exact match](https://sourcify.dev/server/repo-ui/43113/0x9C52A4A20906492C7934b72eA912AA8514e22014) | [exact match](https://sourcify.dev/server/repo-ui/43113/0xBfb7AD84BFdc8F454ef18C6ae368C040d497eB24) |

1. Before you start, open `/blockchain/health` on the site used for the demo. Check you see `"mode": "read-write"`, chain id 43113, and note which contract it shows. Locally, `make re` with `WALLET_PRIVATE_KEY` in `infra/.env` gives our contract.
2. Open that contract on Snowtrace (table above) and note how many transactions it has.
3. Play a 4-player tournament to the end.
4. On the tournament page you see "pending" for a few seconds, then the result with a link to Snowtrace.
5. Open the link. The transaction goes from our wallet to the contract and calls `recordResult`. Refresh the contract page: there's one more transaction.
6. Show that it can't be changed: the contract has no function to edit or delete a result, and writing the same tournament again fails with `AlreadyRecorded`.
7. Show that the code on the chain is ours: open the contract's Sourcify page (table above), it says exact match.
---

## Deploying a new contract

```bash
cd blockchain
cp .env.example .env            # put WALLET_PRIVATE_KEY in it (the file is ignored by git)
                                # or, encrypted: npx hardhat keystore set WALLET_PRIVATE_KEY
npm run deploy:fuji             # deploys, writes deployments/fuji.json and the ABI
npx hardhat verify sourcify --network fuji <address>
```

Hardhat won't send anything if the server isn't on Fuji, and the script stops before sending if the wallet is empty. You can get free test AVAX from the [Fuji faucet](https://build.avax.network/console/primary-network/faucet).

Be careful: deploying again creates a brand-new, empty contract and replaces `deployments/fuji.json`. Only do it on purpose.

---

## Known limits

- **A result can get lost.** Redis doesn't keep messages. If blockchain-service is down when a tournament ends, or if all 7 tries fail, the result stays in PostgreSQL but never reaches the chain. A fix would be for the service to ask the backend for finished tournaments when it starts and replay them. That's safe because the contract refuses duplicates.
- **Read-only by default.** Without the key, results are only logged. The machine used for the demo needs `WALLET_PRIVATE_KEY`.
- **The public Fuji server limits us.** The first time the list is loaded it can be slow. The service caches results and transactions to keep it fast after that.

*See also: [[Tournament-Results]], [[Infrastructure]], [[Redis]], and the READMEs in `blockchain/` and `blockchain-service/`.*
