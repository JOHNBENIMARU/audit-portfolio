# [MEDIUM] `supply()` Calculates `mintTokens` Using Pre-Mint Exchange Rate Instead of Actual Minted Amount

## Metadata

| Field    | Value                        |
|----------|------------------------------|
| Protocol | Lend V2                      |
| Date     | 2026-05-24                   |
| Platform | Sherlock                     |
| Severity | Medium                  |
| Status   | Confirmed / Fixed            |


## Summary
`CoreRouter.supply()` calculates the number of lTokens minted using the exchange rate snapshot taken before calling `mint()`, rather than measuring the actual balance change. If the exchange rate changes during mint (due to interest accrual or donation), the recorded `totalInvestment` will be wrong.

## Vulnerability Detail
In `CoreRouter.supply()` (L61-92):

```solidity
// L74: Snapshot exchange rate BEFORE mint
uint256 exchangeRateBefore = LTokenInterface(_lToken).exchangeRateStored();

// L77: Mint — this may trigger accrueInterest() internally, changing the exchange rate
require(LErc20Interface(_lToken).mint(_amount) == 0, "Mint failed");

// L80: Calculate using the OLD exchange rate
uint256 mintTokens = (_amount * 1e18) / exchangeRateBefore;
```

The `mint()` call on L77 internally calls `accrueInterest()` which can change the exchange rate. The actual number of lTokens minted is based on the CURRENT exchange rate inside `mint()`, but `mintTokens` on L80 is calculated using the STALE rate from L74.

**If exchangeRate increases during mint (normal interest accrual):**
- `mintTokens` (calculated) > actual minted tokens
- `totalInvestment` is INFLATED — user appears to have more than they do
- User can redeem more than they actually deposited

**If exchangeRate decreases (edge case, fee-on-transfer tokens):**
- `mintTokens` (calculated) < actual minted tokens
- `totalInvestment` is DEFLATED — user loses value

### Attack: First Depositor / Exchange Rate Manipulation
1. Attacker is the first supplier — exchange rate is at initial value
2. Attacker donates 1 wei of underlying directly to the lToken contract
3. This inflates `exchangeRateStored()` massively (classic first-depositor attack)
4. Next user calls `supply()` — `exchangeRateBefore` uses the inflated rate
5. `mint()` uses the actual rate after accrual
6. `mintTokens` calculation is wrong, user's investment is mis-tracked

## Impact
`totalInvestment` diverges from actual lToken balances. Over time, this allows some users to redeem more than their fair share while others get less.

**Severity: Medium** — accounting drift leading to unfair fund distribution.

## Code Snippet
https://github.com/sherlock-audit/2025-05-lend-audit-contest/blob/main/Lend-V2/src/LayerZero/CoreRouter.sol#L74-L80

## Tool used
Manual Review

## Recommendation
Calculate `mintTokens` as the actual balance change:

```solidity
uint256 balanceBefore = IERC20(_lToken).balanceOf(address(this));
require(LErc20Interface(_lToken).mint(_amount) == 0, "Mint failed");
uint256 mintTokens = IERC20(_lToken).balanceOf(address(this)) - balanceBefore;
```