# Stellar NFT Launchpad

An end-to-end NFT collection launchpad on Stellar. Deploy a Soroban NFT contract, upload metadata to IPFS, mint collections, and enforce on-chain royalties — all with a polished mint UI.

## Features

- Deploy customizable NFT collections via Soroban
- On-chain royalty enforcement on every secondary transfer
- IPFS metadata upload pipeline (Pinata integration)
- Event-driven indexer for gallery and ownership queries
- Live mint UI with wallet connection and supply counter

## Technical Architecture

- Smart Contracts: Rust + Soroban SDK. NFTCollection stores token metadata URIs, owner mappings, and configurable royalty basis-points. A transfer hook deducts royalties and routes them to the creator address.
- Metadata Pipeline: TypeScript + Pinata SDK. Reads a local assets/ folder, uploads each image + JSON file to IPFS, outputs cid_map.json used during contract initialization.
- Indexer: Node.js service streaming ledger events via stellar-sdk, filtering Mint and Transfer events, writing to a local database for fast gallery queries.

## Project Structure
stellar-nft-launchpad/
├── contracts/
│   └── nft_collection/
│       ├── src/
│       │   ├── lib.rs
│       │   └── royalty.rs
│       └── Cargo.toml
├── frontend/
│   └── src/
│       ├── components/
│       ├── hooks/
│       ├── lib/
│       └── pages/
├── indexer/src/index.ts
├── scripts/
│   ├── metadata/upload_to_ipfs.ts
│   └── deploy.sh
└── tests/
├── unit/
└── integration/
## Getting Started

### Prerequisites
- Rust + soroban-cli installed
- Node.js >= 18
- Freighter browser wallet
- Pinata API key

### Install & Run

`bash
cd scripts/metadata && npx ts-node upload_to_ipfs.ts
cd contracts/nft_collection && soroban contract build && bash ../../scripts/deploy.sh
cd indexer && npm install && npm start
cd frontend && npm install && npm run dev
Drips Wave Program
This repository participates in the Drips Wave Program — an on-chain funding mechanism that routes rewards directly to contributors who solve scoped GitHub issues.
How to Earn Rewards as a Contributor
Create a Drips account — Go to drips.network, connect your wallet (MetaMask or WalletConnect), and complete account setup.
Browse open issues — Check the Issues tab of this repo. Each issue is tagged with a complexity label:
complexity: trivial — Small fixes, docs, test coverage (~low reward)
complexity: medium — Feature additions, SDK methods, UI components (~mid reward)
complexity: high — Full contract features, security-sensitive logic (~high reward)
Claim your issue — Comment on the issue you want to work on. The maintainer will assign it to you via Drips.
Submit a PR — Fork the repo, create a branch git checkout -b feat/your-feature, and open a PR referencing the issue number.
Get paid — Once the PR is merged and verified, rewards are streamed directly to your wallet via Drips.
Contribution Guide
Fork the repo and create a branch: git checkout -b feat/your-feature
Write tests for any contract changes
Open a PR with a clear description and link to the claimed issue

License
MIT