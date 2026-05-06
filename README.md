# Shadow Audit: Tokemak v2

**Difficulty**: Advanced (7 days)
**Prerequisite**: [Yearn V2 Build Module](https://academy.zealynx.io/modules/yearn-v2)
**Original Contest**: [Sherlock 2023-06 Tokemak](https://github.com/sherlock-audit/2023-06-tokemak)
**Verified Findings**: 6 representative (4 High + 2 Medium) selected from a contest pool of 33 (14 H + 19 M)
**SLOC**: ~3,700 (estimated, ~100 Solidity files in scope)

---

## Start Your Audit

1. Sign in at [academy.zealynx.io/shadow-arena/tokemak-v2](https://academy.zealynx.io/shadow-arena/tokemak-v2)
2. Click "Begin Audit" to start your 7-day individual timer
3. Review the source in this repo (see "Source Code" below)
4. Submit findings via the Academy UI as you discover them
5. When the timer expires, your submissions are scored against the verified findings

---

## What Is Tokemak v2?

Tokemak v2 is **NOT a Yearn V2 fork**. It is a **sibling architecture**: an Autopilot Vault (LMP) layer plus per-destination Destination Vaults that route capital into Curve, Balancer, Maverick, Convex, and Aura. The team built the multi-strategy primitives from scratch rather than forking Yearn.

This Shadow Arena is your **graduation audit**. The reason: many of the same problems Yearn V2 solved with specific defense patterns appear in Tokemak v2 in different code shapes. Yearn V2 fixed first-depositor inflation with virtual offsets; Tokemak's LMPVault has its own first-depositor exposure. Yearn V2 solved profit-window arbitrage with locked profit degradation; Tokemak's `updateDebtReporting` has its own front-run window. Yearn V2 caps fee components and uses fee-as-share-mint; Tokemak has its own fee-mint formula that mints the wrong number of shares.

If you can find Yearn-V2-class bugs in code that does not look like Yearn V2, you have internalized the patterns.

Architecture, at a high level:

- **LMPVault** (Liquidity Management Pool Vault): the user-facing vault. Allocates BOLD across multiple Destination Vaults.
- **DestinationVault**: per-destination strategy vault. Wraps a Curve / Balancer / Maverick LP position with auto-compounding.
- **LMPVaultRouter**: batched vault operations from a single transaction.
- **destinations/**: protocol-specific adapters (Curve, Balancer, Maverick, Convex, Aura).
- **oracles/**: Chainlink, Tellor, and on-chain LP price oracles.
- **rewarders/**, **strategy/**, **liquidation/**, **swapper/**: supporting infrastructure.
- **SystemRegistry.sol**: top-level registry tying every component together.

---

## Source Code

The contest source is included as a git submodule pointing to the original Sherlock contest repo:

```bash
git submodule update --init --recursive
```

In-scope code lives under `source/v2-core-audit-2023-07-14/src/`. Top-level subdirectories:

| Directory | Description |
|-----------|-------------|
| `vault/` | LMPVault, DestinationVault variants, router |
| `destinations/` | Curve, Balancer, Maverick, Convex, Aura adapters |
| `oracles/` | Chainlink, Tellor, Curve LP, Balancer LP, Maverick LP oracles |
| `rewarders/` | AbstractRewarder + reward distribution |
| `stats/` | LST + pool calculator stats |
| `strategy/` | Strategy logic |
| `liquidation/` | LiquidationRow, AsyncSwapperRegistry |
| `swapper/`, `staking/`, `security/`, `access/` | Supporting infrastructure |
| `SystemRegistry.sol` | Top-level system registry |

See `source/v2-core-audit-2023-07-14/README.md` for the official scope statement.

---

## Mapping to the Yearn V2 Build Module

The 6 selected findings each map to a section of the [Yearn V2 Build module](https://academy.zealynx.io/modules/yearn-v2), framed as "Yearn V2 solved this with X. Tokemak's sibling design re-derived it differently and missed Y":

- **Cached totalAssets diverges from actual** and is arbitrageable (Section 13: Locked Profit Degradation)
- **`updateDebtReporting` can be front-run** to dump losses on later withdrawers (Section 11: Vault report cycle)
- **Performance fee mints incorrect number of shares** (Section 16: Vault Fees, fee-as-share-mint dilution math)
- **Gain from LMPVault can be stolen** via deposit-then-trigger-report (Section 11: gain/loss reporting)
- **Curve read-only reentrancy check** is no-op for pools without `owner()` (oracle integrity)
- **Tellor fallback uses 30-minute delay** and returns stale price in volatile markets (oracle integrity)

If you completed the Build module, the bug families are familiar even when the code looks unfamiliar. That is the test.

---

## License

This repository is for educational use. The original Tokemak v2 source is licensed by Tokemak under its own terms (see the submodule for details).
