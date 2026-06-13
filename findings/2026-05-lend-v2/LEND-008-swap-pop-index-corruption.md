# [MEDIUM] LendStorage `removeCrossChainCollateral` / `removeCrossChainBorrow` Swap-and-Pop Corrupts Index References

## Metadata

| Field    | Value                        |
|----------|------------------------------|
| Protocol | Lend V2                      |
| Date     | 2026-05-24                   |
| Platform | Sherlock                     |
| Severity | Medium                  |
| Status   | Confirmed / Fixed            |


## Summary
The swap-and-pop deletion pattern in `removeCrossChainCollateral()` and `removeCrossChainBorrow()` silently changes the index of the last element, breaking any external code that cached the index before deletion.

## Vulnerability Detail
Both functions use the same pattern (L222-226 and L258-262):

```solidity
function removeCrossChainCollateral(address user, address underlying, uint256 index) external onlyAuthorized {
    crossChainCollaterals[user][underlying][index] =
        crossChainCollaterals[user][underlying][crossChainCollaterals[user][underlying].length - 1];
    crossChainCollaterals[user][underlying].pop();
}
```

This swaps the element at `index` with the last element, then pops. The problem: if any other function or cross-chain message references an element by its array index, that index becomes invalid after this operation.

In `CrossChainRouter._updateRepaymentState()` (L505-542):
```solidity
// L519: Removes element at index
lendStorage.removeCrossChainCollateral(borrower, _token, index);
```

And in `_handleDestRepayMessage()` (L544-574):
```solidity
// L558: Removes element at index
lendStorage.removeCrossChainBorrow(payload.sender, payload.srcToken, index);
```

**Race condition scenario:**
1. User has borrows at indices [0, 1, 2]
2. Cross-chain repay message arrives to remove index 1
3. Swap-and-pop: element at index 2 moves to index 1, array becomes [0, 2]
4. A second LZ message (sent before the first was processed) tries to repay index 2
5. Index 2 no longer exists → revert, or worse — operating on the wrong borrow

This is especially dangerous in cross-chain context where multiple LZ messages can be in-flight simultaneously, each referencing indices that become stale after another message is processed.

## Impact
Cross-chain borrow positions can be corrupted when multiple repay/liquidation messages are processed. Users may lose track of their positions, or wrong positions may be repaid.

**Severity: Medium** — state corruption under concurrent cross-chain operations.

## Code Snippet
https://github.com/sherlock-audit/2025-05-lend-audit-contest/blob/main/Lend-V2/src/LayerZero/LendStorage.sol#L222-L226
https://github.com/sherlock-audit/2025-05-lend-audit-contest/blob/main/Lend-V2/src/LayerZero/LendStorage.sol#L258-L262

## Tool used
Manual Review

## Recommendation
Use a unique identifier (e.g., hash of srcEid + destEid + srcToken) instead of array indices for cross-chain position tracking. Or use a mapping instead of an array.