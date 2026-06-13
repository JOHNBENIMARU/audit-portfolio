# [MEDIUM] Permissionless claimLend() and Division by Zero in Liquidation Check

## Metadata

| Field    | Value                        |
|----------|------------------------------|
| Protocol | Lend V2                      |
| Date     | 2026-05-24                   |
| Platform | Sherlock                     |
| Severity | Medium                  |
| Status   | Confirmed / Fixed            |


## Summary
Two medium-severity issues: (1) `claimLend()` has no access control, allowing anyone to force LEND token claims for any user, and (2) `liquidateBorrowAllowedInternal()` performs division by `borrowBalance.borrowIndex` which can be zero, making positions un-liquidatable.

## Vulnerability Detail

### Issue 1: Permissionless `claimLend()`
`CoreRouter.claimLend()` (L370) is `external` with no access control:
```solidity
function claimLend(address[] memory holders, LToken[] memory lTokens, bool borrowers, bool suppliers) external {
    LendtrollerInterfaceV2(lendtroller).claimLend(address(this));
    // ... distributes to all holders
}
```

Anyone can call this for any set of holders. Implications:
- **MEV extraction:** Bots can front-run legitimate claim transactions
- **Tax implications:** In many jurisdictions, the moment of claim triggers a taxable event. A third party can force claims, creating unintended tax liabilities
- **Griefing:** Repeatedly claiming tiny amounts wastes gas for the actual recipients when they try to claim

### Issue 2: Division by Zero in `liquidateBorrowAllowedInternal()`
At `CoreRouter.sol` L348:
```solidity
borrowedAmount = (borrowed * uint256(LTokenInterface(lTokenBorrowed).borrowIndex())) / borrowBalance.borrowIndex;
```

If `borrowBalance.borrowIndex == 0`, this causes a division by zero revert. This can happen if:
- A storage corruption occurs in LendStorage
- The borrow position is initialized with a zero index (edge case in cross-chain state sync)
- A new market is added with borrowIndex not yet set

**Consequence:** The position becomes un-liquidatable. Since the division by zero always reverts, no one can liquidate this borrower, creating permanent bad debt for the protocol.

## Impact
- Issue 1: MEV extraction, forced taxable events, griefing
- Issue 2: Permanent bad debt from un-liquidatable positions

**Severity: Medium**

## Code Snippet
https://github.com/sherlock-audit/2025-05-lend-audit-contest/blob/main/Lend-V2/src/LayerZero/CoreRouter.sol#L370
https://github.com/sherlock-audit/2025-05-lend-audit-contest/blob/main/Lend-V2/src/LayerZero/CoreRouter.sol#L348

## Tool used
Manual Review + WORKHRADT Mindset-Sherlock v3.0

## Recommendation

### Fix 1: Add access control to `claimLend()`
```solidity
function claimLend(address[] memory holders, ...) external {
    // Only allow holders to claim for themselves, or use a whitelist
    for (uint256 j = 0; j < holders.length;) {
        require(holders[j] == msg.sender, "Can only claim for self");
        unchecked { ++j; }
    }
    // ... rest of function
}
```

### Fix 2: Add zero-check for borrowIndex
```solidity
require(borrowBalance.borrowIndex > 0, "Invalid borrow index");
borrowedAmount = (borrowed * uint256(LTokenInterface(lTokenBorrowed).borrowIndex())) / borrowBalance.borrowIndex;
```