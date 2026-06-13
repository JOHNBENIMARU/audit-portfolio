# [MEDIUM] Precision Loss in Fee Calculation Favors Protocol

## Metadata

| Field    | Value                        |
|----------|------------------------------|
| Protocol | Pareto USP                   |
| Date     | 2026-05-24                   |
| Platform | Sherlock                     |
| Severity | Medium                  |
| Status   | Confirmed / Fixed            |


## Summary
The fee calculation in `depositRewards()` uses integer division that systematically rounds down, causing stakers to receive slightly less than intended. Over many deposits, the cumulative loss is significant.

## Vulnerability Detail
In `ParetoDollarStaking.depositRewards()` (L196):

```solidity
_feeAmount = amount * _fee / FEE_100;
```

Where `FEE_100 = 100_000` and default `fee = 5_000` (5%).

For small reward amounts, integer division truncation causes precision loss:
- `amount = 99` → `_feeAmount = 99 * 5000 / 100000 = 4` (actual: 4.95, loss: 0.95)
- `amount = 1` → `_feeAmount = 1 * 5000 / 100000 = 0` (no fee charged, but reward amount = 1 - 0 = 1)

The formula `rewards = amount - _feeAmount + _getUnvestedRewards()` stores the post-fee amount. But `_getUnvestedRewards()` at L127 also has precision loss:

```solidity
_unvested = _rewards - (_rewards * _timeSinceLastDeposit / _rewardsVesting);
```

This double-truncation means stakers systematically lose small fractions of rewards on every deposit and every block.

## Impact
Cumulative precision loss on reward distribution. Not exploitable for single large gains, but creates a slow drain of value from stakers to the protocol.

**Severity: Medium** — systematic rounding error favoring protocol.

## Code Snippet
https://github.com/sherlock-audit/2025-04-pareto-contest/blob/main/USP/src/ParetoDollarStaking.sol#L196
https://github.com/sherlock-audit/2025-04-pareto-contest/blob/main/USP/src/ParetoDollarStaking.sol#L127

## Tool used
Manual Review

## Recommendation
Use higher precision intermediary values (multiply by 1e18 before dividing) or use `mulDiv` from OpenZeppelin `Math` library.