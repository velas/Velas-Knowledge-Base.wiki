To calculate block rewards, the total stake amount (calculated from the beginning of the staking epoch) is multiplied by a constant (inflation rate) and distributed among validators and their delegators.

Staker's reward is always being counted in the end of epoch and depends on several parameters such as inflation rate, total pool stake, total pool reward, is staker validator or delegator and staker percentage in the pool.  
Some of these parameters can be changed by AI mechanisms, for example staking epoch duration or inflation rate. 

The validator is guaranteed to receive at least 40% of the pool reward. When a share of the total amount staked by delegators is less than or equal to 60% of a pool, the reward is distributed proportionally among participants. If the total delegators’ stake exceeds 60%, the delegators’ rewards are adjusted accordingly and the validator receives 40%. 

Reward can be withdrawn in full or for specific epochs with two restrictions: 
* reward can't be counted/claimed for current epoch
* stake/withdraw isn't allowed during period at the end of each epoch called STAKE_WITHDRAW_DISALLOW_PERIOD. This measure prevents stake manipulation based on the random seed value generated at the very end of the epoch.