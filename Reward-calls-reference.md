# Claim/withdraw rewards

### Claim rewards

Claim earned rewards.

Rewards for a non-locked stake are 30% (base rate) of full reward for the locked stake.

- `maxEpochs` is maximum number of epochs to claim rewards for (in one call). If you have rewards for many epochs, call method multiple times until all rewards are claimed. If not sure, use 100.

For delegator:
```js
// check you have rewards to claim:
sfc.contract.calcDelegationRewards(`address`, `stakerID`, 0, maxEpochs) // returns: rewards amount, first claimed epoch, last claimed epoch
// claim rewards:
sfc.contract.claimDelegationRewards(maxEpochs, `stakerID`, {from: `address`})
```
For validator:
```js
YOUR_ID = sfc.contract.getStakerID(`address`) // if 0, then staker doesn't exist, or SFC functions aren't initialized correctly
// check you have rewards to claim:
sfc.contract.calcValidatorRewards(YOUR_ID, 0, maxEpochs) // returns: rewards amount, first claimed epoch, last claimed epoch
// claim rewards:
sfc.contract.claimValidatorRewards(maxEpochs, {from: `address`})
```

#### Checks
- Delegation/validator must exist
- Delegation/validator isn't deactivated (i.e. didn't prepare to withdraw)
- `maxEpochs` >= 1
