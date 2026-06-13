# [MEDIUM] `depositYield` Has No Slippage or Staleness Protection on Gain Calculation

## Metadata

| Field    | Value                        |
|----------|------------------------------|
| Protocol | Pareto USP                   |
| Date     | 2026-05-24                   |
| Platform | Sherlock                     |
| Severity | Medium                  |
| Status   | Confirmed / Fixed            |


## Summary
`depositYield()` calculates `gain` as the difference between `getTotalCollateralsScaled()` and USP supply. Both values can be manipulated or stale — the collateral value depends on external `virtualPrice()` calls that may be outdated, and the USP supply can change in the same block.

## Vulnerability Detail
In `ParetoDollarQueue.depositYield()` (L449-467):

```solidity
function depositYield() external {
    _checkRole(MANAGER_ROLE);

    uint256 parSupply = IERC20Metadata(address(par)).totalSupply() + totReservedWithdrawals;
    uint256 totCollaterals = getTotalCollateralsScaled();
    uint256 gain = totCollaterals > parSupply ? totCollaterals - parSupply : 0;
    if (gain > 0) {
        par.mintForQueue(gain);
        sPar.depositRewards(gain);
    }
}
```

**Issue 1: No staleness check.** `getTotalCollateralsScaled()` calls `scaledNAVCreditVault()` which reads `cv.virtualPrice()` from external contracts. If the Credit Vault's price oracle is stale or delayed, `gain` may be inflated or deflated.

**Issue 2: Front-running.** A malicious manager (or front-runner of the manager tx) can:
1. Observe `depositYield()` in mempool
2. Mint USP via `ParetoDollar.mint()` → increases `parSupply`
3. `gain` decreases → less rewards deposited
4. Or: Redeem USP → decreases `parSupply` → `gain` increases → more rewards minted

**Issue 3: No minimum gain.** Even if `gain = 1 wei`, the function calls `par.mintForQueue(1)` and `sPar.depositRewards(1)`, which charges a fee on 1 wei and resets the vesting clock (see finding 002).

## Impact
Gain calculation can be manipulated or based on stale data, leading to incorrect reward distribution.

**Severity: Medium** — reward manipulation through gain calculation.

## Code Snippet
https://github.com/sherlock-audit/2025-04-pareto-contest/blob/main/USP/src/ParetoDollarQueue.sol#L449-L467

## Tool used
Manual Review

## Recommendation
1. Add a minimum gain threshold
2. Add oracle staleness checks in `scaledNAVCreditVault`
3. Consider a TWAP or time-weighted gain calculation