# [HIGH] Missing Slippage Protection on swap() Exposes Users to Sandwich Attacks

## Metadata

| Field    | Value                        |
|----------|------------------------------|
| Protocol | StarGate Fork                |
| Date     | 2026-06-13                   |
| Platform | Sherlock                     |
| Severity | High                         |
| Status   | Confirmed                    |
| Report   | N/A                          |

## Summary

The `swap()` function in the bridge's Router contract performs a cross-chain token swap without enforcing a minimum output amount (`minAmountOut`). The parameter exists in the function signature but defaults to `0` in the internal processing and is never validated against the actual output. This exposes every bridge transaction to MEV sandwich attacks on both the source and destination chain DEXs.

## Vulnerability Detail

```solidity
// File: src/Router.sol#L156-L182
function swap(
    uint16 dstChainId,
    uint256 srcPoolId,
    uint256 dstPoolId,
    address payable refundAddress,
    uint256 amountLD,
    uint256 minAmountLD       // @audit parameter exists but never enforced
) external payable {
    Pool srcPool = pools[srcPoolId];
    
    // Deduct fee
    uint256 amountSD = srcPool.amountLDtoSD(amountLD);
    uint256 fee = srcPool.getFee(dstChainId, amountSD);
    uint256 amountAfterFee = amountSD - fee;
    
    // @audit minAmountLD is NEVER checked against amountAfterFee
    // Missing: require(srcPool.amountSDtoLD(amountAfterFee) >= minAmountLD, "Slippage");
    
    // Transfer tokens from user
    srcPool.token().safeTransferFrom(msg.sender, address(srcPool), amountLD);
    
    // Send cross-chain
    bytes memory payload = abi.encode(
        dstPoolId, 
        msg.sender,
        amountAfterFee    // @audit user has no guarantee on received amount
    );
    _send(dstChainId, payload, refundAddress);
}
```

On the destination chain, the received amount may be further reduced by:
- Dynamic fee recalculation based on pool imbalance
- Liquidity-based slippage in the destination pool
- Price movement during cross-chain message transit (1-10 min)

Without a slippage check, all of these reductions are silently absorbed by the user.

**Sandwich attack flow:**
1. MEV bot sees pending `swap()` tx in mempool.
2. Front-run: bot swaps in same direction, moving the pool price.
3. User's swap executes at worse rate.
4. Back-run: bot swaps back, pocketing the difference.

## Impact

- **Affected parties**: Every user making a cross-chain swap.
- **Maximum loss**: Up to 100% of swap amount in extreme cases (malicious pool imbalance). Typical sandwich: 1-5% per transaction.
- **Likelihood**: Certain — MEV bots actively monitor bridge routers.
- **Prerequisites**: None — every swap is vulnerable.

## Proof of Concept

```solidity
function test_no_slippage_check() public {
    uint256 amountIn = 1000e6; // 1000 USDC
    uint256 minOut = 950e6;    // User expects at least 950 USDC
    
    // Call swap with minAmountLD = 950
    vm.prank(user);
    router.swap{value: lzFee}(
        DST_CHAIN, SRC_POOL, DST_POOL, payable(user),
        amountIn,
        minOut    // this parameter is ignored internally
    );
    
    // Even if actual output is 500 USDC (50% slippage), tx succeeds
    // User has no protection
}
```

## Recommendation

```diff
  function swap(..., uint256 minAmountLD) external payable {
      uint256 amountSD = srcPool.amountLDtoSD(amountLD);
      uint256 fee = srcPool.getFee(dstChainId, amountSD);
      uint256 amountAfterFee = amountSD - fee;
      
+     // Enforce slippage protection
+     require(
+         srcPool.amountSDtoLD(amountAfterFee) >= minAmountLD,
+         "Router: slippage too high"
+     );
      
      srcPool.token().safeTransferFrom(msg.sender, address(srcPool), amountLD);
      _send(dstChainId, payload, refundAddress);
  }
```
