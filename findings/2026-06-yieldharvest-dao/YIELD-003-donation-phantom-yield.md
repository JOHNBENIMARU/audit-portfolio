# [MEDIUM] Donation-Based Exchange Rate Manipulation Enables Phantom Yield Extraction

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

The vault's `totalAssets()` function returns `IERC20(asset()).balanceOf(address(this))`, which includes tokens sent directly to the contract via `transfer()` without going through `deposit()`. An attacker can inflate `totalAssets()` by donating tokens, artificially increasing the exchange rate. While donation-based inflation alone is often gated, YieldHarvest's `harvestYield()` function uses `totalAssets() - lastRecordedAssets` to calculate distributable yield, treating donated tokens as legitimate yield that gets distributed to the fee recipient.

## Vulnerability Detail

```solidity
// File: src/YieldVault.sol#L88-L95
function harvestYield() external onlyKeeper {
    uint256 currentAssets = totalAssets(); // @audit uses balanceOf — includes donations
    uint256 yield = currentAssets - lastRecordedAssets;
    
    if (yield > 0) {
        uint256 fee = (yield * performanceFee) / 10000; // @audit fee on phantom yield
        token.transfer(feeRecipient, fee);
        lastRecordedAssets = currentAssets - fee;
    }
}

function totalAssets() public view override returns (uint256) {
    return IERC20(asset()).balanceOf(address(this)); // @audit donation-vulnerable
}
```

**Attack scenario (if attacker controls or colludes with keeper):**
1. Attacker deposits 100 tokens → receives shares.
2. Attacker donates 1000 tokens directly to vault.
3. Keeper calls `harvestYield()` — "yield" = 1000 tokens.
4. Fee = 1000 * 20% = 200 tokens sent to feeRecipient.
5. `lastRecordedAssets` updated. Exchange rate inflated.
6. Attacker redeems shares at inflated rate.

Even without keeper collusion, the keeper's regular `harvestYield()` call will process donated tokens as yield, sending unearned fees.

## Impact

- **Affected parties**: Protocol treasury (fee leakage) and depositors (exchange rate distortion).
- **Maximum loss**: Bounded by `performanceFee` percentage of donated amount per harvest cycle.
- **Likelihood**: Medium — requires either keeper collusion or an attacker willing to donate tokens to extract a fraction via fee manipulation.
- **Prerequisites**: `harvestYield()` must be callable (keeper role), and `totalAssets()` must use `balanceOf`.

## Proof of Concept

```solidity
function test_donation_phantom_yield() public {
    // Setup: vault has 1000 tokens from real deposits
    // lastRecordedAssets = 1000
    
    // Attacker donates 500 tokens directly
    token.transfer(address(vault), 500e18);
    
    // Keeper harvests
    vm.prank(keeper);
    vault.harvestYield();
    
    // Fee recipient received 20% of 500 = 100 tokens
    // These tokens are NOT from real yield — they're from donation
    assertEq(token.balanceOf(feeRecipient), 100e18);
}
```

## Recommendation

Track deposits internally instead of relying on `balanceOf`:

```diff
+ uint256 private _totalManagedAssets;

  function totalAssets() public view override returns (uint256) {
-     return IERC20(asset()).balanceOf(address(this));
+     return _totalManagedAssets;
  }

  function deposit(uint256 assets, address receiver) public override returns (uint256) {
+     _totalManagedAssets += assets;
      return super.deposit(assets, receiver);
  }

  function withdraw(uint256 assets, address receiver, address owner) public override returns (uint256) {
+     _totalManagedAssets -= assets;
      return super.withdraw(assets, receiver, owner);
  }
```
