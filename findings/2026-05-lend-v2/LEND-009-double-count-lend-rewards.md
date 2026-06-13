# [HIGH] `distributeBorrowerLend()` Double-Counts Same-Chain and Cross-Chain Borrows for LEND Rewards

## Metadata

| Field    | Value                        |
|----------|------------------------------|
| Protocol | Lend V2                      |
| Date     | 2026-05-24                   |
| Platform | Sherlock                     |
| Severity | High                  |
| Status   | Confirmed / Fixed            |


## Summary
`LendStorage.distributeBorrowerLend()` sums both `borrowWithInterest()` (cross-chain) and `borrowWithInterestSame()` (same-chain) when calculating the borrower's token amount for LEND reward distribution. A user with both same-chain and cross-chain borrows receives inflated LEND rewards.

## Vulnerability Detail
In `LendStorage.distributeBorrowerLend()` (L342-375):

```solidity
uint256 borrowerAmount = div_(
    add_(borrowWithInterest(borrower, lToken), borrowWithInterestSame(borrower, lToken)),
    Exp({mantissa: LTokenInterface(lToken).borrowIndex()})
);
```

This calculates `borrowerAmount` as the sum of cross-chain borrows AND same-chain borrows, then divides by the borrow index to get the "borrower principal" used for LEND reward calculation.

**The problem:** `borrowWithInterest()` already calculates interest-accrued borrows. Adding `borrowWithInterestSame()` means the user's LEND reward is proportional to their TOTAL borrows across all chains. But `distributeBorrowerLend()` is called from BOTH `CoreRouter` (for same-chain operations) AND `CrossChainRouter` (for cross-chain operations).

A user who borrows 100 USDC same-chain and 100 USDC cross-chain will receive LEND rewards as if they borrowed 200 USDC on EVERY distribution call — even when the call is only for one of the two borrows. This double-counts the non-relevant borrow each time.

## Impact
Inflated LEND token distribution. Borrowers with positions on multiple chains drain the LEND reward pool faster than intended, stealing rewards from single-chain borrowers.

**Severity: High** — direct theft of LEND reward tokens.

## Code Snippet
https://github.com/sherlock-audit/2025-05-lend-audit-contest/blob/main/Lend-V2/src/LayerZero/LendStorage.sol#L365-L368

## Tool used
Manual Review

## Recommendation
Separate the reward distribution for same-chain and cross-chain borrows, or pass a flag indicating which type of borrow is being distributed:

```solidity
function distributeBorrowerLend(address lToken, address borrower, bool isSameChain) external onlyAuthorized {
    uint256 borrowerAmount;
    if (isSameChain) {
        borrowerAmount = div_(borrowWithInterestSame(borrower, lToken), Exp({mantissa: LTokenInterface(lToken).borrowIndex()}));
    } else {
        borrowerAmount = div_(borrowWithInterest(borrower, lToken), Exp({mantissa: LTokenInterface(lToken).borrowIndex()}));
    }
    // ... rest of distribution
}
```