# [HIGH] `getHypotheticalAccountLiquidityCollateral` Counts Same-Chain Borrows Using `exchangeRateStored` Without Interest Accrual

## Metadata

| Field    | Value                        |
|----------|------------------------------|
| Protocol | Lend V2                      |
| Date     | 2026-05-24                   |
| Platform | Sherlock                     |
| Severity | High                  |
| Status   | Confirmed / Fixed            |


## Summary
The liquidity calculation function uses `exchangeRateStored()` instead of `exchangeRateCurrent()` for collateral valuation, and adds same-chain + cross-chain borrows together without checking for double-counting across the `borrowBalance` mapping and `crossChainCollaterals` mapping.

## Vulnerability Detail
In `LendStorage.getHypotheticalAccountLiquidityCollateral()` (L385-467):

### Issue 1: Stale Exchange Rate
```solidity
// L405: Uses stored (potentially stale) exchange rate
vars.exchangeRate = Exp({mantissa: asset.exchangeRateStored()});
```

`exchangeRateStored()` returns the last cached exchange rate. If interest hasn't been accrued recently, this rate is stale and the collateral value is UNDERESTIMATED. This affects whether a user can be liquidated — a stale rate means:
- Healthy positions might appear underwater → wrongful liquidation
- Underwater positions might appear healthy → delayed liquidation causing bad debt

### Issue 2: Same-Chain and Cross-Chain Borrow Double-Count
```solidity
// L425-428: Sums both same-chain AND cross-chain borrows
uint256 totalBorrow = borrowWithInterestSame(account, address(asset));
totalBorrow += borrowWithInterest(account, address(asset));
```

The borrow loop in the second pass adds BOTH same-chain borrows (from `borrowBalance` mapping) and cross-chain borrows (from `crossChainBorrows` / `crossChainCollaterals` mappings) for the same asset. If a user has the same asset borrowed through both channels, their borrow is correctly summed. BUT:

The `borrowWithInterest()` function (L478-504) has a `require` at L485:
```solidity
require(borrows.length == 0 || collaterals.length == 0, "Invariant violated: both mappings populated");
```

This require will REVERT if both `crossChainBorrows` AND `crossChainCollaterals` are populated for the same user+token. This means `getHypotheticalAccountLiquidityCollateral` — a VIEW function used for ALL liquidity checks — will **revert** if this invariant is violated, making the user's position completely un-manageable (can't borrow, can't redeem, can't be liquidated).

## Impact
- Stale exchange rates lead to incorrect liquidation decisions
- Invariant violation in `borrowWithInterest()` can make positions permanently frozen

**Severity: High** — frozen positions create permanent bad debt.

## Code Snippet
https://github.com/sherlock-audit/2025-05-lend-audit-contest/blob/main/Lend-V2/src/LayerZero/LendStorage.sol#L385-L467
https://github.com/sherlock-audit/2025-05-lend-audit-contest/blob/main/Lend-V2/src/LayerZero/LendStorage.sol#L485

## Tool used
Manual Review

## Recommendation
1. Call `accrueInterest()` before liquidity checks, or use `exchangeRateCurrent()` (note: this makes it non-view)
2. Handle the case where both mappings are populated gracefully instead of reverting — return the sum of both