# Daniel Fayemi

Backend engineer. I build the infrastructure that money and blockchain data move through: indexers, node runtimes, wallets, and deposit and withdrawal systems that have to stay correct when chains reorg, nodes fail, or events arrive twice.

Mostly Go and TypeScript. Toronto.

## Now

**[Shinzo Network](https://github.com/shinzonetwork) at Source Network.** Shinzo is a decentralized indexing network: validators index chain data as it is produced, and hosts serve it with proofs back to the chain. I'm a team lead and have worked across most of the stack:

- [ShinzoHub](https://github.com/shinzonetwork/shinzohub), the Cosmos SDK chain that coordinates the network: set up the chain, enabled the EVM, built precompiles, IBC and ICA messaging with SourceHub, the view and pool registries, and settlements. Go.
- [ViewBundle](https://github.com/shinzonetwork/viewbundle-go): designed the wire format for deploying views on-chain (ordered WASM packing, zstd, size-capped decompression) and wrote the Go and TypeScript libraries. Cut a 4.37 MB view to 1.10 MB.
- [Host client](https://github.com/shinzonetwork/shinzo-host-client): planned and building the new foundation: CLI, config, HTTP server, DefraDB lifecycle, operator keys. Go.
- [View creator](https://github.com/shinzonetwork/shinzo-view-creator), the CLI developers use to define, validate, bundle and deploy views. Go.
- Indexer attestation in the [outpost contract](https://github.com/shinzonetwork/shinzo-outpost-contract) (Solidity) and WASM data transforms in [wasm-bucket](https://github.com/shinzonetwork/wasm-bucket) (Rust).

## Before

**[Nosana](https://github.com/nosana-ci/nosana-cli)**, decentralized GPU network on Solana. Rebuilt the node from a one-job runner into a persistent execution engine for AI inference: multi-operation jobs run in dependency-ordered groups, per-operation start, stop and restart, cancellation, log streaming. [My commits](https://github.com/nosana-ci/nosana-cli/commits?author=WrungCodes).

**Bitvavo, Binance, LATOKEN, Patricia.** Exchange and wallet infrastructure: reorg-safe indexers, exactly-once event processing with the Outbox pattern, multi-chain deposits and withdrawals across Solana, EVM chains, Bitcoin, NEAR, Cardano and others, fiat-to-crypto rails, and a wallet built from scratch to 600,000+ users. That code is private.

## Side projects

- [flutechain](https://github.com/WrungCodes/flutechain): an EVM-compatible blockchain in Go, built to understand one end to end.
- [crypto-blockchain-provider](https://github.com/WrungCodes/crypto-blockchain-provider): one interface for sending, balances and address generation across BTC, ETH, ERC-20 and Helium.

[danielfayemi.com](https://danielfayemi.com) · [LinkedIn](https://www.linkedin.com/in/danielfayemi)
