# [HIGH] `depositFunds` Unconditionally Clears Previous Epoch Pending Without Full Fulfillment

## Metadata

| Field    | Value                        |
|----------|------------------------------|
| Protocol | Pareto USP                   |
| Date     | 2026-05-24                   |
| Platform | Sherlock                     |
| Severity | High                  |
| Status   | Confirmed / Fixed            |


## Summary
`depositFunds()` sets `epochPending[_currEpoch - 1] = 0` at L531 without verifying that the previous epoch's withdrawal requests were actually fully funded. This allows the manager to clear pending requests by depositing into any yield source.

## Vulnerability Detail
In `ParetoDollarQueue.depositFunds()` (L478-532):

```solidity
function depositFunds(...) external {
    // ... deposit into yield sources ...

    uint256 _currEpoch = epochNumber;
    // Check if unlent balance covers reserved withdrawals minus current epoch pending
    if (getUnlentBalanceScaled() < totReservedWithdrawals - epochPending[_currEpoch]) {
        revert InsufficientBalance();
    }

    // BUG: Unconditionally clears previous epoch
    epochPending[_currEpoch - 1] = 0;  // <-- L531
}
```

The check at L524 only verifies that `getUnlentBalanceScaled() >= totReservedWithdrawals - epochPending[_currEpoch]`. This check passes as long as there are enough UNLENT collaterals to cover PAST epoch requests. But the `getUnlentBalanceScaled()` function only counts tokens sitting in this contract — NOT tokens locked in yield sources.

When the manager calls `depositFunds` to MOVE tokens INTO yield sources, `getUnlentBalanceScaled()` DECREASES (tokens leave the contract). But the check happens AFTER the deposits. If the remaining unlent balance happens to be >= `totReservedWithdrawals - epochPending[_currEpoch]`, then `epochPending[_currEpoch - 1]` is zeroed out even if those funds are now locked in a credit vault with a lock-up period.

Users who have pending withdrawals for the previous epoch can then call `claimRedeemRequest()` which checks `epochPending[_epoch] == 0` as a success condition, but the actual collateral tokens may not be available.

## Impact
Users' withdrawal requests are marked as fulfilled when collateral is locked in yield sources. `claimRedeemRequest()` will revert with `InsufficientBalance` when trying to transfer collateral that isn't there.

**Severity: High** — user funds locked, withdrawal requests marked complete but not claimable.

## Code Snippet
https://github.com/sherlock-audit/2025-04-pareto-contest/blob/main/USP/src/ParetoDollarQueue.sol#L531

## Tool used
Manual Review

## Recommendation
Only clear `epochPending[_currEpoch - 1]` if the unlent balance is actually sufficient to cover that specific epoch's pending amount:

```solidity
if (getUnlentBalanceScaled() >= totReservedWithdrawals - epochPending[_currEpoch]) {
    epochPending[_currEpoch - 1] = 0;
}
// Remove the revert — handle insufficient balance gracefully
```