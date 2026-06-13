# [MEDIUM] `_send()` Uses Entire Contract ETH Balance as MessagingFee

## Metadata

| Field    | Value                        |
|----------|------------------------------|
| Protocol | Lend V2                      |
| Date     | 2026-05-24                   |
| Platform | Sherlock                     |
| Severity | Medium                  |
| Status   | Confirmed / Fixed            |


## Summary
Every LayerZero message sent by CrossChainRouter uses `address(this).balance` as the messaging fee, draining all ETH from the contract. This causes DoS for subsequent cross-chain operations and overpayment to LayerZero.

## Vulnerability Detail
In `CrossChainRouter._send()` (L814-821):
```solidity
function _send(...) internal {
    bytes memory payload = abi.encode(...);
    bytes memory options = OptionsBuilder.newOptions().addExecutorLzReceiveOption(1_000_000, 0);
    _lzSend(_dstEid, payload, options, MessagingFee(address(this).balance, 0), payable(address(this)));
}
```

The entire ETH balance is passed as `MessagingFee`. This creates three issues:

### 1. Sequential Message DoS
When `_handleLiquidationExecute()` (L312-366) processes a liquidation on Chain A, it:
1. Seizes collateral (state changes)
2. Calls `_send()` to send `LiquidationSuccess` back to Chain B

If another `_send()` was called earlier in the same execution context (or if the contract balance was drained by a prior message), this `_send()` reverts with `NotEnoughNative`. The collateral is seized but the confirmation never reaches Chain B — the protocol is now in an inconsistent state.

### 2. Overpayment
LayerZero fees are typically a small fraction of the contract's ETH balance. Sending the entire balance means massive overpayment. While LayerZero refunds excess to `payable(address(this))`, the refund may not arrive in the same transaction.

### 3. Griefing
Anyone can call `borrowCrossChain{value: 1 wei}()` to trigger `_send()` which drains whatever ETH the contract holds, blocking all subsequent cross-chain operations until more ETH is deposited.

## Impact
Denial of service for cross-chain liquidations, borrows, and repayments. State inconsistency when liquidation confirmations fail to send.

**Severity: Medium** — temporary DoS with potential state inconsistency.

## Code Snippet
https://github.com/sherlock-audit/2025-05-lend-audit-contest/blob/main/Lend-V2/src/LayerZero/CrossChainRouter.sol#L820

## Tool used
Manual Review

## Recommendation
Estimate the actual LayerZero fee using `_quote()` before sending:

```solidity
function _send(uint32 _dstEid, ...) internal {
    bytes memory payload = abi.encode(...);
    bytes memory options = OptionsBuilder.newOptions().addExecutorLzReceiveOption(1_000_000, 0);
    
    // Quote actual fee instead of sending entire balance
    MessagingFee memory fee = _quote(_dstEid, payload, options, false);
    require(address(this).balance >= fee.nativeFee, "Insufficient ETH for LZ fee");
    
    _lzSend(_dstEid, payload, options, fee, payable(address(this)));
}
```