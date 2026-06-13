# [HIGH] `claimLend()` Does Not Reset `lendAccrued` After Failed Grant

## Metadata

| Field    | Value                        |
|----------|------------------------------|
| Protocol | Lend V2                      |
| Date     | 2026-05-24                   |
| Platform | Sherlock                     |
| Severity | High                  |
| Status   | Confirmed / Fixed            |


## Summary
When `grantLendInternal()` fails due to insufficient LEND balance, `claimLend()` does not reset the user's `lendAccrued` counter. On the next successful claim, the user receives double rewards because `distributeSupplierLend`/`distributeBorrowerLend` ADD to the existing accrued amount.

## Vulnerability Detail
In `CoreRouter.claimLend()` (L370-408), the flow is:
1. Call `distributeSupplierLend`/`distributeBorrowerLend` for each holder — this ADDS to `lendAccrued[holder]`
2. Call `grantLendInternal(holder, accrued)` — this transfers LEND if balance is sufficient

In `grantLendInternal()` (L416-425):
```solidity
function grantLendInternal(address user, uint256 amount) internal returns (uint256) {
    address lendAddress = LendtrollerInterfaceV2(lendtroller).getLendAddress();
    uint256 lendBalance = IERC20(lendAddress).balanceOf(address(this));
    if (amount > 0 && amount <= lendBalance) {
        IERC20(lendAddress).safeTransfer(user, amount);
        return 0;
    }
    return amount;  // Returns ungrantable amount but NEVER resets lendAccrued
}
```

**Critical flaw:** When `amount > lendBalance` (insufficient LEND tokens), the function returns `amount` but:
- `lendAccrued[user]` is **never reset to 0**
- The return value is **never checked** by `claimLend()`

Next time `claimLend()` is called:
1. `distributeSupplierLend` adds MORE rewards to `lendAccrued[holder]` (which still has the old value)
2. `accrued = lendAccrued[holder]` now contains OLD_AMOUNT + NEW_AMOUNT
3. If LEND balance is now sufficient, user receives the inflated total

This means every failed claim permanently inflates the user's future reward.

## Impact
LEND reward inflation. Users who attempt to claim when the contract is underfunded accumulate a larger reward over time, draining the LEND pool at the expense of other users.

**Severity: High** — direct theft of LEND reward tokens through repeated failed claims.

## Code Snippet
https://github.com/sherlock-audit/2025-05-lend-audit-contest/blob/main/Lend-V2/src/LayerZero/CoreRouter.sol#L400-L407
https://github.com/sherlock-audit/2025-05-lend-audit-contest/blob/main/Lend-V2/src/LayerZero/CoreRouter.sol#L416-L425

## Tool used
Manual Review

## Recommendation
Reset `lendAccrued` regardless of whether the grant succeeds:

```solidity
for (uint256 j = 0; j < holders.length;) {
    uint256 accrued = lendStorage.lendAccrued(holders[j]);
    if (accrued > 0) {
        lendStorage.setLendAccrued(holders[j], 0);  // Reset FIRST
        uint256 remaining = grantLendInternal(holders[j], accrued);
        if (remaining > 0) {
            lendStorage.setLendAccrued(holders[j], remaining);  // Only store ungrantable portion
        }
    }
    unchecked { ++j; }
}
```