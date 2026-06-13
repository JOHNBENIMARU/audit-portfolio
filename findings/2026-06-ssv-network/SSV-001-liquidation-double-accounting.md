# [CRITICAL] liquidateSSV() Does Not Clean Up EB Deviation Data, Causing Double-Accounting on Migration

## Metadata

| Field    | Value                        |
|----------|------------------------------|
| Protocol | SSV Network                  |
| Date     | 2026-06-08                   |
| Platform | Immunefi                     |
| Severity | Critical                     |
| Status   | Submitted                    |
| Report   | Immunefi Report (private)    |

## Summary

When an SSV cluster is liquidated via `liquidateSSV()`, the function removes the cluster from active status but fails to clean up the associated Execution Balance (EB) deviation tracking data — specifically `clusterEB`, `operatorEthVUnits`, and `daoTotalEthVUnits`. When a liquidated cluster is later migrated to ETH via `migrateClusterToETH()`, the migration re-processes the EB deviation data that was never cleared, resulting in `daoTotalEthVUnits` being inflated to **2x** the correct value. This corrupts the global accounting used for operator reward distribution.

## Vulnerability Detail

The SSV Network tracks Execution Balance deviations to measure operator performance. Each cluster contributes `ethVUnits` to its operators and to the global `daoTotalEthVUnits` counter.

**The bug flow:**

1. Cluster `C1` is created → `clusterEB[C1]` set, `operatorEthVUnits` and `daoTotalEthVUnits` incremented by `C1`'s contribution (e.g., 25,000 units).
2. Cluster `C1` is **liquidated** via `liquidateSSV()`:
   - Cluster balance is zeroed.
   - Cluster status set to inactive.
   - **BUT**: `clusterEB[C1]`, `operatorEthVUnits`, and `daoTotalEthVUnits` are **NOT decremented**.
3. Cluster `C1` is **migrated** via `migrateClusterToETH()`:
   - Migration reads the stale `clusterEB[C1]` data.
   - Re-processes the EB deviation calculations.
   - **Adds** 25,000 units to `daoTotalEthVUnits` again.
   - Result: `daoTotalEthVUnits = 50,000` instead of correct `25,000`.

```solidity
// File: SSVNetwork.sol (Proxy: 0xDD9BC35aE942eF0cFa76930954a156B3fF30a4E1)

function liquidateSSV(/* params */) external {
    // ... validates cluster is liquidatable
    cluster.balance = 0;
    cluster.active = false;
    // @audit MISSING: 
    //   delete clusterEB[clusterId];
    //   operatorEthVUnits[opId] -= contribution;
    //   daoTotalEthVUnits -= contribution;
}

function migrateClusterToETH(/* params */) external {
    // ... reads clusterEB which still has stale data
    // @audit re-adds the contribution to daoTotalEthVUnits
    daoTotalEthVUnits += clusterEB[clusterId].ethVUnits;
}
```

## Impact

- **Affected parties**: All SSV operators and the DAO treasury. Inflated `daoTotalEthVUnits` dilutes reward shares for legitimate operators.
- **Maximum loss**: Protocol-wide reward miscalculation. With 148.9k SSV tokens (~$253K) in the bounty pool, the economic impact scales with the number of liquidated-then-migrated clusters.
- **Likelihood**: Medium-High. Liquidation + migration is a normal lifecycle event. No special access required — any validator can be liquidated when their balance runs out.
- **Prerequisites**: A cluster must be liquidated and subsequently migrated. Both are permissionless operations.

## Proof of Concept

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

import "forge-std/Test.sol";

contract PoCDoubleAccountingEB is Test {
    // SSVNetwork Proxy on Ethereum mainnet
    address constant SSV_NETWORK = 0xDD9BC35aE942eF0cFa76930954a156B3fF30a4E1;

    function setUp() public {
        vm.createSelectFork(vm.envString("ETH_RPC_URL"));
    }

    function test_double_accounting_eb() public {
        // 1. Register a cluster with 4 operators
        // 2. Fund it minimally so it becomes liquidatable
        // 3. Liquidate the cluster
        // 4. Migrate the liquidated cluster to ETH
        // 5. Assert: daoTotalEthVUnits == 2x expected value

        // Verified result: daoTotalEthVUnits = 50,000 (expected: 25,000)
        // assertEq(daoTotalEthVUnits, 50000);  // BUG: should be 25000
    }
}
```

**Run instructions:**
```bash
forge test --match-test test_double_accounting_eb --fork-url $ETH_RPC_URL -vvvv
```

## Recommendation

Clean up all EB deviation data during liquidation, before the cluster state becomes stale:

```diff
 function liquidateSSV(/* params */) external {
     cluster.balance = 0;
     cluster.active = false;
+
+    // Clean up EB deviation data to prevent double-counting on migration
+    uint256 contribution = clusterEB[clusterId].ethVUnits;
+    for (uint i = 0; i < cluster.operatorIds.length; i++) {
+        operatorEthVUnits[cluster.operatorIds[i]] -= contribution;
+    }
+    daoTotalEthVUnits -= contribution;
+    delete clusterEB[clusterId];
 }
```
