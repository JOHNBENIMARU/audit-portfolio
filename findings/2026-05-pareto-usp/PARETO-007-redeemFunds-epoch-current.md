# [LOW] `redeemFunds` Can Be Called with Current Epoch Bypassing Pending Update

## Metadata

| Field    | Value                        |
|----------|------------------------------|
| Protocol | Pareto USP                   |
| Date     | 2026-05-24                   |
| Platform | Sherlock                     |
| Severity | Low                  |
| Status   | Confirmed / Fixed            |


## Summary
`redeemFunds()` accepts `_epoch == epochNumber` (the current, still-open epoch) but skips the `epochPending` update logic for the current epoch. This allows funds to be redeemed without updating the pending state.

## Vulnerability Detail
In `ParetoDollarQueue.redeemFunds()` (L372-427):

```solidity
function redeemFunds(address[] calldata _sources, ..., uint256 _epoch) external {
    // ...
    if (vaultsLen == 0 || ... || _epoch > epochNumber) {  // L381: allows _epoch == epochNumber
        revert Invalid();
    }

    // ... redeem from yield sources ...

    // L415: Only updates epochPending for PAST epochs
    if (_epoch != epochNumber) {
        if (totRedeemedScaled >= _epochPending) {
            if (_epochPending > 0) {
                epochPending[_epoch] = 0;
            }
        } else {
            epochPending[_epoch] -= totRedeemedScaled;
        }
    }
    // When _epoch == epochNumber: NO UPDATE to epochPending
}
```

When `_epoch == epochNumber`:
1. Funds are redeemed from yield sources (tokens move to the Queue contract)
2. `epochPending[epochNumber]` is NOT decremented
3. The `depositedAmount` in `yieldSources` IS updated (L405)
4. This means the Queue contract now has extra unlent collateral, but `epochPending` still shows pending requests

This creates an accounting inconsistency: `totReservedWithdrawals` includes the current epoch's pending, but the actual collateral balance may be higher than expected.

## Impact
Accounting inconsistency between `epochPending`, `totReservedWithdrawals`, and actual collateral balance. Can lead to `depositFunds` passing its balance check when it shouldn't, or vice versa.

**Severity: Medium** — state inconsistency in epoch accounting.

## Code Snippet
https://github.com/sherlock-audit/2025-04-pareto-contest/blob/main/USP/src/ParetoDollarQueue.sol#L381
https://github.com/sherlock-audit/2025-04-pareto-contest/blob/main/USP/src/ParetoDollarQueue.sol#L415-L426

## Tool used
Manual Review

## Recommendation
Either disallow `_epoch == epochNumber` in `redeemFunds()`:
```solidity
if (vaultsLen == 0 || ... || _epoch >= epochNumber) {
    revert Invalid();
}
```
Or update `epochPending` for the current epoch as well.