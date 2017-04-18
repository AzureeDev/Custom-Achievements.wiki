Let's now get your achievement files. They have to be placed in **mods/Custom Achievements Addons** folder.

```JSON
{
   "id":"achievement_uniq_id",
   "name":"achievement_name",
   "desc":"achievement_desc",
   "rank":"bronze",
   "objective":"achievement_objective",
   "reward_type":"none",
   "reward_amount":0,
   "number":0,
   "goal":10,
   "displayed":false,
   "unlocked":false,
   "texture":"default",
   "hidden":false
}
```

***

### Note: Your achievement file must at least include all of these to avoid crashes.
`id` is a unique identifier for your achievement.

`name` is the localized string for the title of your achievement.

`desc` is the localized string for the description of your achievement.

`rank` is the achievement rank. Can be nothing, `bronze`, `silver`, `gold`, or `platinum`. See more [here](https://github.com/Nepgearsy/Custom-Achievements/wiki/Achievement-Ranks)

`objective` is the localized string for the objective description in the menu. It will appear in the game chat too when the achievement is unlocked.

`reward_type` is an optional option, if your achievements give rewards to the player. See more [here](https://github.com/Nepgearsy/Custom-Achievements/wiki/Rewards)

`reward_amount` is an optional option, to set the amount of cash, CCs, EXP...

`number` is an optional option for achievements which need to count things.

`goal` is an optional option, if `number` reach `goal`, the achievement unlocks. Setting this value to `0` will hide the counter under the objective text.

`displayed` is the boolean that turns into `true` when the player has been notified of the unlock of his achievement.

`unlocked` is the boolean that determine if the achievement is completed or not.

`texture` is the preview image name of your achievement. It will appear in the menu. `default` is the default image. Only the name of your image is needed here, **do not add the whole path!** To add a custom preview image, you have to add your own assets with BeardLib by creating your own folder in mod_overrides and then placing them into `guis/textures/mods/CustomAchievement/`.

`hidden` will determine if the achievements infos will be hidden to the player until he unlocks it.

***

You can add more custom parameters if you need them. Once you're done, save it as **your_achievement_id.json**.