To implement Custom Achievements into your mod.txt : 

```JSON
"libraries" : [
  {
    "display_name" : "CustomAchievement",
    "identifier" : "CSTMACH",
    "optional" : "false"
  }
],
```

Nothing else needed. Up to you to change the `optional` value to `true` or `false`.

The global variable name is `CustomAchievements`.