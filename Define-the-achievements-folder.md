You will have to define a folder in your mod to stock your .JSON files.
This is the first function to call before anything else.

```LUA
CustomAchievement:_set_json_directory("name_of_your_mod_folder", "name_of_your_achievements_folder")
```
The path is : **mods/name_of_your_mod_folder/name_of_your_achievements_folder**

***

For example, with Assault States : 

```LUA
CustomAchievement:_set_json_directory("Assault States", "Achievements")
```
The path is : **mods/Assault States/Achievements**