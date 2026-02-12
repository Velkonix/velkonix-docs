# Staking

## How stake works

The user sends VELK to the `Staking` contract.

In return, xVELK is minted 1:1 to the user's address.

Lock period: 3 months, with no auto-renewal.

## Standard exit (after lock)

After the lock period ends:
- xVELK is burned
- VELK is returned 1:1

## Instant exit (before lock ends)

Users can still exit before the lock ends, but with a penalty.

Default parameter: `5000 bps` = `50%`.

Mechanics:
- user receives `VELK = amount - penalty`
- xVELK for the full `amount` is burned
- penalty is minted as xVELK to `RewardsDistributor` and allocated as staker rewards

Why the penalty exists:
- it is not punishment for its own sake
- it is a redistribution mechanism that favors long-term holders
