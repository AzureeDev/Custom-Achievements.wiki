You will have to define a folder in your mod to stock your .JSON files.
This is the first function to call before anything else.

```LUA
CustomAchievement:_set_json_directory("name_of_your_mod_folder")
```
The path is : **mods/Custom Achievements Addons/name_of_your_achievements_folder**

***

For example, with Assault States : 

```LUA
CustomAchievement:_set_json_directory("Assault States")
```
The path is : **mods/Custom Achievements Addons/Assault States/**