You can use one of the functions I've already done to use them directly in your mod. These are listed below:

### CustomAchievement:IncreaseCounter(id_achievement, amount)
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

###  CustomAchievement:DecreaseCounter(id_achievement, amount, prevent_negative)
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

***


###  CustomAchievement:isHeistCompleted(id_achievement, id_level, id_diff)
This function will unlock the achievement if the player is playing on the heist `id_level` and on the difficulty `id_diff`.

You need to create a file in your mod hooked into missionendscreen.lua ( `lib/states/missionendstate` )

Then, include all your achievements into this hook:

```LUA
Hooks:PostHook( MissionEndState, "at_enter", "Unique_Function_Name", function(self)
	CustomAchievement:isHeistCompleted("id_achievement", "jewelry_store", "hard")
end)
```

The 3 next functions will need the same hooked functions.

### CustomAchievement:isHeistCountCompleted(id_achievement, id_level, id_diff)
Same as above, but with a counter. Once `goal` in the JSON file is reached, it unlocks the achievement. Every finished heists will increase `number` by 1.


### CustomAchievement:isDifficultyCompleted(id_achievement, id_diff)
This function checks if the player finished any heist on the difficulty `id_diff`. If he succeed, the achievement is unlocked.


### CustomAchievement:isDifficultyCountCompleted(id_achievement, id_diff)
Same as `isDifficultyCompleted` but with a counter. Once `goal` in the JSON file is reached, it unlocks the achievement. Every finished heists will increase `number` by 1.


***

> For the following functions, `id_weapon` must be the unit name. For example, the AWP custom weapon ID here is `"awpgear"`, and not `"wpn_fps_snp_awpgear"`.

### CustomAchievement:isPrimaryWeaponEquipped(id_achievement, id_weapon)
This function will unlock the achievement if `id_weapon` is equipped by the player. `id_weapon` has to be a primary weapon! **Compatible with custom weapons.**

### CustomAchievement:isPrimaryWeaponCountEquipped(id_achievement, id_weapon)
Same as `isPrimaryWeaponEquipped` but with a counter. Once `goal` is reached, the achievement unlocks. `id_weapon` has to be a primary weapon! **Compatible with custom weapons.**

### CustomAchievement:isSecondaryWeaponEquipped(id_achievement, id_weapon)
This function will unlock the achievement if `id_weapon` is equipped by the player. `id_weapon` has to be a secondary weapon! **Compatible with custom weapons.**

### CustomAchievement:isSecondaryWeaponCountEquipped(id_achievement, id_weapon)
Same as `isSecondaryWeaponEquipped` but with a counter. Once `goal` is reached, the achievement unlocks. `id_weapon` has to be a secondary weapon! **Compatible with custom weapons.**

### CustomAchievement:AddKillsByWeaponTotal(id_achievement, id_weapon)
This will increase `number` with the number of kills the player made. You need to hook it either here:
```LUA
-- lib/states/missionendstate
Hooks:PostHook( MissionEndState, "at_enter", "uniq_function_name", function(self)
	CustomAchievement:AddKillsByWeaponTotal("achiev_name", "awpgear")
end)
```
or in any other function that the game checks every seconds. **Compatible with custom weapons.**

### CustomAchievement:isKillsFilledByWeaponSession(id_achievement, id_weapon)
Almost the same as above, but doesn't store the value once the heist is done. The kills must be filled before the end to trigger the unlock.

### CustomAchievement:AddKillsByWeaponTotalOnMap(id_achievement, id_weapon, id_level)
Same as `AddKillsByWeaponTotal` but include a specified map into the condition to unlock it.

### CustomAchievement:isKillsFilledByWeaponSessionOnMap(id_achievement, id_weapon, id_level)
Same as `isKillsFilledByWeaponSession` but include a specified map into the condition to unlock it.

### CustomAchievement:AddKillsByWeaponTotalOnDifficulty(id_achievement, id_weapon, id_diff)
Same as `AddKillsByWeaponTotal` but include a specified difficulty into the condition to unlock it.

### CustomAchievement:isKillsFilledByWeaponSessionOnDifficulty(id_achievement, id_weapon, id_diff)
Same as `isKillsFilledByWeaponSession` but include a specified difficulty into the condition to unlock it.

### CustomAchievement:AddKillsByWeaponTotalOnMapAndDifficulty(id_achievement, id_weapon, id_level, id_diff)
Combines `AddKillsByWeaponTotalOnMap` and `AddKillsByWeaponTotalOnDifficulty` into one function.

### CustomAchievement:isKillsFilledByWeaponSessionOnMapAndDifficulty(id_achievement, id_weapon, id_level, id_diff)
Combines `isKillsFilledByWeaponSessionOnMap` and `isKillsFilledByWeaponSessionOnDifficulty` into one function.

### CustomAchievement:WeaponEquippedOnDiff(ach_id, weapon_id, diff_id)
This function unlocks the achievement if the player finish a heist on `diff_id` difficulty and with the weapon `weapon_id`.

### CustomAchievement:WeaponEquippedOnMapAndDiff(ach_id, id_level, weapon_id, diff_id)
This function unlocks the achievement if the player finish a heist on the `id_level` level ID, `diff_id` difficulty, with the weapon `weapon_id`.

### CustomAchievement:isSpecialKilled(id_achievement, id_special, data)
> `data` variable is used by StatisticsManager:killed(data). You need to hook the next functions having `data` into that.

This function will unlock the achievement if `goal` is reached by killing the special unit `id_special`. **You must hook it to StatisticsManager:killed(data)**

### CustomAchievement:isSpecialKilledWithWeapon(id_achievement, id_weapon, id_special, data)
Same as `isSpecialKilled` but with a specific weapon. **Compatible with custom weapons.**

> Quick reminder: `id_weapon` must be the unit name. For example, the AWP custom weapon ID here is `"awpgear"`, and not `"wpn_fps_snp_awpgear"`.

### CustomAchievement:isSpecialKilledOnMap(id_achievement, id_map, id_special, data)
Same as `isSpecialKilled` but must be on a specific map.

### CustomAchievement:isSpecialKilledOnDifficulty(id_achievement, id_diff, id_special, data)
Same as `isSpecialKilled` but must be on a specific difficulty.

### CustomAchievement:isSpecialKilledOnMapWithWeapon(id_achievement, id_map, id_weapon, id_special, data)
Combines `isSpecialKilledOnMap` and `isSpecialKilledWithWeapon`.

### CustomAchievement:isSpecialKilledOnMapAndDifficultyWithWeapon(id_achievement, id_map, id_diff, id_weapon, id_special, data)
Combines `isSpecialKilledOnMap`, `isSpecialKilledWithWeapon`, and `isSpecialKilledOnDifficulty`. 
