# Policy v4 mainnet deployments

Policy v4 escrow contracts have been deployed on the nine EVM networks below. On 2026-12-06, the deployment receipt for each transaction was successful, the receipt contract address matched the configured address, contract code was present, and read-only calls matched the configured token, fee recipient, policy version 4, 1.5% fee and 10-token fee cap. These checks are not an independent audit, source-code verification by a block explorer, or acceptance testing with real funds.

| Network | Chain ID | Escrow contract | Deployment transaction |
|---|---:|---|---|
| Ethereum | 1 | [`0xcebcc3bffb69641a4b3062fb5e482cdde3bd1a85`](https://etherscan.io/address/0xcebcc3bffb69641a4b3062fb5e482cdde3bd1a85) | `0xe115be0d7f57c2a8ab49a1f898b8ede133c3bd77782b3119ff64485777187f3a` |
| OP Mainnet | 10 | [`0xbca5fc8b4158d4e4e600c5e7cd211fda83e896a7`](https://optimistic.etherscan.io/address/0xbca5fc8b4158d4e4e600c5e7cd211fda83e896a7) | `0x65c99bacabd3dd0cb3f95d2dd044552f0b41609309a365ffc252a87bdf15c0df` |
| Polygon PoS | 137 | [`0xbca5fc8b4158d4e4e600c5e7cd211fda83e896a7`](https://polygonscan.com/address/0xbca5fc8b4158d4e4e600c5e7cd211fda83e896a7) | `0x364617938c684ccf38fd71a9a553c7993ca3ef69ca8e2624373cf87a346bfa6d` |
| Monad | 143 | [`0xbca5fc8b4158d4e4e600c5e7cd211fda83e896a7`](https://monadscan.com/address/0xbca5fc8b4158d4e4e600c5e7cd211fda83e896a7) | `0x313c69dd75c3a8a7283f7e38e3f8f53358e9d2d77134307a3fd5761547846f34` |
| HyperEVM | 999 | [`0xbca5fc8b4158d4e4e600c5e7cd211fda83e896a7`](https://hyperevmscan.io/address/0xbca5fc8b4158d4e4e600c5e7cd211fda83e896a7) | `0xe982ad180b7fc2216c6ed4a5c6a82da2fb6ad9b2abda32205a7083a6e103553b` |
| Base | 8453 | [`0xbca5fc8b4158d4e4e600c5e7cd211fda83e896a7`](https://basescan.org/address/0xbca5fc8b4158d4e4e600c5e7cd211fda83e896a7) | `0x982c2d9c5002c1a2b1e884a00542e613ee6807c7264c31b2b37d901f9343cebe` |
| Arbitrum One | 42161 | [`0xbca5fc8b4158d4e4e600c5e7cd211fda83e896a7`](https://arbiscan.io/address/0xbca5fc8b4158d4e4e600c5e7cd211fda83e896a7) | `0x6e4311c5794dee25e87df9019e0a55bab085282d599b1646c22e78c5090c2506` |
| Avalanche C-Chain | 43114 | [`0xbca5fc8b4158d4e4e600c5e7cd211fda83e896a7`](https://snowtrace.io/address/0xbca5fc8b4158d4e4e600c5e7cd211fda83e896a7) | `0x4993d5df4c905fd27bf2427d319177913e725484909bf8739c93a08890addb37` |
| Linea | 59144 | [`0xbca5fc8b4158d4e4e600c5e7cd211fda83e896a7`](https://lineascan.build/address/0xbca5fc8b4158d4e4e600c5e7cd211fda83e896a7) | `0xd078a589aa00daea4c1c0a84d130bf6c3cd60aa99c6c313a180b2c9cb16927e4` |

The same contract address can appear on different chains; chain ID is part of its identity. The current policy v4 has no arbitration or dispute route. The full agreement and evidence are kept outside the contract, and their hashes do not prove that real-world obligations were met. Read the [policy v4 specification](protocol-v4.md) and verify a contract's current on-chain state before interacting with it.
