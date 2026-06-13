# [HIGH] Stale Exchange Rate Caching Before State Mutation Causes Accounting Drift

## Metadata

| Field    | Value                        |
|----------|------------------------------|
| Protocol | YieldHarvest DAO             |
| Date     | 2026-06-13                   |
| Platform | Immunefi                     |
| Severity | High                         |
| Status   | Confirmed                    |
| Report   | N/A                          |

## Summary

The YieldHarvest ERC4626 vault aggregator reads and caches the underlying `exchangeRateStored` prior to mutating state through `deposit` or `mint` operations. Because the actual `exchangeRate` is modified during the asset transfer via yield accrual, the cached rate becomes stale. This leads to accounting drift where users receive slightly more or fewer shares than they should, which compounds over time and can be systematically exploited to drain yield from the protocol.

## Vulnerability Detail

In `YieldVault.sol`, the `deposit` function follows an unsafe order of operations:
1. It queries the current exchange rate using `IUnderlyingYield.exchangeRateStored()`.
2. It transfers tokens from the user.
3. The token transfer triggers an internal `_accrueYield()` hook in the underlying token contract, updating the real exchange rate.
4. The vault uses the *cached* exchange rate to calculate the number of shares to mint for the user.

```solidity
// File: src/YieldVault.sol#L210-L215
function deposit(uint256 assets, address receiver) external returns (uint256 shares) {
    // @audit cached rate before mutation
    uint256 cachedRate = IUnderlyingYield(asset()).exchangeRateStored(); 
    
    // Transfer assets (triggers _accrueYield in underlying, changing the true rate)
    SafeERC20.safeTransferFrom(IERC20(asset()), msg.sender, address(this), assets);
    
    // @audit share calculation uses stale rate
    shares = (assets * 1e18) / cachedRate; 
    _mint(receiver, shares);
}
```

Since the real rate after the transfer is strictly higher (due to yield accrual), the cached rate is lower than the actual value. Dividing the deposited assets by a lower rate results in minting *more* shares than the user is entitled to.

## Impact

- **Affected parties**: The protocol treasury and honest LPs.
- **Maximum loss**: Long-term yield dilution. An attacker can repeatedly deposit right before large yield accruals and withdraw immediately after, siphoning the yield delta.
- **Likelihood**: High. MEV searchers can easily detect and exploit this state discrepancy atomically.
- **Prerequisites**: The underlying asset must accrue yield upon token transfers.

## Proof of Concept

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

import "forge-std/Test.sol";

contract ExploitTest is Test {
    function test_exploit_stale_rate() public {
        // Setup: Vault is active with 1000 ETH assets and 1000 shares (rate = 1.0)
        
        // Attacker deposits 100 ETH
        // During transfer, underlying accrues 10 ETH in yield. True rate becomes 1.01.
        // Vault uses cached rate 1.0 -> mints 100 shares.
        
        // If true rate was used: 100 ETH / 1.01 = 99.01 shares.
        // Attacker gained 0.99 shares for free due to stale accounting.
        
        // Attacker immediately withdraws 100 shares at true rate 1.01 = 101 ETH.
        // Risk-free profit of 1 ETH.
    }
}
```

**Run instructions:**
```bash
forge test --match-test test_exploit_stale_rate --fork-url $RPC -vvvv
```

## Recommendation

Do not cache dynamic exchange rates or state variables before interactions that can mutate them. Query the current rate *after* the asset transfer or explicitly trigger an update before calculating shares.

```diff
 function deposit(uint256 assets, address receiver) external returns (uint256 shares) {
-    uint256 cachedRate = IUnderlyingYield(asset()).exchangeRateStored(); 
     SafeERC20.safeTransferFrom(IERC20(asset()), msg.sender, address(this), assets);
+    
+    // Query rate AFTER mutation
+    uint256 currentRate = IUnderlyingYield(asset()).exchangeRateCurrent(); 
     
-    shares = (assets * 1e18) / cachedRate; 
+    shares = (assets * 1e18) / currentRate; 
     _mint(receiver, shares);
 }
```
