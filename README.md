# Guarantee Protocol

Guarantee Protocol is an on-chain settlement protocol for peer-to-peer agreements. Participants agree to terms off-chain, commit to those terms on-chain, and let a smart contract enforce the settlement routes encoded in the agreement.

> **Current status: experimental, unaudited MVP. Policy v4 contracts are deployed on nine EVM mainnets, but deployment is not an independent security audit or acceptance for real-funds use. Public testnet acceptance is not documented here.**

## What this repository documents

- The protocol's purpose, architecture, and operating principles.
- The behavior of the current Solidity policy version 4 implementation.
- Explicit limitations and risks, including the absence of arbitration.

The versioned implementation specification is in [`docs/protocol-v4.md`](docs/protocol-v4.md). The implementation and Foundry tests are in [`guarantee-protocol/solidity-escrow`](https://github.com/guarantee-protocol/solidity-escrow). The public website is [guaranteeprotocol.com](https://guaranteeprotocol.com/).

## Protocol at a glance

1. A client creates an agreement with a provider, token amount, deadlines, review period, and a hash of the terms.
2. The provider accepts the agreement.
3. The client funds the contract.
4. The provider submits an evidence hash; the client may approve, or a permissionless timeout route may settle the agreement.
5. Settlement credits the relevant parties. Each recipient withdraws their credit separately.

The contract holds tokens while an agreement is funded and applies only the settlement routes defined by its policy. It does not host documents or decide whether work is good or evidence is truthful. Parties must exchange and preserve the human-readable terms and evidence outside the contract.

## Design principles

- **Rules before funding:** the agreement terms and settlement routes are set before funds are committed.
- **Wallet-authorized actions:** participants use their wallets; the protocol does not require a custodial account.
- **Verifiable execution:** token movements and contract state changes can be checked on-chain.
- **Limited contract authority:** the current implementation has no administrator withdrawal or upgrade mechanism.
- **Clear boundaries:** a hash commits to data; it does not prove that the data is true or that a party has seen it.

## Current implementation and scope

Policy v4 is a single-agreement Solidity implementation for six-decimal ERC-20 tokens. It charges a 1.5% settlement fee capped at 10 tokens. The fee is applied to funded closures, including refunds and mutual cancellations. See the [v4 specification](docs/protocol-v4.md) for exact rules and boundary conditions.

The current implementation does **not** provide arbitration, dispute resolution, multiple funded milestones within one agreement, identity verification, document storage, or a durable off-chain indexer. A submitted delivery can be settled to the provider after the review period if the client does not act.

Policy v4 contracts have been deployed on nine EVM mainnets. Their deployment receipts, contract code and policy parameters were checked against the configured addresses on 2026-12-06. See the [mainnet deployment record](docs/deployments.md) for networks, addresses and transaction hashes. This verification does not establish operational readiness, an independent audit or user safety.

## Repository status

This repository is documentation, not a formal verification report or security audit. The implementation is an experimental MVP. Passing local tests does not establish safety for production use.

## Contributing and licensing

Corrections and implementation-aligned clarifications are welcome. Keep proposed features clearly labelled as proposals until implemented and tested. A repository-wide license has not yet been selected.
