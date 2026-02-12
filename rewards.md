# Rewards

`RewardsDistributor` distributes rewards among users who deposited xVELK into the rewards system.

Rewards are paid in xVELK.

Distribution is proportional to each user's xVELK share in `totalDeposits`.

Accounting is tracked with:
- `accRewardPerShare`
- `userRewardDebt`
- `userPendingRewards`

These variables ensure:
- fair accrual without double counting
- users can claim rewards at any time
