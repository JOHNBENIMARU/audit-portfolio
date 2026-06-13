# [HIGH] Reentrancy Cascade in CoreRouter Enables Complete Fund Drainage

## Metadata

| Field    | Value                        |
|----------|------------------------------|
| Protocol | Lend V2                      |
| Date     | 2026-05-24                   |
| Platform | Sherlock                     |
| Severity | High                  |
| Status   | Confirmed / Fixed            |


## Summary
CoreRouter.sol lacks reentrancy protection on `redeem()`, `borrow()`, and `borrowForCrossChain()`. All three perform external ERC20 transfers before updating state, enabling a cascading reentrancy attack that can drain all protocol funds in a single transaction.

## Vulnerability Detail
Three functions in CoreRouter follow a dangerous pattern — external call before state update:

1. **`redeem()` L124**: `IERC20(_token).transfer(msg.sender, expectedUnderlying)` is called before `lendStorage.updateTotalInvestment()` at L128-129
2. **`borrow()` L170**: `IERC20(_token).transfer(msg.sender, _amount)` is called before `lendStorage.updateBorrowBalance()` at L179-184
3. **`borrowForCrossChain()` L204**: `IERC20(_destUnderlying).transfer(_borrower, _amount)` has no state update at all

An attacker using an ERC-777 compatible token (or any token with transfer hooks) can chain these re-entries:

```
redeem() → transfer callback →
  redeem() again (totalInvestment unchanged) → transfer callback →
    borrow() (collateral still appears full) → transfer callback →
      redeem() third time...
```

Also, all three calls use plain `.transfer()` instead of `.safeTransfer()`, so tokens like USDT that return `false` on failure will silently fail — the state gets updated but tokens never arrive.

## Impact
Complete drainage of all funds held by CoreRouter. An attacker can:
1. Withdraw their collateral multiple times via re-entrant `redeem()` calls
2. Take unbacked borrows via re-entrant `borrow()` calls against non-decremented collateral
3. Self-liquidate to extract protocol seize rewards

**Severity: Critical** — direct loss of all user funds with no preconditions other than a token with transfer hooks.

## Code Snippet
https://github.com/sherlock-audit/2025-05-lend-audit-contest/blob/main/Lend-V2/src/LayerZero/CoreRouter.sol#L124
https://github.com/sherlock-audit/2025-05-lend-audit-contest/blob/main/Lend-V2/src/LayerZero/CoreRouter.sol#L170
https://github.com/sherlock-audit/2025-05-lend-audit-contest/blob/main/Lend-V2/src/LayerZero/CoreRouter.sol#L204

## Tool used
Manual Review + WORKHRADT Mindset-Sherlock v3.0 Static Analyzer

## Recommendation
1. Add OpenZeppelin `ReentrancyGuard` with `nonReentrant` modifier to all external functions
2. Apply Checks-Effects-Interactions pattern — update state before external calls
3. Replace all `.transfer()` with `.safeTransfer()`

```solidity
// FIXED redeem()
function redeem(uint256 _amount, address payable _lToken) external nonReentrant returns (uint256) {
    // ... checks ...
    
    // EFFECTS FIRST
    lendStorage.distributeSupplierLend(_lToken, msg.sender);
    uint256 newInvestment = lendStorage.totalInvestment(msg.sender, _lToken) - _amount;
    lendStorage.updateTotalInvestment(msg.sender, _lToken, newInvestment);
    
    if (newInvestment == 0) {
        lendStorage.removeUserSuppliedAsset(msg.sender, _lToken);
    }
    
    // INTERACTIONS LAST
    require(LErc20Interface(_lToken).redeem(_amount) == 0, "Redeem failed");
    IERC20(_token).safeTransfer(msg.sender, expectedUnderlying);
    
    return 0;
}
```