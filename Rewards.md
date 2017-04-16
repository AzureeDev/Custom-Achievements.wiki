You can setup rewards for your achievements. Players will get the reward if the achievement is unlocked.
There is some limitations to prevent abusive numbers.

This has to be in the achievement JSON file along with `reward_amount`.

## "reward_type" : "none" or nothing

Disable rewards for this achievement.

## "reward_type" : "money"

Gives money to the player. Maximum value is 1,000,000. Any values above will set it to the maximum.

## "reward_type" : "cc"

Gives Continental Coins to the player. Maximum value is 10. Any values above will set it to the maximum.

## "reward_type" : "experience"

Gives experience points to the player. The value is scaled with the player's current level, and the maximum value is 500,000. Any values above will set it to the maximum.

## "reward_type" : "offshore"

Gives offshore money to the player. Maximum value is 2,000,000. Any values above will set it to the maximum.