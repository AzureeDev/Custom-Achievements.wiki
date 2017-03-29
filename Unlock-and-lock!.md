Now the fun part: Unlock the achievement

## CustomAchievement:Unlock(id_achievement)

It will automatically set the `unlocked` json key to `true`, and display messages in-game. Once the player saw the messages, `displayed` key will turn to `true` as well. In the menu, it will tick the achievement and will place it at the bottom of the list.

**NOTE:** When the achievement is unlocked, the `number` json key will not increase or decrease anymore!


## CustomAchievement:Lock(id_achievement)

You can also lock an achievement with this function. It will reset the `number` key to 0, and set `displayed` and `unlocked` to `false`. You need to create a custom lock function if you are using different json keys.