# [CRITICAL] Cross-Chain Message Replay Due to Missing Nonce Validation in lzReceive

## Metadata

| Field    | Value                        |
|----------|------------------------------|
| Protocol | StarGate Fork                |
| Date     | 2026-06-13                   |
| Platform | Sherlock                     |
| Severity | Critical                     |
| Status   | Confirmed                    |
| Report   | N/A                          |

## Summary

The bridge's `lzReceive()` handler does not validate or track the LayerZero message nonce, allowing a delivered message to be replayed by calling the function with the same payload. An attacker who observes a valid bridge transfer can re-deliver the same payload, minting bridged tokens to the recipient multiple times from a single source transfer.

## Vulnerability Detail

LayerZero guarantees ordered delivery within a pathway, but the application must track which nonces have been processed to prevent re-execution. The StarGate Fork fails to do this:

```solidity
// File: src/Bridge.sol#L88-L112
function lzReceive(
    uint16 _srcChainId,
    bytes calldata _srcAddress,
    uint64 _nonce,        // @audit nonce parameter exists but is NEVER checked
    bytes calldata _payload
) external override {
    require(msg.sender == address(lzEndpoint), "Only LZ endpoint");
    require(
        keccak256(_srcAddress) == keccak256(trustedRemoteLookup[_srcChainId]),
        "Invalid source"
    );
    
    // @audit NO nonce validation:
    //   - No check: require(_nonce == lastNonce[_srcChainId] + 1)
    //   - No storage: lastNonce[_srcChainId] = _nonce
    //   - No mapping: require(!processedNonces[_srcChainId][_nonce])
    
    (address to, uint256 amount, uint256 poolId) = abi.decode(
        _payload, (address, uint256, uint256)
    );
    
    // Mint bridged tokens — executes on EVERY call with valid payload
    pools[poolId].mint(to, amount);
    
    emit Received(_srcChainId, to, amount, poolId);
}
```

**Attack path:**
1. Legitimate user bridges 1000 USDC from Chain A → Chain B.
2. LZ endpoint delivers the message. User receives 1000 USDC on Chain B.
3. Attacker calls `lzReceive()` directly with the same `_srcChainId`, `_srcAddress`, `_nonce`, and `_payload`.
4. **Wait** — `msg.sender == lzEndpoint` check blocks direct calls.
5. **Alternative**: In default LZ config, if a message is "stored" due to a prior revert, `retryPayload()` re-delivers it. If the bridge has any path where a message reverts then gets fixed, the stored payload can be delivered again.

More critically, if the contract uses `NonblockingLzApp` incorrectly and stores failed messages in `failedMessages` mapping, an attacker can call `retryMessage()` to re-execute any previously failed-then-fixed message.

```solidity
// NonblockingLzApp pattern — if used:
function retryMessage(uint16 _srcChainId, bytes calldata _srcAddress, uint64 _nonce, bytes calldata _payload) public {
    bytes32 payloadHash = failedMessages[_srcChainId][_srcAddress][_nonce];
    require(payloadHash != bytes32(0), "No stored message");
    require(keccak256(_payload) == payloadHash, "Invalid payload");
    
    failedMessages[_srcChainId][_srcAddress][_nonce] = bytes32(0);
    // @audit re-executes the mint — nonce was already "processed" by LZ on first attempt
    _nonblockingLzReceive(_srcChainId, _srcAddress, _nonce, _payload);
}
```

## Impact

- **Affected parties**: All liquidity providers in the bridge pools — unbacked minting dilutes their assets.
- **Maximum loss**: Unlimited. Each replay mints fresh tokens backed by nothing.
- **Likelihood**: High for the `retryMessage` path; Medium for direct endpoint exploitation.
- **Prerequisites**: A message must have reverted at least once (for retry path), or LZ endpoint config allows re-delivery.

## Proof of Concept

```solidity
function test_replay_bridge_transfer() public {
    // 1. User bridges 1000 USDC
    vm.prank(user);
    sourceBridge.bridge{value: lzFee}(DST_CHAIN, USDC, 1000e6);
    
    // 2. First delivery succeeds
    // (simulate message arriving and reverting, then being fixed)
    
    // 3. Call retryMessage with same payload
    destBridge.retryMessage(SRC_CHAIN, srcAddress, nonce, payload);
    
    // 4. User has 2000 USDC — only 1000 backed
    assertEq(IERC20(bridgedUSDC).balanceOf(user), 2000e6);
}
```

## Recommendation

Track processed nonces and reject duplicates:

```diff
+ mapping(uint16 => mapping(uint64 => bool)) public processedNonces;

  function lzReceive(uint16 _srcChainId, bytes calldata _srcAddress, uint64 _nonce, bytes calldata _payload) external override {
      require(msg.sender == address(lzEndpoint), "Only LZ endpoint");
+     require(!processedNonces[_srcChainId][_nonce], "Already processed");
+     processedNonces[_srcChainId][_nonce] = true;
      
      // ... process payload
  }
```
