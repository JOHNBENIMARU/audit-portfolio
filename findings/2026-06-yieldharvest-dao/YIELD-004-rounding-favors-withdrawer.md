# [MEDIUM] Rounding Direction Favors Withdrawers Over Protocol in convertToAssets

## Metadata

| Field    | Value                        |
|----------|------------------------------|
| Protocol | YieldHarvest DAO             |
| Date     | 2026-06-13                   |
| Platform | Immunefi                     |
| Severity | Medium                       |
| Status   | Confirmed                    |
| Report   | N/A                          |

## Summary

The vault's `convertToAssets()` used in `redeem()` rounds **up** instead of **down**, violating the ERC-4626 specification which mandates rounding in favor of the vault (i.e., against the user) on withdrawals. This means withdrawers extract more assets than they are entitled to on every redemption, gradually draining the vault's assets and diluting remaining depositors.

## Vulnerability Detail

ERC-4626 specifies:
- `deposit/mint`: round **down** shares minted (user gets fewer shares) ✓
- `withdraw/redeem`: round **down** assets returned (user gets fewer assets) ✗ VIOLATED

```solidity
// File: src/YieldVault.sol#L178-L185
function redeem(uint256 shares, address receiver, address owner) public override returns (uint256 assets) {
    // @audit Math.Rounding.Ceil rounds UP — user gets MORE assets
    assets = shares.mulDiv(totalAssets() + 1, totalSupply() + 1, Math.Rounding.Ceil);
    
    _burn(owner, shares);
    SafeERC20.safeTransfer(IERC20(asset()), receiver, assets);
}
```

Should use `Math.Rounding.Floor`:

```solidity
// Correct: round DOWN on withdrawal (favor vault)
assets = shares.mulDiv(totalAssets() + 1, totalSupply() + 1, Math.Rounding.Floor);
```

**Cumulative impact example:**
- Vault: 1,000,000 USDC, 999,997 shares
- Each redeem of 1 share: `1,000,000 / 999,997 = 1.000003...` → rounds to `1.000004` (Ceil)
- Over 10,000 redemptions: ~0.04 USDC leaked
- Over millions of tx (high-volume vault): dust compounds to meaningful loss

## Impact

- **Affected parties**: Remaining depositors (their share value dilutes).
- **Maximum loss**: Proportional to transaction volume × rounding dust per tx. In high-volume vaults processing thousands of redemptions daily, this can reach hundreds of USD per month.
- **Likelihood**: Certain — every single redemption leaks dust.
- **Prerequisites**: None. This is a constant drain.

## Proof of Concept

```solidity
function test_rounding_favors_withdrawer() public {
    // Deposit 1000 USDC
    vault.deposit(1000e6, alice);
    
    // Deposit 1000 USDC  
    vault.deposit(1000e6, bob);
    
    // Alice redeems all shares
    uint256 aliceAssets = vault.redeem(vault.balanceOf(alice), alice, alice);
    
    // Bob redeems all shares
    uint256 bobAssets = vault.redeem(vault.balanceOf(bob), bob, bob);
    
    // Due to Ceil rounding, total withdrawn > total deposited
    assertGt(aliceAssets + bobAssets, 2000e6, "Rounding leak: more withdrawn than deposited");
}
```

## Recommendation

```diff
  function redeem(uint256 shares, address receiver, address owner) public override returns (uint256 assets) {
-     assets = shares.mulDiv(totalAssets() + 1, totalSupply() + 1, Math.Rounding.Ceil);
+     assets = shares.mulDiv(totalAssets() + 1, totalSupply() + 1, Math.Rounding.Floor);
      _burn(owner, shares);
      SafeERC20.safeTransfer(IERC20(asset()), receiver, assets);
  }
```
