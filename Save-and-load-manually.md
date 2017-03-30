##  **You do not need to use these functions if you are using the base functions of this mod.**

There is the main functions to use the achievement data properly.

## CustomAchievement:Load(id_achievement)

This function will load the `id_achievement` json file and will get the data into `CustomAchievement.id_data.data`.
For example, `CustomAchievement.id_data.data["unlocked"]` will return `true` or `false`

## CustomAchievement:Save(id_achievement)

This function will save the content of `CustomAchievement.id_data.data` into the `id_achievement` json file.


***