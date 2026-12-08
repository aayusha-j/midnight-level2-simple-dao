# Simple DAO — Midnight Network

![CI](https://github.com/aayusha-j/midnight-level2-simple-dao/actions/workflows/ci.yml/badge.svg)

![Network](https://img.shields.io/badge/network-Midnight%20Preview-8b5cf6) ![Language](https://img.shields.io/badge/contract-Compact-6366f1) ![License](https://img.shields.io/badge/license-MIT-green) ![Tests](https://img.shields.io/badge/tests-9%20passing-brightgreen)

A governance system where token holders can submit proposals and vote on how to spend a shared treasury. Once a voting threshold (quorum) and deadline are met, approved proposals are automatically executed and funds are released — while every individual ballot stays private.

## Project Vision

Treasury governance today is all-or-nothing: either the books are fully public and individual votes leak, or everything hides behind a trusted party. Simple DAO shows a middle path enabled by Midnight's zero-knowledge circuits: the community can **audit everything that matters** (what is being proposed, how much, who is eligible to vote) while **no one can tell how any single member voted**. Votes are proven correct without revealing the ballot — a member's credential and their yes/no choice exist only inside a ZK proof and are discarded the moment it is submitted. This matters for real DAOs because vote-buying, coercion and retaliation all depend on voters being identifiable; privacy is what makes governance safe to participate in. Midnight's Compact language lets us put commitments and nullifiers on-chain while keeping the secrets that back them provably unrevealed.

## Initial Idea

The initial idea behind this project was to build a privacy-focused Decentralized Autonomous Organization (DAO) using the Midnight network and Compact language.

In traditional blockchain applications, a lot of information is visible to everyone. While this provides transparency, it can also expose some sensitive information about users and their participation. So, the main goal of this project was to understand how a DAO can provide transparent and verifiable governance while still keeping important user information private.

The Simple DAO allows members to take part in proposals and voting while keeping their individual credentials and voting choices private. Zero-knowledge proofs are used to show that the required conditions are satisfied without actually revealing the private information.

Through this project, I wanted to understand how blockchain transparency and privacy can work together and how Midnight can be used to build a more private and secure decentralized governance system.

## Problem

In a normal blockchain-based voting system, a lot of information can be visible publicly. This is useful for transparency, but it can also reveal sensitive information about users and their participation.

For a DAO, members should be able to prove that they are allowed to vote without revealing their private credentials or showing how they voted. This can be difficult to achieve when all the information is stored publicly on a blockchain.

## Solution

This project uses the Midnight network and Compact language to build a DAO that combines transparency with privacy.

The DAO keeps important information such as proposals and voting results available on-chain, while private credentials and individual voting choices are kept hidden. Zero-knowledge proofs allow members to prove that they are eligible to participate without revealing their private information.

This makes it possible to have a transparent and verifiable DAO while still protecting the privacy of individual members.

## Smart Contract Deployment

- **Network:** Preview
- **Deployed contract address:** `48bd1323473b73840cd8474f36fb58051cb50f52413f733f43ec334588005c9f`
- **Deployer wallet address:** `mn_addr_preview1k9elxqmx6qwf34wqm29nzhrmavp7v50qn4scafv2778q8430zrrqhe238y`

## Live Demo

[https://midnight-level2-simple-dao-app.vercel.app/](https://midnight-level2-simple-dao-app.vercel.app/)

Connect a Midnight-compatible wallet (Lace or 1AM) on the **Preview** network to interact with it live.

## Privacy Claim

Anyone watching the Midnight blockchain can see that a wallet registered as a DAO member, that a spending proposal was submitted (its title, amount, and recipient), and the running tally of yes/no votes. What they **cannot** see: which specific address cast which vote, or the membership secret used to register — only a zero-knowledge commitment to it is ever recorded on-chain. Governance stays anonymous while remaining fully auditable.

## Demo Video

[https://youtube.com/shorts/AqpnNYozGSU?si=TE-sGV9aKbTrcqe6](https://youtube.com/shorts/AqpnNYozGSU?si=TE-sGV9aKbTrcqe6)

**Level 3 update:** This video demonstrates the full dApp flow (wallet connect → proof generation → proposal submission → private vote), the passing CI pipeline, and the terminal output of all 9 tests.

## Key Features

- **Private membership.** A member registers with a 32-byte credential; only its `persistentHash` commitment is stored on-chain. The secret never touches the ledger.
- **Anonymous voting.** `vote()` proves the caller owns a registered credential and applies exactly one tally increment — without revealing which member voted or whether it was yes or no. An observer sees only an opaque nullifier (preventing double votes) and the aggregate yes/no counts.
- **Public, auditable proposals.** Titles, payout amounts, recipients, deadlines and quorums are public on-chain so the community can weigh each spending request.
- **Automatic execution.** Once the deadline passes, `executeProposal()` resolves every open proposal: it debits the treasury and marks the proposal `Executed` when `yes >= quorum && yes > no && treasury covers the amount`, otherwise `Rejected`.
- **Zero-knowledge proofs throughout.** Every private action is wrapped in a circuit and labeled *"Proved without revealing your input"* in the UI.
- **Live indexer reads.** The frontend reads contract state (treasury, members, proposals) directly from the Midnight indexer.
- **CLI + React dApp.** Drive the DAO from the terminal (`npm run cli`) or from the browser wallet UI.

## Future Scope

- **Coin-backed treasury.** Today the treasury is a `Uint<64>` ledger value; wire it to a real Midnight coin/FT so `executeProposal` performs an actual transfer to the recipient.
- **Vote-weighting.** Extend the voting circuit so ballots are weighted by the voter's token balance held at the proposal deadline.
- **Delegation & squads.** Add circuits for delegate voting and multi-sig execution of payouts.
- **Snapshot membership.** Freeze the eligible-member set at proposal creation time for fair, race-free quorums.
- **Mainnet path.** Migrate from Preview to Midnight mainnet with a formal audit of the compact circuits and key-management hardening.
- **Receipts & off-chain tally proofs.** Publish zk-proofs that the aggregate tally matches the sum of private votes for third-party verifiers.

## Tech Stack

- **Contract:** Compact (`pragma language_version 0.23`) compiled with the Midnight `compact` compiler.
- **Runtime/SDK:** `@midnight-ntwrk/compact-runtime`, `midnight-js-*` packages (contracts, indexer public-data provider, HTTP proof provider, node ZK-config provider, level private-state provider, network-id).
- **Tests:** Vitest — headless testkit driving the compiled JS circuits (no node/proof-server/Docker required).
- **Frontend:** React 18 + Vite 6 + TypeScript, using the Midnight DApp Connector API (`window.midnight`), the 1am-wallet adapter patterns, and the hosted Preview proof server.
- **Tooling:** npm, tsx, Node 22, Docker Compose (optional local devnet: `node :9944`, `indexer :8088`, `proof-server :6300`).

## Local Development

### 0. Prerequisites

- Node.js **22+** and npm 10+.
- `compact` compiler on your `PATH` (`compact --version`).
- (Preview deploys) a funded Preview wallet — see Deploy below.
- (Optional) Docker with the Midnight devnet images for a local `undeployed` network.

### 1. Install

```bash
npm install
npm --prefix frontend install
```

### 2. Compile the contract

```bash
npm run compile
```

Generates `contracts/managed/simple-dao/` (circuits + JS bindings). Artifacts are gitignored.

### 3. Run the headless tests

```bash
npm run test
```

9 tests covering circuit logic, the full proposal lifecycle (submit → vote → auto-execute), double-vote prevention, deadline enforcement, and — critically — that **private inputs are never exposed** in any ledger output or circuit result.

### 4. Optional local devnet (Docker)

```bash
npm run setup:devnet   # docker compose up -d --wait  (node, indexer, proof-server)
npm run setup          # fund genesis wallet, prepare DUST
```

### 5. Deploy to Preview

```bash
# 1) Fund the wallet first (0 tNIGHT to start):
npm run check-balance   # prints your wallet address + tNIGHT balance
#    → send tNIGHT to that address via
#      https://midnight-tmnight-preview.nethermind.dev/  (or /faucet.preview.midnight.network)
#      and wait for the transaction to confirm.

# 2) Point the hosted proof server at Preview (no local Docker needed):
export MIDNIGHT_PROOF_SERVER=https://proof-server.preview.midnight.network

# 3) Deploy (waits up to 10 min for funds if balance is still 0):
npm run deploy -- --network preview
```

On success the contract address is printed, saved to `.midnight-state.json`, and written into `frontend/.env.local` as `VITE_DAO_CONTRACT_ADDRESS=...`.

### 6. Run the CLI

```bash
npm run cli -- --network preview
```

Interactive menu: register as a member, submit a proposal, vote, execute (or reject) proposals, and print live on-chain state.

### 7. Run the React dApp

```bash
npm run frontend:dev      # dev server with HMR
npm run frontend:build    # typecheck + production build (zero errors)
```

Install the Midnight Wallet browser extension, connect to **Preview**, and interact with the deployed contract. Reads come from the indexer; writes are proven in your wallet and submitted on-chain.

## Screenshots

### Preview Contract Deployment

The Simple DAO contract was successfully deployed to the Midnight Preview network.

![Preview Contract Deployment](screenshots/deployment.png)

### Preview Faucet

The deployment wallet was successfully funded using the Midnight Preview faucet.

![Preview Faucet](screenshots/faucet.png)

### Contract Compilation

The Compact contract was successfully compiled and four circuits were generated: `executeProposal`, `registerMember`, `submitProposal`, and `vote`.

![Contract Compilation](screenshots/compile.png)



### Test Results

The test suite completed successfully with 9 passing tests covering circuit logic, state transitions, proposal lifecycle, and privacy behavior.

![Test Results](screenshots/tests.png)

### Level 3 — Full Test Suite (9 Passing)

Level 3 submission: all 9 tests passing, covering circuit logic, state transitions, and the private-inputs-never-exposed guarantee.

![Level 3 Test Output](screenshots/level3-tests.png)

### Hosting

`frontend/vercel.json` and `frontend/netlify.toml` (+ `public/_redirects`) provide SPA rewrites for Vercel and Netlify deploys.

## Privacy Model

### What is PUBLIC

- DAO proposals and their details
- Treasury state
- Member commitments
- Vote nullifiers
- Aggregate voting results
- Contract address and network

### What is PRIVATE

- The member's original 32-byte credential
- Individual yes/no voting choice
- Private witness values used by the circuits

### What the User PROVES Without Revealing

A member can prove that they have a valid registered credential and are allowed to participate in the DAO without revealing the credential itself.

When voting, the member can also prove that a valid vote was made without revealing whether the member voted yes or no. The blockchain only receives the required proof, nullifier and updated public state.

## Privacy in plain English

Everything the DAO needs to be auditable is public: proposals, the treasury, member *commitments* (hashes) and vote *nullifiers*. Everything that would identify a person or their ballot is private: the 32-byte membership credential and the yes/no choice. Those secrets are used only to build a zero-knowledge proof for one transaction and are never written to the chain. The chain — and anyone watching it — learns *that* a registered member voted on proposal N and *that* the aggregate tally moved by one. It never learns *who* or *which way*.

## Level 4 Submission

| Item | Link / Detail |
|------|---------------|
| Network | Midnight Preview (see note below) |
| Contract address | `48bd1323473b73840cd8474f36fb58051cb50f52413f733f43ec334588005c9f` |
| Live demo | https://midnight-level2-simple-dao-app.vercel.app/ |
| Demo video | [PASTE LEVEL 4 VIDEO LINK] |
| CI/CD | [GitHub Actions workflow](.github/workflows/ci.yml) (badge at top of this README) |
| Usage guide | [docs/USAGE.md](docs/USAGE.md) |
| Product X profile | https://x.com/AayushaJagtap |

**Network note:** Level 4 accepts Preprod or Preview, and this MVP is deployed and verifiable on Preview. I tried Preprod first, but Midnight retired its hosted Preprod indexer and RPC on 9 October 2026 and moved Preprod to Blockfrost-hosted endpoints that need a project token. I plan to move the app to Preprod for Level 5.

## Architecture

```
  Member's browser                                   Midnight Preview
 ┌─────────────────────┐   connect / approve tx   ┌───────────────────┐
 │ React + Vite dApp   │ ───────────────────────► │ 1AM / Lace wallet │
 │ (Vercel)            │ ◄─────────────────────── │ (DApp Connector)  │
 └─────────┬───────────┘      signed + proven     └─────────┬─────────┘
           │                                                │ submit tx
           │ read state (treasury, members,                 ▼
           │ proposals, tallies)                  ┌───────────────────┐
           │                                      │ Midnight node     │
           ▼                                      │ + Simple DAO      │
 ┌─────────────────────┐   indexes chain data     │ Compact contract  │
 │ Midnight indexer    │ ◄─────────────────────── └───────────────────┘
 └─────────────────────┘

 Private witness (credential, yes/no choice) -> ZK proof made for the transaction
 -> only commitments, nullifiers and tallies reach the public ledger.
```

## CI/CD

A GitHub Actions workflow runs on every push and pull request to `main`. It installs Node 22, installs the Compact toolchain pinned to the Preview-compatible compiler, compiles the contract, runs the Vitest suite (9 tests, including a check that private inputs never appear in ledger output), and builds the frontend.

## Usage Guide

Step-by-step instructions for non-technical users are in [docs/USAGE.md](docs/USAGE.md).

## Product X Profile

https://x.com/AayushaJagtap
