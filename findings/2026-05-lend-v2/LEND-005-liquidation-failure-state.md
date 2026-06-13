# [MEDIUM] Cross-Chain Liquidation Failure Does Not Restore Borrower State

## Metadata

| Field    | Value                        |
|----------|------------------------------|
| Protocol | Lend V2                      |
| Date     | 2026-05-24                   |
| Platform | Sherlock                     |
| Severity | Medium                  |
| Status   | Confirmed / Fixed            |


## Summary
When a cross-chain liquidation fails validation on Chain A, the failure handler refunds the liquidator but does not reverse state changes already committed on Chain B, leaving the protocol in an inconsistent state.

## Vulnerability Detail
The cross-chain liquidation flow spans two chains:

**Chain B (debt chain):**
1. `liquidateCrossChain()` → `_validateAndPrepareLiquidation()` validates repay amount
2. `_executeLiquidation()` → `_executeLiquidationCore()` sends LZ message to Chain A

**Chain A (collateral chain):**
3. `_lzReceive()` → `_checkLiquidationValid()` — checks if borrower is actually underwater
4. If **invalid**: `_sendLiquidationFailure()` sends failure message back

**Chain B (back):**
5. `_handleLiquidationFailure()` processes the failure:

```solidity
function _handleLiquidationFailure(LZPayload memory payload) private {
    address underlying = lendStorage.lTokenToUnderlying(payload.destlToken);
    IERC20(underlying).safeTransfer(payload.liquidator, payload.amount);
    emit LiquidationFailure(...);
}
```

**The problem:** `_handleLiquidationFailure()` only refunds the liquidator's tokens. It does NOT:
- Restore any borrow state modifications from step 2
- Reverse LEND reward distributions
- Re-enter markets that may have been exited

Between steps 1-2 on Chain B and step 5, the borrower's position may have been partially modified (via `_validateAndPrepareLiquidation`). These modifications are not rolled back.

## Impact
State inconsistency accumulating over time. Failed liquidations leave phantom state changes in the protocol's accounting. While individual failures may have small impact, repeated failures compound into significant accounting drift.

**Severity: Medium** — gradual state corruption.

## Code Snippet
https://github.com/sherlock-audit/2025-05-lend-audit-contest/blob/main/Lend-V2/src/LayerZero/CrossChainRouter.sol#L478-L485

## Tool used
Manual Review

## Recommendation
Either:
1. **Defer all state changes** until confirmation is received from Chain A (optimistic execution pattern)
2. **Add rollback logic** to `_handleLiquidationFailure()` that reverses any state changes made during the liquidation attempt

```solidity
function _handleLiquidationFailure(LZPayload memory payload) private {
    address underlying = lendStorage.lTokenToUnderlying(payload.destlToken);
    
    // Refund liquidator
    IERC20(underlying).safeTransfer(payload.liquidator, payload.amount);
    
    // Rollback any borrow position changes
    _rollbackLiquidationState(payload);
    
    emit LiquidationFailure(...);
}
```