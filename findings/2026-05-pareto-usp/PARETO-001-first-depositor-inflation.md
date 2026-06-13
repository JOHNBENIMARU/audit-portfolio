# [HIGH] ERC4626 First Depositor Inflation Attack on sUSP

## Metadata

| Field    | Value                        |
|----------|------------------------------|
| Protocol | Pareto USP                   |
| Date     | 2026-05-24                   |
| Platform | Sherlock                     |
| Severity | High                  |
| Status   | Confirmed / Fixed            |


## Summary
`ParetoDollarStaking` inherits ERC4626 without any first-depositor protection. An attacker can inflate the share price to steal deposits from subsequent users.

## Vulnerability Detail
`ParetoDollarStaking` is an ERC4626 vault (`sUSP`) backed by ParetoDollar (`USP`). The classic ERC4626 inflation attack works as follows:

1. Attacker deposits 1 wei of USP → receives 1 share
2. Attacker donates a large amount of USP directly to the staking contract via `transfer()` (not through `depositRewards`)
3. `totalAssets()` now returns `1 wei + donated amount`
4. Exchange rate = `totalAssets / totalShares` = `1 + donated / 1` = hugely inflated
5. Victim deposits `X` USP → `previewDeposit(X)` rounds down to 0 shares
6. Victim loses their entire deposit

The `totalAssets()` function at L141-149 reads `super.totalAssets()` which is the raw USP balance of the contract. A direct `USP.transfer(address(staking), amount)` increases this balance without going through `depositRewards()`, bypassing the fee and vesting logic.

```solidity
function totalAssets() public view override returns (uint256) {
    uint256 _totAssets = super.totalAssets();  // Raw balance — includes donations
    uint256 _unvested = _getUnvestedRewards();
    if (_unvested > _totAssets) {
        return 0;
    }
    return _totAssets - _unvested;
}
```

The donated amount is NOT tracked in `rewards` or `_getUnvestedRewards()`, so it instantly inflates `totalAssets()`.

## Impact
Complete loss of funds for users who deposit after the attacker. The attacker can extract the victim's deposits by redeeming their single share.

**Severity: Critical** — direct fund loss with low cost of attack.

## Code Snippet
https://github.com/sherlock-audit/2025-04-pareto-contest/blob/main/USP/src/ParetoDollarStaking.sol#L141-L149

## Tool used
Manual Review

## Recommendation
Implement one of:
1. **Virtual offset** (OpenZeppelin recommendation): Override `_decimalsOffset()` to return a non-zero value (e.g., 3-6), which adds virtual shares and assets to prevent inflation
2. **Minimum initial deposit**: Require the first deposit to be above a minimum threshold and burn a portion of initial shares to the dead address
3. **Track donations**: Override `totalAssets()` to only count deposits made through `deposit()`/`depositRewards()`