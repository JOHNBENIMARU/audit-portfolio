# JOHNBENIMARU — Smart Contract Security Portfolio

## About

Independent smart contract security researcher focusing on EVM protocol security (Lending, AMMs, Cross-Chain Bridges, Vaults, and Staking). AI-augmented audit workflow with Foundry-first PoC methodology.

## Audit Statistics

| Metric | Value |
|---|---|
| **Audited Protocols** | 6 |
| **Total Findings** | 29 |
| **Critical** | 5 |
| **High** | 10 |
| **Medium** | 13 |
| **Low** | 1 |

_Last updated: 2026-06-13_

## Platforms
- **Immunefi** — Bug Bounties
- **Sherlock** — Audit Contests
- **CodeHawks** — First Flights (Reputation)
- **HackenProof** — Bug Bounties

## Audited Protocols & Reports

### 1. [Lend V2](./findings/2026-05-lend-v2/)
Cross-chain lending protocol built on top of LayerZero.
- **Findings**: 12 total (5 High, 7 Medium)
- **Key patterns**: Reentrancy cascade, cross-chain stale collateral, swap-and-pop index corruption, double-count rewards
- **Highlighted finding**: [LEND-002: Cross-Chain Stale Collateral leading to unbacked borrows](./findings/2026-05-lend-v2/LEND-002-stale-collateral-crosschain.md)

### 2. [Pareto USP](./findings/2026-05-pareto-usp/)
Universal Staking Protocol with epoch-based yield routing.
- **Findings**: 7 total (2 High, 4 Medium, 1 Low)
- **Key patterns**: ERC-4626 inflation, vesting clock reset, epoch state machine corruption
- **Highlighted finding**: [PARETO-001: First depositor share inflation attack in ERC4626 ParetoDollar](./findings/2026-05-pareto-usp/PARETO-001-first-depositor-inflation.md)

### 3. [SSV Network](./findings/2026-06-ssv-network/)
Distributed Validator Technology (DVT) for Ethereum staking — Immunefi bounty ($253K pool).
- **Findings**: 1 total (1 Critical)
- **Key patterns**: STATE_NOT_RESET on liquidation → double-accounting on migration
- **Highlighted finding**: [SSV-001: liquidateSSV() double-accounting on EB deviation data](./findings/2026-06-ssv-network/SSV-001-liquidation-double-accounting.md)

### 4. [YieldHarvest DAO](./findings/2026-06-yieldharvest-dao/)
Yield vault aggregator deploying ERC4626 standard.
- **Findings**: 4 total (1 Critical, 1 High, 2 Medium)
- **Key patterns**: Stale rate caching, first-depositor inflation, donation-based phantom yield, rounding direction
- **Highlighted finding**: [YIELD-002: First Depositor Inflation Attack — Missing decimalsOffset](./findings/2026-06-yieldharvest-dao/YIELD-002-first-depositor-inflation.md)

### 5. [Omnichain Finance](./findings/2026-06-omnichain-finance/)
DeFi lending protocol with cross-chain collateral systems on LayerZero.
- **Findings**: 3 total (1 Critical, 2 High)
- **Key patterns**: Cross-chain stale snapshot, LZ fee drain, unverified cross-chain liquidation
- **Highlighted finding**: [OMNI-001: Stale Collateral Snapshot Enables Unbacked Cross-Chain Borrows](./findings/2026-06-omnichain-finance/OMNI-001-stale-collateral-crosschain.md)

### 6. [StarGate Fork](./findings/2026-06-stargate-fork/)
Omni-chain liquidity bridge using LayerZero endpoints.
- **Findings**: 3 total (1 Critical, 1 High, 1 Medium)
- **Key patterns**: Message replay (no nonce), missing slippage on swap, unbounded array DoS
- **Highlighted finding**: [STAR-001: Cross-Chain Message Replay Due to Missing Nonce Validation](./findings/2026-06-stargate-fork/STAR-001-message-replay-no-nonce.md)

---

## Vulnerability Pattern Expertise

| Pattern | Instances Found | Protocols |
|---|---|---|
| Cross-chain stale state | 4 | Lend V2, Omnichain |
| ERC-4626 inflation/manipulation | 3 | Pareto, YieldHarvest |
| Reentrancy (classic + cross-function) | 2 | Lend V2 |
| State not reset on failure | 3 | Lend V2, Pareto, SSV |
| Swap-and-pop index corruption | 2 | Lend V2, Pareto |
| Missing slippage protection | 2 | Pareto, StarGate |
| LZ messaging fee drain | 2 | Lend V2, Omnichain |
| Unbounded array DoS | 2 | Pareto, StarGate |

## Skills

| Category        | Tools / Languages                              |
|-----------------|------------------------------------------------|
| Smart Contracts | Solidity, Vyper (reading)                       |
| Testing         | Foundry (forge, cast, anvil), Hardhat           |
| Static Analysis | Slither, Aderyn                                 |
| EVM Internals   | Opcodes, storage layout, calldata encoding      |
| DeFi Domains    | Lending, AMMs, Oracles, Bridges, Staking, Vaults|
| Cross-chain     | LayerZero, CCIP, Wormhole                       |

## Contact & Profile
- **GitHub**: [@JOHNBENIMARU](https://github.com/JOHNBENIMARU)
- **Twitter/X**: [@johnbenimaru](https://twitter.com/johnbenimaru)
