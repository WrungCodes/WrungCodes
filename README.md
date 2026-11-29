<p align="center">
  <img src="./banner.svg" alt="Daniel Fayemi. Infrastructure that money and blockchain data move through." width="100%">
</p>

<p align="center">
  <a href="https://danielfayemi.com"><img src="https://img.shields.io/badge/Website-danielfayemi.com-1c1917?style=flat-square" alt="Website"></a>
  <a href="https://www.linkedin.com/in/danielfayemi"><img src="https://img.shields.io/badge/LinkedIn-danielfayemi-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:danieltosinfayemi@gmail.com"><img src="https://img.shields.io/badge/Email-danieltosinfayemi%40gmail.com-9a3412?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
</p>

I build the parts of crypto and payment systems users never see but feel immediately when they break: indexers, chains, node runtimes, wallets, and deposit and withdrawal flows that stay correct when chains reorg, nodes fail, or events arrive twice.

**Now:** team lead on [Shinzo Network](https://github.com/shinzonetwork) at Source Network, a decentralized indexing network where validators index chain data as it is produced and hosts serve it with proofs back to the chain.

## Featured work

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>View Creator + ViewBundle</h3>
      <p>The CLI developers use to define, validate, bundle and deploy views to Shinzo, built on ViewBundle, a wire format I designed for putting views on-chain: ordered WASM packing, zstd compression, size-capped decompression, header edits without touching the payload.</p>
      <p><b>4.37 MB → 1.10 MB</b> per view. Libraries in <a href="https://github.com/shinzonetwork/viewbundle-go">Go</a> and <a href="https://github.com/shinzonetwork/viewbundle-js">TypeScript</a>.</p>
      <p><code>Go</code> <code>TypeScript</code> <code>zstd</code> · <a href="https://github.com/shinzonetwork/shinzo-view-creator">verify →</a></p>
    </td>
    <td width="50%" valign="top">
      <h3>ShinzoHub</h3>
      <p>The Cosmos SDK chain that coordinates the network: EVM precompiles, IBC and Interchain Accounts messaging to SourceHub, view and pool registries, settlements.</p>
      <p><code>Go</code> <code>Cosmos SDK</code> <code>EVM</code> · <a href="https://github.com/shinzonetwork/shinzohub">verify →</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>Nosana node engine</h3>
      <p>Rebuilt a decentralized GPU node from a one-job runner into a persistent execution engine for AI inference: dependency-ordered operation groups, per-operation start, stop and restart, cancellation, live logs.</p>
      <p><code>TypeScript</code> <code>Solana</code> <code>Docker</code> · <a href="https://github.com/nosana-ci/nosana-cli/commits?author=WrungCodes">verify →</a></p>
    </td>
    <td width="50%" valign="top">
      <h3>Shinzo host client</h3>
      <p>Planned and building the new foundation of the gateway between applications and the network: CLI, configuration, HTTP server, DefraDB lifecycle, operator key derivation.</p>
      <p><code>Go</code> <code>DefraDB</code> <code>libp2p</code> · <a href="https://github.com/shinzonetwork/shinzo-host-client">verify →</a></p>
    </td>
  </tr>
</table>

**Before that, private code:** reorg-safe indexers and exactly-once event processing at Bitvavo, Cashlink fiat rails at Binance, a scaffolding tool at LATOKEN that cut chain integrations from 2 months to 1 week, and a wallet built from scratch to 600,000+ users at Patricia.

## Stack

![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![Solidity](https://img.shields.io/badge/Solidity-363636?style=flat-square&logo=solidity&logoColor=white)
![Cosmos SDK](https://img.shields.io/badge/Cosmos_SDK-2E3148?style=flat-square)
![Solana](https://img.shields.io/badge/Solana-9945FF?style=flat-square&logo=solana&logoColor=white)
![Ethereum](https://img.shields.io/badge/Ethereum-3C3C3D?style=flat-square&logo=ethereum&logoColor=white)
![Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)

## Timeline

| When | Where | Role |
|---|---|---|
| **2025 → now** | Source Network | Senior Software Engineer, Team Lead |
| 2024 → 2025 | Nosana | Senior Software Engineer, contract |
| 2023 → 2024 | Bitvavo | Senior Software Engineer |
| 2022 → 2023 | Binance | Senior Software Engineer, Team Lead |
| 2021 → 2022 | LATOKEN | Blockchain Integration Lead, contract |
| 2018 → 2021 | Patricia | Founding Engineer, Team Lead |
