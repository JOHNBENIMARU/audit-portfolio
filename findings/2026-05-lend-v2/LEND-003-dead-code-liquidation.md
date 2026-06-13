# [HIGH] Dead Code `_updateBorrowPositionForLiquidation` Causes Double Liquidation

## Metadata

| Field    | Value                        |
|----------|------------------------------|
| Protocol | Lend V2                      |
| Date     | 2026-05-24                   |
| Platform | Sherlock                     |
| Severity | High                  |
| Status   | Confirmed / Fixed            |


## Summary
The `_updateBorrowPositionForLiquidation()` function in CrossChainRouter is implemented but never called, meaning cross-chain liquidations do not update the borrower's debt position. This allows the same debt to be liquidated multiple times.

## Vulnerability Detail
`CrossChainRouter._updateBorrowPositionForLiquidation()` (L287-306) is a `private` function designed to reduce a borrower's borrow amount after liquidation:

```solidity
function _updateBorrowPositionForLiquidation(
    LendStorage.LiquidationParams memory params,
    uint256 currentBorrowIndex
) private {
    LendStorage.Borrow[] memory userBorrows = lendStorage.getCrossChainCollaterals(msg.sender, params.borrowedAsset);
    for (uint256 i = 0; i < userBorrows.length;) {
        if (userBorrows[i].srcEid == params.srcEid) {
            uint256 borrowAmount = (userBorrows[i].principle * currentBorrowIndex) / userBorrows[i].borrowIndex;
            userBorrows[i].principle = borrowAmount - params.repayAmount;
            userBorrows[i].borrowIndex = currentBorrowIndex;
            lendStorage.updateCrossChainCollateral(msg.sender, params.borrowedAsset, i, userBorrows[i]);
            break;
        }
        unchecked { ++i; }
    }
}
```

However, a search of the entire contract reveals **zero call sites**. The function exists but is never invoked.

The liquidation flow is:
1. `liquidateCrossChain()` → `_validateAndPrepareLiquidation()` → `_executeLiquidation()`
2. `_executeLiquidation()` → `_prepareLiquidationValues()` → `_executeLiquidationCore()`
3. `_executeLiquidationCore()` sends LZ message with `CrossChainLiquidationExecute`
4. On Chain A: `_handleLiquidationExecute()` seizes collateral and sends `LiquidationSuccess`
5. On Chain B: `_handleLiquidationSuccess()` calls `repayCrossChainBorrowInternal()`

At **no point** is `_updateBorrowPositionForLiquidation()` called. The debt on Chain B is only handled through the `LiquidationSuccess` callback path, but the dedicated update function is orphaned.

## Impact
After a cross-chain liquidation, the borrower's debt position on Chain B may not be properly decremented. A liquidator (or multiple liquidators) can liquidate the same position repeatedly, extracting collateral each time while the debt never decreases.

**Severity: High** — protocol fund loss through repeated liquidations of the same position.

## Code Snippet
https://github.com/sherlock-audit/2025-05-lend-audit-contest/blob/main/Lend-V2/src/LayerZero/CrossChainRouter.sol#L287-L306

## Tool used
Manual Review + grep analysis (zero references found)

## Recommendation
Integrate `_updateBorrowPositionForLiquidation()` into the liquidation flow. Call it in `_executeLiquidation()` after sending the LZ message, or integrate its logic into `_handleLiquidationSuccess()`:

```solidity
function _executeLiquidation(LendStorage.LiquidationParams memory params) private {
    uint256 maxLiquidation = _prepareLiquidationValues(params);
    require(params.repayAmount <= maxLiquidation, "Exceeds max liquidation");
    
    // Update borrow position BEFORE sending cross-chain message
    uint256 currentBorrowIndex = LTokenInterface(params.borrowedlToken).borrowIndex();
    _updateBorrowPositionForLiquidation(params, currentBorrowIndex);
    
    _executeLiquidationCore(params);
}
```