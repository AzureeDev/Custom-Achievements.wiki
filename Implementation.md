To implement Custom Achievements, add this into your mod.txt : 

```JSON
"libraries" : [
  {
     "display_name" : "Custom Achievements API",
     "identifier" : "CSTMACH",
     "optional" : "true"
  }
],
```

Nothing else needed. Up to you to change the `optional` value to `true` or `false`.

The global variable name is `CustomAchievements`.