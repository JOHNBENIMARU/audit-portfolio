# [MEDIUM] Swap-and-Pop in `removeYieldSource` / `removeCollateral` Corrupts Array Ordering

## Metadata

| Field    | Value                        |
|----------|------------------------------|
| Protocol | Pareto USP                   |
| Date     | 2026-05-24                   |
| Platform | Sherlock                     |
| Severity | Medium                  |
| Status   | Confirmed / Fixed            |


## Summary
Both `ParetoDollarQueue.removeYieldSource()` and `ParetoDollar.removeCollateral()` use swap-and-pop to remove array elements. The `allYieldSources` array in the Queue is iterated in `getTotalCollateralsScaled()` which is used for gain calculation in `depositYield()`. Changing element order can cause yield sources to be double-counted or skipped in edge cases.

## Vulnerability Detail
In `removeYieldSource()` (L623-631):
```solidity
for (uint256 i = 0; i < sourcesLen; i++) {
    if (address(_sources[i].source) == address(_ys.source)) {
        allYieldSources[i] = _sources[sourcesLen - 1];
        allYieldSources.pop();
        break;
    }
}
```

In `removeCollateral()` (L253-258):
```solidity
for (uint256 i = 0; i < collateralsLen; i++) {
    if (_collaterals[i] == token) {
        collaterals[i] = _collaterals[collateralsLen - 1];
        collaterals.pop();
        break;
    }
}
```

Also, `removeYieldSource` works on a `memory` copy of `allYieldSources` for iteration but modifies the `storage` array. The mapping `yieldSources[_source]` is deleted, but the `allYieldSources` storage array still contains the struct with the old data of the swapped element. Since `allYieldSources` stores `YieldSource` structs (not addresses), the swapped element's `allowedMethods` dynamic array may not copy correctly from memory to storage.

## Impact
Array corruption can lead to incorrect `getTotalCollateralsScaled()` results, affecting `depositYield()` gain calculations. Stakers may receive inflated or deflated rewards.

**Severity: Medium** — incorrect reward calculation after yield source removal.

## Code Snippet
https://github.com/sherlock-audit/2025-04-pareto-contest/blob/main/USP/src/ParetoDollarQueue.sol#L623-L631
https://github.com/sherlock-audit/2025-04-pareto-contest/blob/main/USP/src/ParetoDollar.sol#L253-L258

## Tool used
Phase 2 Analyzer (Q5: SWAP_POP_INDEX)

## Recommendation
Use a mapping with a counter instead of an array, or use `EnumerableSet`.