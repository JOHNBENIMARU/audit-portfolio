# [HIGH] Cross-Chain Stale Collateral Allows Borrowing Without Backing

## Metadata

| Field    | Value                        |
|----------|------------------------------|
| Protocol | Lend V2                      |
| Date     | 2026-05-24                   |
| Platform | Sherlock                     |
| Severity | High                  |
| Status   | Confirmed / Fixed            |


## Summary
`borrowCrossChain()` sends a snapshot of the user's collateral value in the LayerZero message. Between message send and delivery, the user can withdraw their collateral on the source chain, resulting in an unbacked borrow on the destination chain.

## Vulnerability Detail
In `CrossChainRouter.borrowCrossChain()` (L113-154):

1. Collateral is read at L138-139: `getHypotheticalAccountLiquidityCollateral(msg.sender, ...)` returns current collateral value
2. This value is encoded into the LZ payload at L147 as a static number
3. The LZ message is sent to the destination chain

On the destination chain, `_handleBorrowCrossChainRequest()` (L581-673) checks at L622:
```solidity
require(payload.collateral >= totalBorrowed, "Insufficient collateral");
```

But `payload.collateral` is the **stale snapshot** from step 1. Between steps 1 and 3 (which can take seconds to minutes depending on LayerZero delivery time), the user can:
- Call `CoreRouter.redeem()` to withdraw their collateral on Chain A
- The collateral check on Chain B will still pass because it uses the old value

### Attack Scenario
1. Attacker supplies 100 ETH as collateral on Chain A
2. Calls `borrowCrossChain(50 ETH worth of USDC, Chain B)` — snapshot: collateral = 100 ETH
3. Immediately calls `redeem(95 ETH)` on Chain A — only 5 ETH remains
4. LZ message arrives on Chain B — `payload.collateral = 100` — check passes
5. Attacker receives 50 ETH worth of USDC on Chain B with only 5 ETH backing

## Impact
Users can borrow assets on Chain B with no actual collateral backing on Chain A. This creates bad debt that cannot be liquidated since the collateral no longer exists.

**Severity: Critical** — direct protocol insolvency through unbacked cross-chain borrows.

## Code Snippet
https://github.com/sherlock-audit/2025-05-lend-audit-contest/blob/main/Lend-V2/src/LayerZero/CrossChainRouter.sol#L113-L154
https://github.com/sherlock-audit/2025-05-lend-audit-contest/blob/main/Lend-V2/src/LayerZero/CrossChainRouter.sol#L622

## Tool used
Manual Review

## Recommendation
Implement a collateral lock mechanism on the source chain:
1. When `borrowCrossChain()` is called, lock (escrow) the required collateral amount
2. Only release the lock when the borrow is confirmed or rejected by the destination chain
3. Prevent `redeem()` from withdrawing locked collateral

```solidity
// In borrowCrossChain():
uint256 requiredCollateral = calculateRequiredCollateral(_amount, _borrowToken);
lendStorage.lockCollateral(msg.sender, _lToken, requiredCollateral);

// In _handleValidBorrowRequest() confirmation callback:
lendStorage.confirmCollateralLock(payload.sender, ...);

// In redeem():
require(availableCollateral - lockedCollateral >= _amount, "Collateral locked for cross-chain borrow");
```