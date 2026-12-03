<div align="center">

# AnonVote

### Private decision infrastructure for organizations on Stellar

Anonymous ballots. Verifiable results. Tamper-proof records.

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](./LICENSE)
[![CI](https://github.com/AnonVote/anonvote/actions/workflows/ci.yml/badge.svg)](https://github.com/AnonVote/anonvote/actions/workflows/ci.yml)
[![Node.js](https://img.shields.io/badge/node-%3E%3D20-brightgreen)](https://nodejs.org)
[![Stellar](https://img.shields.io/badge/built%20on-Stellar-6f42c1)](https://stellar.org)
[![Soroban](https://img.shields.io/badge/smart%20contracts-Soroban-1f2937)](https://soroban.stellar.org)
[![Accessibility](https://img.shields.io/badge/WCAG-accessible-orange)](#accessibility)

**[🚀 Live demo](https://anonvote-app.vercel.app/)** · [Quick start](#quick-start) · [How it works](#how-it-works) · [Privacy model](#privacy-model) · [API](#api) · [Contributing](#contributing)

<img src="./apps/frontend/public/anonvote_hero.png" alt="AnonVote hero" width="820" />

</div>

---

## The problem

Organizations such as DAOs, cooperatives, student unions, and boards need votes that people can trust and participants can safely answer honestly. Most tools force a trade-off:

- **Centralized polling tools** are private, but you have to trust whoever runs the server and the tally.
- **Fully on-chain voting** is verifiable, but it ties every ballot to a wallet and publishes who voted how.

AnonVote aims for both: **confidential participation and publicly verifiable outcomes**, with Stellar as the anchor of trust.

## Try it

The app is deployed at **[anonvote-app.vercel.app](https://anonvote-app.vercel.app/)**. Create a ballot, issue anonymous tokens, cast a vote, and verify the result without installing anything.

## What you get

| Guarantee                  | How AnonVote delivers it                                                |
| -------------------------- | ----------------------------------------------------------------------- |
| **Anonymous ballots**      | Cryptographic separation between voter identity and ballot              |
| **One person, one vote**   | Single-use, CSPRNG-generated voting tokens block double voting          |
| **Confidential votes**     | Ballots are encrypted with AES-256-GCM before storage                   |
| **Verifiable results**     | Outcomes are anchored on Stellar so anyone can check them independently |
| **Tamper-evident records** | Published results and audit data live on-chain, not just in a database  |

## How it works

```mermaid
sequenceDiagram
    autonumber
    participant A as Admin
    participant API as AnonVote API
    participant V as Voter
    participant S as Stellar / Soroban

    A->>API: Create ballot, upload eligible voters
    V->>API: Request voting token
    API-->>V: Anonymous single-use token
    V->>API: Submit encrypted vote + token
    API->>API: Validate token, store encrypted ballot
    A->>API: Close ballot and publish results
    API->>S: Anchor results on-chain
    Note over V,S: Anyone can verify the outcome independently
```

1. **Admin** creates a ballot and uploads the eligible voter list.
2. **Voters** receive anonymous tokens that are not linked to their identity.
3. **Votes** are encrypted and submitted with a token.
4. **Results** are published and anchored to Stellar.
5. **Anyone** can verify the outcome against the on-chain record.

## Features

**Voting modes**

- Standard single-choice ballots
- Weighted and delegated voting
- Ranked-choice voting

**Privacy and integrity**

- Anonymous token issuance
- Encrypted vote submission
- Blockchain audit trail and public verification

**Platform**

- Rate limiting on sensitive endpoints
- Email notifications
- Mobile-responsive, WCAG-accessible UI

## Quick start

**Prerequisites:** Node.js 20+, pnpm, Docker (for PostgreSQL), and a Stellar [Testnet account](https://laboratory.stellar.org/#account-creator?network=test).

```bash
# 1. Clone and install
git clone https://github.com/AnonVote/anonvote.git
cd anonvote
pnpm install

# 2. Configure environment
cp .env.example .env        # then fill in your values

# 3. Start the database and run migrations
docker-compose up -d
pnpm --filter backend run db:migrate

# 4. Run everything in dev mode
pnpm run dev
```

The frontend is served at **http://localhost:5173**.

## Architecture

```
anonvote/
├── apps/
│   ├── backend/        Express + TypeScript API, Prisma ORM
│   └── frontend/       React 18 + Vite + Tailwind UI
├── packages/
│   ├── crypto/         Encryption, hashing, and token primitives
│   └── contracts/      Soroban smart contracts (Rust/WASM)
├── docs/               API reference and protocol notes
└── docker-compose.yml  Local PostgreSQL
```

| Layer      | Technology                          |
| ---------- | ----------------------------------- |
| Frontend   | React 18, Vite, TailwindCSS         |
| Backend    | Node.js, Express, TypeScript        |
| Database   | PostgreSQL 15, Prisma               |
| Blockchain | Stellar SDK, Soroban (Rust/WASM)    |
| Crypto     | AES-256-GCM, SHA-256, CSPRNG tokens |
| Testing    | Vitest, React Testing Library       |

## Privacy model

| Property                 | Mechanism                                                 |
| ------------------------ | --------------------------------------------------------- |
| Unlinkable               | No database join exists between voter identity and ballot |
| Encrypted                | Votes are stored as AES-256-GCM ciphertext                |
| Pseudonymous identifiers | Voter identifiers are SHA-256 hashed                      |
| Verifiable               | Published results are anchored on Stellar                 |

### Trust assumptions and limitations

Being upfront about what AnonVote does and does not protect against is part of the design.

- **Who holds the decryption key, and when is it used?** [fill in: key custody and tally process]
- **Identifier hashing:** [fill in: salting / keyed hashing details for voter identifiers]
- **What an admin or server operator can and cannot see:** [fill in]
- **Out of scope:** [fill in, e.g. coercion resistance, network-level metadata]

## API

| Method | Endpoint                 | Description              |
| ------ | ------------------------ | ------------------------ |
| `POST` | `/api/organizations`     | Register an organization |
| `POST` | `/api/ballots`           | Create a ballot          |
| `POST` | `/api/tokens`            | Request a voter token    |
| `POST` | `/api/votes`             | Submit a vote            |
| `GET`  | `/api/results/:ballotId` | Get published results    |

Full reference: [docs/API.md](./docs/API.md)

## Testing

```bash
pnpm run test                      # everything
pnpm run test --filter=crypto      # crypto package only
pnpm run test --filter=backend     # backend only
```

## Accessibility

The UI is built to WCAG guidelines and works on mobile. Accessibility issues are treated as bugs; please report them.

## Roadmap

- [ ] [fill in: next 3 to 5 milestones]

## Contributing

Contributions are welcome, from first PRs to hard protocol and cryptography work.

- Read [CONTRIBUTING.md](./CONTRIBUTING.md) for setup, code style, and PR expectations.
- Issues are written with a clear **Problem**, **Scope**, **Relevant files**, and **Acceptance criteria** so you can start without guessing.
- Open an issue before large changes so we can agree on the approach.

## License

[MIT](./LICENSE)
