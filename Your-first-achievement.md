So you want to make an achievement, great! Lets get started.
## Step 1
[Install](https://github.com/dakkhuza/AchivementLoader#installing) the plugin from either [here](https://thunderstore.io/package/dakkhuza/AchievementLoader/) or [here](https://github.com/dakkhuza/AchivementLoader/releases) and add it as a reference in your plugins project.

## Step 2
Add a class inside your plugins class that inherits from base achievement, your code might look something like this
```C#
[BepInDependency("com.dakkhuza.plugins.achievementloader")]
[BepInPlugin("pluginnamethatviolatesnamescheme", "super cool", "999.999.999")]
public class SuperCoolPlugin: BaseUnityPlugin
{
   public class MyCoolAchievement : BaseAchievement {}
}
```
Currently this does nothing and because it's not registered and the console will yell at you, so lets do that next.

![Working on it.](http://dakkhuza.com/images/WIP_animated.gif)