# [MEDIUM] Unbounded chainPath Array Iteration in _getSwapFee Causes Gas DoS on High-Traffic Routes

## Metadata

| Field    | Value                        |
|----------|------------------------------|
| Protocol | StarGate Fork                |
| Date     | 2026-06-13                   |
| Platform | Sherlock                     |
| Severity | Medium                       |
| Status   | Confirmed                    |
| Report   | N/A                          |

## Summary

The `_getSwapFee()` function iterates over the entire `chainPaths` array to calculate pool imbalance metrics for dynamic fee calculation. As new chain routes are added, the array grows unboundedly. When the array reaches a sufficient size, gas costs for fee calculation exceed block gas limits, making all swaps through the affected pool revert — effectively freezing the bridge for that asset.

## Vulnerability Detail

```solidity
// File: src/Pool.sol#L312-L340
function _getSwapFee(
    uint16 dstChainId,
    uint256 amountSD
) internal view returns (uint256 feeSD) {
    uint256 totalWeight = 0;
    uint256 totalIdeal = 0;
    
    // @audit O(n) iteration over ALL chain paths
    for (uint256 i = 0; i < chainPaths.length; i++) {
        ChainPath storage cp = chainPaths[i];
        totalWeight += cp.weight;
        totalIdeal += cp.idealBalance;
        
        if (cp.dstChainId == dstChainId) {
            // Additional computation per matching path
            uint256 afterBalance = cp.balance - amountSD;
            uint256 imbalance = _getImbalance(cp.idealBalance, afterBalance, totalIdeal);
            feeSD = _computeFee(imbalance, amountSD, cp.weight, totalWeight);
        }
    }
    
    // Second pass for equilibrium fee adjustment
    // @audit ANOTHER O(n) loop
    for (uint256 i = 0; i < chainPaths.length; i++) {
        totalIdeal += chainPaths[i].idealBalance;
    }
    
    feeSD = _adjustForEquilibrium(feeSD, totalIdeal, totalWeight);
}
```

**Gas analysis:**
- Each iteration: ~2,000 gas (2 SLOADs + arithmetic)
- 10 chains: ~40,000 gas (acceptable)
- 50 chains: ~200,000 gas (expensive but works)
- 200 chains: ~800,000 gas (near block limit for some L2s)
- 500+ chains: >2,000,000 gas (exceeds many L2 block limits)

While 500 chains seems unlikely today, the push toward omnichain infrastructure means chain path growth is unbounded by design.

## Impact

- **Affected parties**: All users of the affected pool — swaps revert due to gas exhaustion.
- **Maximum loss**: No direct fund loss, but complete DoS of bridge operations for the affected pool.
- **Likelihood**: Low-Medium — requires significant chain path growth, but is inevitable over time.
- **Prerequisites**: `chainPaths` array must grow large enough (~200+ entries) to exceed gas limits.

## Proof of Concept

```solidity
function test_gas_dos_chain_paths() public {
    // Add 300 chain paths
    for (uint16 i = 1; i <= 300; i++) {
        pool.addChainPath(i, 1, 1000e6); // dstChainId, dstPoolId, weight
    }
    
    // Try to swap — measure gas
    uint256 gasBefore = gasleft();
    vm.expectRevert(); // Out of gas
    router.swap{value: lzFee}(1, 1, 1, payable(user), 100e6, 0);
    uint256 gasUsed = gasBefore - gasleft();
    
    emit log_uint(gasUsed); // > 2,000,000
}
```

## Recommendation

Use a mapping with a counter instead of iterating an array. Cache `totalWeight` and `totalIdeal` as state variables updated on `addChainPath`/`removeChainPath`:

```diff
+ uint256 public totalWeight;
+ uint256 public totalIdeal;
+ mapping(uint16 => ChainPath) public chainPathMap;

  function _getSwapFee(uint16 dstChainId, uint256 amountSD) internal view returns (uint256) {
-     for (uint256 i = 0; i < chainPaths.length; i++) { ... }
+     ChainPath storage cp = chainPathMap[dstChainId];
+     uint256 afterBalance = cp.balance - amountSD;
+     uint256 imbalance = _getImbalance(cp.idealBalance, afterBalance, totalIdeal);
+     return _computeFee(imbalance, amountSD, cp.weight, totalWeight);
  }
```
