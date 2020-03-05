# Claim/withdraw rewards

### Claim rewards

Claim earned rewards.

- `max_epochs` is maximum number of epochs to claim rewards for (in one call). If you have rewards for many epochs, call method multiple times until all rewards are claimed. If not sure, use 40.

If rewards are locked (i.e. `sfc.rewardsAllowed()` returns `false`), then rewards won't be transferred to delegator's account directly.
Instead, rewards will be stashed until rewards are unlocked. Rewards may be unstashed with `sfc.unstashRewards`.

For delegator:
```js
// check you have rewards to claim:
sfc.calcDelegationRewards(`address`, 0, max_epochs) // returns: rewards amount, first claimed epoch, last claimed epoch
// claim rewards:
sfc.claimDelegationRewards(max_epochs, {from: `address`})
```
For validator:
```js
YOUR_ID = sfc.getStakerID(`address`) // if 0, then staker doesn't exist, or SFC functions aren't initialized correctly
// check you have rewards to claim:
sfc.calcValidatorRewards(YOUR_ID, 0, max_epochs) // returns: rewards amount, first claimed epoch, last claimed epoch
// claim rewards:
sfc.claimValidatorRewards(max_epochs, {from: `address`})
```

#### Checks
- Delegator/validator must exist
- Delegator/validator isn't deactivated (i.e. didn't prepare to withdraw)
- `max_epochs` >= 1

### Unstash rewards

Withdraw claimed but previously locked rewards.

```js
// check you have rewards stash
sfc.rewardsStash(`address`, 0)
// withdraw rewards
sfc.unstashRewards({from: `address`})
```

#### Checks
- Amount of stashed rewards isn't `0`
- `rewardsAllowed()` returns `true`

# Rewards unlocking

Rewards are unlocked when either 6 months passed or until at least TARGET% of the supply is staked,
where TARGET% starts with 80% and decreases 1% every week

Getters related to rewards unlocking:
* Are rewards unlocked: `sfc.rewardsAllowed()`
* Current staked supply ratio: `sfc.bondedRatio()`
* Current staked supply target: `sfc.bondedTargetRewardUnlock()`
