# Claim/withdraw rewards

### Claim rewards

Claim earned rewards.

Reward for a non-locked stake is 30% (base rate) of full reward for a locked stake.

- `maxEpochs` is maximum number of epochs to claim rewards for (in one call). If you have rewards for many epochs, call method multiple times until all rewards are claimed. If not sure, use 100.

For delegator:
```js
// check you have rewards to claim:
sfcc.calcDelegationRewards(`address`, `stakerID`, 0, maxEpochs) // returns: rewards amount, first claimed epoch, last claimed epoch
// claim rewards:
sfcc.claimDelegationRewards(maxEpochs, `stakerID`, {from: `address`})
```
For validator:
```js
YOUR_ID = sfcc.getStakerID(`address`) // if 0, then staker doesn't exist, or SFC functions aren't initialized correctly
// check you have rewards to claim:
sfcc.calcValidatorRewards(YOUR_ID, 0, maxEpochs) // returns: rewards amount, first claimed epoch, last claimed epoch
// claim rewards:
sfcc.claimValidatorRewards(maxEpochs, {from: `address`})
```

#### Checks
- Delegation/validator must exist
- Delegation/validator isn't deactivated (i.e. didn't prepare to withdraw)
- `maxEpochs` >= 1
