Let's now get your achievement files. They have to be placed in the folder you specified with `CustomAchievement:_set_json_directory`.

```JSON
{
   "id":"achievement_uniq_id",
   "name":"achievement_name",
   "desc":"achievement_desc",
   "number":0,
   "goal":10,
   "displayed":false,
   "unlocked":false,
   "texture":"texture_file"
}
```

***

`id` is a unique identifier for your achievement.

`name` is the localized string for the title of your achievement.

`desc` is the localized string for the description of your achievement.

`number` is an optional option for achievements which need to count things.

`goal` is an optional option, if `number` reach `goal`, the achievement unlocks.

`displayed` is the boolean that turns into `true` when the player has been notified of the unlock of his achievement.

`unlocked` is the boolean that determine if the achievement is completed or not.

`texture` is not implemented yet, it will be for a future achievement icon system.

You can add more custom parameters if you need them.

Once you're done, save it as **your_achievement_id.json**.