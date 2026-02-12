# Treasury Ops

`Treasury` is the reward source and operator.

## depositRewards

An admin transfers VELK into `Treasury`.

`Treasury` mints equivalent xVELK to `RewardsDistributor` and calls `notifyReward`.

Typical use cases:
- manually fund rewards (for example, from part of protocol revenue)
- top up the rewards pool by governance decision

## buyback

`Treasury` can swap `tokenIn` to VELK through a selected router.

If `distributeRewards = true`:
- bought VELK is converted to xVELK
- xVELK is minted to `RewardsDistributor`
- `notifyReward` is called
