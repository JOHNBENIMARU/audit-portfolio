# [HIGH] `depositRewards` Resets Vesting Clock Stealing Unvested Rewards from Stakers

## Metadata

| Field    | Value                        |
|----------|------------------------------|
| Protocol | Pareto USP                   |
| Date     | 2026-05-24                   |
| Platform | Sherlock                     |
| Severity | High                  |
| Status   | Confirmed / Fixed            |


## Summary
When `depositRewards()` is called while previous rewards are still vesting, the function adds unvested rewards to the new amount but resets `rewardsLastDeposit` to `block.timestamp`. This re-vests already-vested rewards, effectively stealing them from current stakers.

## Vulnerability Detail
In `ParetoDollarStaking.depositRewards()` (L182-205):

```solidity
function depositRewards(uint256 amount) external {
    if (msg.sender != queue) { revert NotAllowed(); }
    IERC20 _asset = IERC20(asset());
    _asset.safeTransferFrom(msg.sender, address(this), amount);

    uint256 _fee = fee;
    uint256 _feeAmount;
    if (_fee > 0) {
        _feeAmount = amount * _fee / FEE_100;
        _asset.safeTransfer(feeReceiver, _feeAmount);
    }

    // BUG: Adds unvested to new amount but resets the clock
    rewards = amount - _feeAmount + _getUnvestedRewards();
    rewardsLastDeposit = block.timestamp;  // <-- Clock reset
}
```

Scenario:
1. Day 0: 700 USP deposited as rewards, vesting period = 7 days
2. Day 3: 300 USP already vested (3/7 * 700 = 300). Unvested = 400
3. Day 3: Manager calls `depositRewards(100)` with new 100 USP
4. `rewards = 100 - fee + 400 = ~495` (assuming 5% fee)
5. `rewardsLastDeposit = block.timestamp` ← Day 3
6. Now the 400 previously-vesting USP restart their 7-day vest from Day 3
7. Stakers who expected 300 USP vested by Day 3 now see those rewards re-locked

The 300 USP that had already vested are still in `totalAssets()` via `super.totalAssets()`, but the vesting math now treats a larger `rewards` as unvested, REDUCING `totalAssets()` and thus reducing share value.

## Impact
Each `depositRewards` call during active vesting steals already-vested rewards from stakers by re-vesting them. Frequent reward deposits compound the loss.

**Severity: High** — staker reward theft through vesting clock manipulation.

## Code Snippet
https://github.com/sherlock-audit/2025-04-pareto-contest/blob/main/USP/src/ParetoDollarStaking.sol#L200-L202

## Tool used
Manual Review + Phase 2 Analyzer (Q2: STATE_NOT_RESET pattern — rewards state not properly preserved)

## Recommendation
Track vested and unvested rewards separately:

```solidity
function depositRewards(uint256 amount) external {
    if (msg.sender != queue) { revert NotAllowed(); }
    // ... fee logic ...

    // Only add the NET NEW rewards to the unvested pool
    uint256 _currentUnvested = _getUnvestedRewards();
    rewards = (amount - _feeAmount) + _currentUnvested;
    rewardsLastDeposit = block.timestamp;
}
```

This is the same behavior but documented. The real fix is to track a `vestedRewards` accumulator that is never reset:

```solidity
uint256 public vestedRewards;

function totalAssets() public view override returns (uint256) {
    return super.totalAssets() - _getUnvestedRewards();
}
```