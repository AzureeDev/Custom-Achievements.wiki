You can use one of the functions I've already done to use them directly in your mod. These are listed below:

##  CustomAchievement:IncreaseCounter(id_achievement, amount)
This function increases the `number` parameter by `amount`.

Example:

```LUA
if my_condition == true then
    CustomAchievement:IncreaseCounter("my_hard_achievement", 1) 
    -- It will increase the achievement "my_hard_achievement" number parameter by one.
end
```
Will increase the `number` key by 1.

```JSON
{
   "id":"my_hard_achievement_id",
   "name":"my_hard_achievement_name",
   "desc":"my_hard_achievement_desc",
   "number":1,
   "goal":10,
   "displayed":false,
   "unlocked":false,
   "texture":"texture_file"
}
```
If the goal is reached ( `>=` ), the achievement will automatically unlocks.
This function includes already the load and save of the achievement, so you don't need to call others functions.

##  CustomAchievement:DecreaseCounter(id_achievement, amount, prevent_negative)
Same as IncreaseCounter, but decreases the value instead.

Example:

```LUA
if my_condition == true then
    CustomAchievement:DecreaseCounter("my_hard_achievement", 1, false) 
    -- It will Decrease the achievement "my_hard_achievement" number parameter by one.
    -- prevent_negative is used to allow or not the number to go negative. In that case, I don't care, 
    -- so the value can go below zero. Turn the boolean on true to prevent that and set the minimal number to 0.
end
```

##  CustomAchievement:isHeistCompleted(id_achievement, id_level, id_diff)
This function will unlock the achievement if the player is playing on the heist `id_level` and on the difficulty `id_diff`.

You need to create a file in your mod hooked into missionendscreen.lua ( `lib/states/missionendstate` )

Then, include all your achievements into this hook:

```LUA
Hooks:PostHook( MissionEndState, "at_enter", "Unique_Function_Name", function(self)
	CustomAchievement:isHeistCompleted("id_achievement", "jewelry_store", "hard")
end)
```

The 3 next functions will need the same hooked functions.

## CustomAchievement:isHeistCountCompleted(id_achievement, id_level, id_diff, amount)
Same as above, but with a counter. Once `goal` in the JSON file is reached, it unlocks the achievement. Every finished heists will increase `number` by 1.


## CustomAchievement:isDifficultyCompleted(id_achievement, id_diff)
This function checks if the player finished any heist on the difficulty `id_diff`. If he succeed, the achievement is unlocked.


## CustomAchievement:isDifficultyCountCompleted(id_achievement, id_diff)
Same as `isDifficultyCompleted` but with a counter. Once `goal` in the JSON file is reached, it unlocks the achievement. Every finished heists will increase `number` by 1.