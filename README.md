# Limit Orders #

## Placing Orders ##

1. Users specify which pool to place the order for, what tick to sell their tokens at, which direction the swap is happening, and how many tokens to sell
2. Since users may specify any arbitrary tick, we'll pick the closest actual usable tick based on the tick spacing of the pool - rounding down by default.
3. We save their order in storage - some sort of mapping
4. We mint them some "claim" tokens they can use to claim output tokens later on that uniquely represent their order parameters
5. We transfer the input tokens from their wallet to the hook contract


## Cancelling Orders ##

We delete the pending order from the mapping, burn the claim tokens, reduce the claim token total supply, and send their input tokens back to them.

## Redeeming Output Tokens ##

How do we calculate the user's share of output tokens?

Given:

- claimTokens = amount of claimable input tokens they have. this is equal to how many input tokens they provided.
- totalClaimableForPosition = amount of output tokens we have from executing this position (not necessarily just for this user, but all users who placed this order)
- totalInputAmountForPosition = total supply of input tokens for this position placed across limit orders we are tracking (across all users)
- The user's output token amount then is a percentage of the total claimable output tokens that is proportional to their share of input tokens for this position.

- User's % share of input amount = claimTokens / totalInputAmountForPosition
- User's share of output tokens = totalClaimableForPosition * (claimTokens / totalInputAmountForPosition)
    - which is also equal to (claimTokens * totalClaimableForPosition) / totalInputAmountForPosition


## Executing Orders ##

Assuming the order information is provided to us by a higher-level function (afterSwap):

1. Call poolManager.swap to conduct the actual swap. This will return a BalanceDelta
2. Settle all balances with the pool manager
3. Remove the swapped amount of input tokens from the pendingOrders mapping
4. Increase the amount of output tokens now claimable for this position in the claimableOutputTokens mapping

## Testing ##

1. Place a zeroForOne i.e. sell Token 0 order, and make sure it's executed if tick goes up enough
2. Place a oneForZero i.e. sell Token 1 order, and make sure it's executed if tick goes down enough
3. Place two separate orders at different ticks, and make sure only one of them is executed if the fulfillment of the first order makes the second order no longer eligible to be executed
4. Place two separate orders at different ticks, and make sure both are executed if they remain eligible with the tick shift


```
$ forge test
```
