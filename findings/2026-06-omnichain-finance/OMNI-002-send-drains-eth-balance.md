# [HIGH] _send() Passes Entire Contract ETH Balance as LayerZero Fee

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

The internal `_send()` function passes `address(this).balance` as the LayerZero messaging fee instead of the actual required fee amount. Any excess ETH held by the contract — from user deposits, accumulated fees, or direct transfers — is sent to the LayerZero endpoint as an overpayment, effectively draining the contract's ETH reserves on every cross-chain message.

## Vulnerability Detail

```solidity
// File: src/CrossChainRouter.sol#L210-L225
function _send(
    uint16 dstChainId,
    bytes memory payload,
    address payable refundAddress
) internal {
    ILayerZeroEndpoint(lzEndpoint).send{value: address(this).balance}(
        //                                    ^^^^^^^^^^^^^^^^^^^^^^^^
        // @audit sends ALL ETH, not just the required fee
        dstChainId,
        trustedRemoteLookup[dstChainId],
        payload,
        refundAddress,    // refund goes to user, not contract
        address(0),
        bytes("")
    );
}
```

The LayerZero endpoint charges a fee (typically 0.001-0.01 ETH) and **refunds the excess to `refundAddress`** — which is the user's address, not the contract. This means:

1. Contract holds 10 ETH from various operations.
2. User calls a cross-chain function. LZ fee = 0.005 ETH.
3. `_send()` passes all 10 ETH to LZ endpoint.
4. LZ takes 0.005 ETH fee, refunds 9.995 ETH to **the user**.
5. Contract just lost 9.995 ETH to the user.

## Impact

- **Affected parties**: Protocol treasury — all ETH held by the contract is drained.
- **Maximum loss**: Entire ETH balance of the contract per cross-chain call.
- **Likelihood**: High — any user calling a cross-chain function triggers this.
- **Prerequisites**: Contract must hold ETH beyond the LZ fee amount.

## Proof of Concept

```solidity
function test_send_drains_eth() public {
    // Contract has 10 ETH from deposits/fees
    vm.deal(address(router), 10 ether);
    
    // Attacker initiates a cheap cross-chain call
    vm.prank(attacker);
    router.borrowCrossChain{value: 0.01 ether}(DST_CHAIN, USDC, 1e6);
    
    // Contract ETH: 0 (all sent to LZ endpoint)
    assertEq(address(router).balance, 0);
    
    // Attacker received refund of ~10 ETH
    assertGt(attacker.balance, 9 ether);
}
```

## Recommendation

Estimate the required fee and pass only that amount:

```diff
  function _send(uint16 dstChainId, bytes memory payload, address payable refundAddress) internal {
+     (uint256 nativeFee, ) = ILayerZeroEndpoint(lzEndpoint).estimateFees(
+         dstChainId, address(this), payload, false, bytes("")
+     );
+     require(address(this).balance >= nativeFee, "Insufficient fee");
+     
-     ILayerZeroEndpoint(lzEndpoint).send{value: address(this).balance}(
+     ILayerZeroEndpoint(lzEndpoint).send{value: nativeFee}(
          dstChainId, trustedRemoteLookup[dstChainId], payload,
-         refundAddress, address(0), bytes("")
+         payable(address(this)), address(0), bytes("")  // refund to contract
      );
  }
```
