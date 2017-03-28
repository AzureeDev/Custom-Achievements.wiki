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