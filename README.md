# PQlite

A small proof-of-stake blockchain node written in Go.

PQlite connects to a libp2p network, stores the chain in BadgerDB, and exposes a
JSON HTTP API. Validators propose blocks and finalize them by voting with their
stake.

## Requirements

- Go 1.24+

## Build and run

```bash
go build -o pqlite .
./pqlite
```

On first start the node creates a genesis block, a validator key in `.env`, and a
libp2p identity in `.node.key`, then listens on:

- `:4003` — libp2p (TCP, IPv4 + IPv6)
- `:8081` — HTTP API

Chain data is stored in a BadgerDB at `/tmp/badger`. Delete that directory to
start a new chain.

## Consensus

- Weighted proof of stake. The proposer for the next block is selected
  deterministically from `SHA256(lastBlockHash)` and the validators' stake.
- The proposer broadcasts a block proposal. Each validator verifies the block and
  broadcasts a vote signed over the deterministic block bytes.
- Once more than 50% of the total stake has voted, the proposer broadcasts a
  commit and the block is appended to the chain.
- Blocks are produced only while the mempool contains valid transactions; there
  is no empty-block schedule in this version.
- The proposer receives a reward transaction of 1 unit per block.
- Amounts are integer units. There are no decimals, transaction fees, or
  missed-block penalties in this version.
- System addresses: `stake` and `reward`.

## HTTP API

| Method | Path | Description |
|--------|------|-------------|
| GET | `/` | Node status |
| GET | `/block/:height` | Block by height |
| GET | `/blocks` | All blocks |
| GET | `/lastBlock` | Latest block |
| GET | `/txs` | Mempool size as plain text |
| GET | `/addr/:address` | Wallet balance and nonce (hex address) |
| POST | `/tx` | Submit a signed transaction |

Transaction body:

```json
{
  "from": "<base64 public key>",
  "to": "<base64 public key>",
  "amount": 10,
  "timestamp": 1700000000000,
  "nonce": 3,
  "signature": "<base64 signature>"
}
```

## Configuration

The database path, network ports, bootstrap peers, genesis key, and block reward
are hardcoded in `chain/`, `database/`, and `p2p/constants.go`.

The validator key (`.env`), the libp2p identity (`.node.key`), and the database
directory are not tracked by git.

## Project layout

- `chain/` — blocks, transactions, validators, mempool, proposer selection
- `p2p/` — libp2p host, GossipSub, DHT discovery, block sync
- `database/` — BadgerDB persistence for blocks, wallets, and validators
- `api/` — Fiber HTTP API
