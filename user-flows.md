# User Flows

## Staking

1. **Stake**
   - User -> Staking: VELK
   - Staking -> User: mint xVELK

2. **Exit after lock**
   - User: burn xVELK
   - Staking -> User: VELK

3. **Instant exit before lock**
   - User: burn xVELK
   - Staking -> User: VELK (payout)
   - RewardsDistributor: mint xVELK (penalty) + `notifyReward`

## Participating in rewards

- User -> RewardsDistributor: deposit xVELK
- Claim:
  - RewardsDistributor -> User: xVELK

## Treasury flows

- Admin -> Treasury: VELK (`depositRewards`)
- Treasury -> RewardsDistributor: mint xVELK + `notifyReward`

- Treasury buyback:
  - Router -> Treasury: VELK
  - optional: Treasury -> RewardsDistributor: mint xVELK + `notifyReward`
