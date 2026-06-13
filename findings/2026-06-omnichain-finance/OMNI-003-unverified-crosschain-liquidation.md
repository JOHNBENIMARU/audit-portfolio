# [HIGH] Permissionless liquidateCrossChain Allows Liquidation Without Verifying Health Factor on Destination

## Metadata

| Field    | Value                        |
|----------|------------------------------|
| Protocol | Omnichain Finance            |
| Date     | 2026-06-13                   |
| Platform | Immunefi                     |
| Severity | High                         |
| Status   | Confirmed                    |
| Report   | N/A                          |

## Summary

The `liquidateCrossChain()` function on the source chain takes the liquidator's word for the borrower's health factor without independently verifying it on the destination chain where the debt exists. The source chain sends a liquidation message with a snapshot of the borrower's collateral, but the destination chain processes the liquidation based on the payload without re-checking that the position is actually underwater at the time of message arrival.

## Vulnerability Detail

```solidity
// Source chain: anyone can call
function liquidateCrossChain(
    address borrower,
    uint16 debtChainId,
    address debtToken,
    uint256 repayAmount
) external payable {
    // @audit reads collateral locally — may be stale or manipulated
    uint256 collateral = getAccountCollateral(borrower);
    uint256 debtValue = pendingDebts[borrower][debtChainId]; // @audit local cache of cross-chain debt
    
    // @audit health factor check uses LOCAL data, not destination-chain truth
    require(collateral * 1e18 / debtValue < liquidationThreshold, "Not liquidatable");
    
    // Seize collateral on source
    _seizeCollateral(borrower, msg.sender, repayAmount);
    
    // Send message to destination to clear debt
    bytes memory payload = abi.encode(LIQUIDATE, borrower, debtToken, repayAmount);
    _send(debtChainId, payload, payable(msg.sender));
}

// Destination chain: receives liquidation
function _lzReceive(bytes memory payload) internal override {
    (uint8 action, address borrower, address token, uint256 amount) = 
        abi.decode(payload, (uint8, address, address, uint256));
    
    if (action == LIQUIDATE) {
        // @audit No health factor re-check! Trusts the source chain blindly
        _clearDebt(borrower, token, amount);
        // Collateral already seized on source chain — can't undo if position was healthy
    }
}
```

**Attack scenario:**
1. Borrower has a healthy position: 100 ETH collateral, 50 ETH debt (HF = 2.0).
2. Attacker calls `liquidateCrossChain` on a chain where `pendingDebts` is stale/inflated.
3. Source chain seizes borrower's collateral.
4. Destination chain clears debt without verifying the position was actually unhealthy.
5. Borrower loses collateral despite having a healthy position.

## Impact

- **Affected parties**: Any borrower with cross-chain positions.
- **Maximum loss**: Full collateral seizure of healthy positions.
- **Likelihood**: Medium — requires stale `pendingDebts` cache, which naturally occurs during cross-chain message delays.
- **Prerequisites**: Cross-chain debt data out of sync between chains.

## Proof of Concept

```solidity
function test_liquidate_healthy_position() public {
    // Borrower has healthy position: HF = 2.0
    // But pendingDebts on source chain is stale (shows 2x actual debt)
    
    vm.prank(attacker);
    sourceRouter.liquidateCrossChain(
        borrower, DST_CHAIN, USDC, 50 ether
    );
    
    // Borrower lost collateral despite being healthy
    assertEq(sourceRouter.getAccountCollateral(borrower), 0);
}
```

## Recommendation

Implement a two-phase liquidation: source chain requests verification from destination, destination confirms health factor, then source chain executes seizure.

```diff
+ // Phase 1: Request verification
  function liquidateCrossChain(address borrower, ...) external payable {
-     _seizeCollateral(borrower, msg.sender, repayAmount);
-     _send(debtChainId, abi.encode(LIQUIDATE, ...), payable(msg.sender));
+     _lockCollateral(borrower, repayAmount); // lock, don't seize yet
+     _send(debtChainId, abi.encode(VERIFY_LIQUIDATION, ...), payable(msg.sender));
  }

+ // Phase 2: Destination verifies and confirms
+ function _handleVerifyLiquidation(bytes memory payload) internal {
+     // Re-check health factor with LIVE data
+     require(getHealthFactor(borrower) < liquidationThreshold, "Position healthy");
+     _send(srcChainId, abi.encode(CONFIRM_LIQUIDATION, ...), payable(address(this)));
+ }
```
