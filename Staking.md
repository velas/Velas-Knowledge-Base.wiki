There are two options for staking in the Velas system - creating own pool and become validator or become existing pool delegator. 
Pool rewards are proportionally distributed between a validator and the staking delegators (if delegators’ percentage of stake is below 60%, otherwise delegators’ rewards are adjusted accordingly and the validator receives 40%).

## Validator 

To create a pool, you must first install a node (node can be installed from Staking Page in [wallet](wallet.velas.com)) and then stake on your pool. The total stake amount of a candidate on their own pool cannot be less than candidate minimum stake (1m VLX). After a new active pool is created, candidate can be selected as validator in the beginning of next staking epoch and starts receiving rewards. 

If a candidate withdraws all of their coins from their pool, the pool becomes inactive and does not take part in the next validator selection process. 

## Delegator

To become pool delegator participant should stake least the minimum stake (10k VLX) on the existing pool. If pool will be chosen as validator, delegator shares the pool reward proportionally with other participants.

## Withdrawal 

Coins can be withdrawn from a candidate's pool at any time if it's not a validator in current epoch. 
Pool participant (validator or delegator) can schedule withdrawal from the pool and claim it after epoch ends. 

## Moving stake 

A participant (delegator or candidate) can move their full or partial stake amount from one pool to another without withdrawing the amount from the contract.
