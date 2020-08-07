# Delegation calls

### Create delegation

Delegate a certain amount of FTM to a staker.

Delegation is applied in next epoch.

Minimum delegation `amount` is 1.0 FTM.

```js
sfc.contract.createDelegation(`stakerID`, {from: `address`, value: web3.toWei(`amount`, "ftm")})
```

#### Checks
- Staker must exist
- Staker is active: staker isn't a cheater, isn't pruned for being offline, didn't prepare to withdraw
- Delegated amount is greater or equal to `sfc.contract.minDelegation()`
- No more than one delegation per address
- This address isn't a staker
- `Total amount of delegations to staker` is less or equal to `15.0` * `staker's stake amount`

### Increase delegation stake

Increase stake by amount of sent FTM.

Note that it's not possible to call this function until all the rewards are claimed (rewards may be claimed even if they're locked). Locked rewards that are claimed are stashed until they are unlocked.

The new stake will be applied in next epoch.

Minimum stake to increase is 1.0 FTM.

```js
sfc.contract.increaseDelegation(`stakerID`, {from:`address`, value: web3.toWei(`amount`, "ftm")})
```

#### Checks
- Delegation must exist
- Delegation isn't deactivated
- All delegation rewards are claimed. Locked rewards that are claimed are stashed until they are unlocked.
- Staker is active: staker isn't a cheater, isn't pruned for being offline, didn't prepare to withdraw
- Increased amount is greater or equal to `sfc.contract.minDelegationIncrease()`

### Request to fully withdraw delegated stake

Put in a request to withdraw delegated stake. After a number of seconds and epochs have passed since calling the function below, you will be able to call `withdrawDelegation()` successfully.

Note that it's not possible to call this function until all the rewards are claimed (rewards may be claimed even if they're locked).

Pay attention that stashed rewards will be burned within this call, unless delegator called this function AFTER validator has prepared to withdraw.

The validator's stake will be decreased in next epoch by amount of delegation.

```js
sfc.contract.prepareToWithdrawDelegation(`stakerID`, {from: `address`})
```

#### Checks
- Delegation must exist
- All delegation rewards are claimed
- Delegation isn't deactivated (i.e. didn't prepare to withdraw)

### Request to partially withdraw delegated stake

Put in a request to partially withdraw delegated stake. After a number of seconds and epochs have passed since calling the function below, you will be able to call `withdrawByRequest()` successfully.

Note that it's not possible to call this function until all the rewards are claimed (rewards may be claimed even if they're locked). Locked rewards that are claimed are stashed until they are unlocked.

**The proportional part of stashed rewards will be burned within this call, unless delegator called this function AFTER validator has prepared to withdraw**.

`request ID` is any number which wasn't used by delegator before.
Remember this number, it'll be needed to finalize withdrawal. Use `0` if not sure.

Delegator cannot prepare to withdraw the whole stake with this call. Use `prepareToWithdrawDelegation` for this case.

The validator's stake will be decreased in next epoch by `amount to withdraw`.

```js
sfc.contract.prepareToWithdrawDelegationPartial(`request ID`, `stakerID`, web3.toWei(`amount to withdraw`, "ftm"), {from: `address`})
```

#### Checks
- Delegation must exist
- All delegation rewards are claimed
- Delegation isn't deactivated (i.e. didn't prepare to withdraw)
- request ID isn't occupied by another request
- `amount to withdraw` >= `minDelegationDecrease()`
- `left amount` >= `minDelegation()`

### Fully withdraw delegated stake

Withdraw delegated stake. Erases delegation object and withdraws delegated stake.

Note that a number of seconds and epochs must elapse since `prepareToWithdrawDelegation` call.

If staker is a cheater (i.e. doublesigned in DAG), then delegation will be erased, but delegated stake won't be withdrawn (i.e. will be slashed).

```js
sfc.contract.withdrawDelegation(`stakerID`, {from: `address`})
```

#### Checks
- Either passed at least `sfc.contract.delegationLockPeriodTime()` seconds since `prepareToWithdrawDelegation` was called,
or validator has withdrawn already
- Either passed at least `sfc.contract.delegationLockPeriodEpochs()` epochs since `prepareToWithdrawDelegation` was called,
or validator has withdrawn already

### Partially withdraw delegated stake

Finalize withdrawal request. Erases request object and withdraws requested stake, transfers requested stake to account address.

Note that a number of seconds and epochs must elapse since `prepareToWithdrawDelegationPartial` call.

If staker is a cheater (i.e. doublesigned in DAG), then object will be erased, but stake won't be withdrawn (i.e. will be slashed).

```js
sfc.contract.withdrawByRequest(`request ID`, {from: `address`})
```

#### Checks
- Either passed at least `sfc.contract.delegationLockPeriodTime()` seconds since `prepareToWithdrawDelegationPartial` was called,
or validator has withdrawn already
- Either passed at least `sfc.contract.delegationLockPeriodEpochs()` epochs since `prepareToWithdrawDelegationPartial` was called,
or validator has withdrawn already

### Lock up

Lock up delegation.

Rewards for a non-locked stake are 30% (base rate) of full rewards for the locked stake.

Note that in a case of starting withdrawal before lockup period expired, the following penalty will be withheld from a withdrawn amount:
- 85% of rewards received for epochs during the lockup period. On partial withdrawal, the penalty is multipled by a ratio of withdrawn stake (in a case of withdrawing a half of stake, `85%`/2=`42.5%` penalty is applied). 85% is calculated as (`base rate = 30%`)/2 + `lockup rate = 70%`.

Note that validator's stake must be locked up before validator's delegations can lock their stake. The specified lockup period of a delegation cannot end later than a current lockup period of the validator.

Arguments:
- `lockup duration` - lockup duration in seconds. Must be >= 14 days, <= 365 days.

```js
sfc.contract.lockUpDelegation(`lockup duration`, `stakerID`, {from: `address`})
```

#### Checks
- Previous lockup period (if any) end earlier than the new period
- `lockup duration` >= 14 days
- `lockup duration` <= 365 days
- Validator's lockup period end later than delegation's lockup period
