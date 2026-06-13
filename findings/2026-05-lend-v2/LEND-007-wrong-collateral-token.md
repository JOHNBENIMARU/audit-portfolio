# [HIGH] Liquidity Calculation Uses Wrong Token for Collateral in `borrowCrossChain()`

## Metadata

| Field    | Value                        |
|----------|------------------------------|
| Protocol | Lend V2                      |
| Date     | 2026-05-24                   |
| Platform | Sherlock                     |
| Severity | High                  |
| Status   | Confirmed / Fixed            |


## Summary
`borrowCrossChain()` passes `_borrowToken`'s lToken as the collateral token to the liquidity check, rather than the user's actual collateral token. This means the collateral check is performed against the wrong asset.

## Vulnerability Detail
In `CrossChainRouter.borrowCrossChain()` (L113-154):

```solidity
// L119: Gets lToken for the BORROW token, not the collateral token
address _lToken = lendStorage.underlyingTolToken(_borrowToken);

// L130: Adds this borrow token as a "supplied asset" (collateral tracking)
lendStorage.addUserSuppliedAsset(msg.sender, _lToken);

// L138-139: Checks liquidity using the borrow token's lToken as modifier
(, uint256 collateral) =
    lendStorage.getHypotheticalAccountLiquidityCollateral(msg.sender, LToken(_lToken), 0, 0);
```

The function uses `underlyingTolToken(_borrowToken)` — the token being **borrowed** — and treats it as the collateral asset. It adds this borrow token to the user's `suppliedAssets` and enters that market.

The user's **actual** collateral (e.g., they supplied ETH and want to borrow USDC cross-chain) is never validated here. The function doesn't check what the user actually deposited — it just takes the borrow token's lToken as if it were collateral.

This leads to:
1. The user's actual collateral value may not be checked
2. A borrow token is wrongly added to the user's `suppliedAssets`, inflating their apparent collateral on future checks

## Impact
Users can borrow cross-chain without proper collateral validation on the source chain. The liquidity check passes trivially because it's checking the wrong token.

**Severity: High** — bypasses collateral requirements for cross-chain borrows.

## Code Snippet
https://github.com/sherlock-audit/2025-05-lend-audit-contest/blob/main/Lend-V2/src/LayerZero/CrossChainRouter.sol#L119-L139

## Tool used
Manual Review

## Recommendation
The function should validate collateral against the user's actual supplied assets, not against the token being borrowed. Remove the `addUserSuppliedAsset` call for the borrow token and use `address(0)` or the actual collateral lToken as the modifier in the liquidity check.