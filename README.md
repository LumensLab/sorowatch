# sorowatch
 

> A self-hostable, production-ready indexer for Soroban smart contract events
> on the Stellar network. Stream, decode, store, and query contract events via
> a clean REST API.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![Drips Wave Program](https://img.shields.io/badge/Drips-Wave%20Program-blue)](https://drips.network)

---

## 📖 Overview

Soroban smart contracts emit typed events that are critical for building
reactive frontends, analytics dashboards, and off-chain automation. However,
raw RPC polling is fragile, slow, and hard to query historically.

`soroban-event-indexer` solves this by providing a robust pipeline that:

- **Streams** events from any Soroban contract using Stellar's RPC
  `getEvents` API
- **Decodes** XDR-encoded event topics and data into human-readable JSON
- **Stores** them in PostgreSQL with full ledger metadata
- **Exposes** them via a paginated, filterable REST API

---

## 🏗 Technical Architecture

| Layer | Technology |
|---|---|
| Runtime | Node.js 20 + TypeScript |
| Stellar Integration | @stellar/stellar-sdk (RPC event streaming) |
| XDR Decoding | js-xdr + custom type registry |
| Database | PostgreSQL 15 |
| Migrations | Raw SQL (no ORM) |
| API Framework | Express.js 5 |
| Auth | Optional JWT middleware |
| Containerization | Docker + Docker Compose |
| Logging | Winston + structured JSON logs |

### Data Flow
