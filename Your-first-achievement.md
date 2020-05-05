So you want to make an achievement, great! Lets get started.
## Setup
[Install](https://github.com/dakkhuza/AchivementLoader#installing) the plugin from either [here](https://thunderstore.io/package/dakkhuza/AchievementLoader/) or [here](https://github.com/dakkhuza/AchivementLoader/releases) and add it as a reference in your project.

## Plugin Boilerplate
Add a class inside your plugins class that inherits from base achievement (If you're adding a lot of achievements, it may be a good idea to split them up into separate files), your code might look something like this
```C#
[BepInDependency("com.dakkhuza.plugins.achievementloader")]
[BepInPlugin("plugin.name.that.violates.name.scheme", "super cool", "999.999.999")]
public class SuperCoolPlugin: BaseUnityPlugin
{
   public class CoolAchievement : BaseAchievement {}
}
```
Currently this does nothing and because it's not registered and the console will yell at you, so lets do that next.

## Making it work
```C#
[BepInDependency("com.dakkhuza.plugins.achievementloader")]
[BepInPlugin("pluginnamethatviolatesnamescheme", "super cool", "999.999.999")]
public class SuperCoolPlugin: BaseUnityPlugin
{
   [RegisterAchievement()]
   public class CoolAchievement : BaseAchievement {}
}
```
Now your achievement will be picked up and added to the achievement catalog! However, it's still broken since it's missing some important data, lets go over what that data is.

The [RegisterAchievement] attribute requires two fields and has two optional fields, those are:
### Required
* **identifier**  
This is the unique identifier of this achievement. It's used to create the name and description token that this achievement uses from the language files as well as it's icon path. We'll talk about that later on. This string is completely arbitrary and can be anything you want but it's a good idea to keep it similar to your achievements class name (eg. If your class is "CoolAchievement" then the identifier would just be "Cool")
* **unlockableRewardIdentifier**
This is the unique identifier of the unlock this achievement grants when gained. The format this is in varies on what type of unlockable you want to grant but it typically comes in the format "type.name". For more info check out the "Unlockables and You" page.

### Optional
* **prerequisiteAchievementIdentifier**
This optional value specifics what achievement the user needs to have already to unlock this one, for example if you have an achievement that requires you play as huntress you would put "CompleteThreeStages" here.
* **serverTrackerType**
I haven't looked to much into this but this is the Type of the class that handles tracking this achievement in a server environment. Any achievement that needs networked info has to have this I believe but I'm still researching this.

Alright, now that we've gone over that, lets fill out our attribute.

```C#
[BepInDependency("com.dakkhuza.plugins.achievementloader")]
[BepInPlugin("pluginnamethatviolatesnamescheme", "super cool", "999.999.999")]
public class SuperCoolPlugin: BaseUnityPlugin
{
   [RegisterAchievement("Cool", "Cool.Unlock", null, null)]
   public class CoolAchievement : BaseAchievement {}
}
```

If you compile and launch the game right now, you'll see your new achievement in the logbook!

## Adding an Unlock
If you compiled to test that out you may have noticed the description of the achievement displays "ACHIEVEMENT HAS NO UNLOCKABLE DEFINED" instead of a name token. That's no good at all!

This is because the unlock we defined in the [RegisterAchievement] attribute, "Cool.Unlock", isn't in the unlock catalog. So lets fix that now by adding a [CustomUnlock] attribute.

```C#
using Dak.AchievementLoader.CustomAchievement;

[BepInDependency("com.dakkhuza.plugins.achievementloader")]
[BepInPlugin("pluginnamethatviolatesnamescheme", "super cool", "999.999.999")]
public class SuperCoolPlugin: BaseUnityPlugin
{
   [CustomUnlockable()]
   [RegisterAchievement("Cool", "Cool.Unlock", null, null)]
   public class CoolAchievement : BaseAchievement {}
}
```

The [CustomUnlockable] attribute also requires some data, so lets cover that now.

* **name**
The name of the unlockable, this should be the same as "unlockableRewardIdentifier" we gave our [RegisterAchievement] attribute in the last step.
* **nameToken**
I'm not fully sure what this does, in my testing so far I haven't been able to figure out what exactly it affects. I believe it might have something to do with how the text displays in multiplayer but in my single player testing changing it didn't seem to affect anything. Just in case, put the full language token to get the name of the achievement or it's unlockable here. (eg. ACHIEVEMENT_COOL_NAME)

Lets fill all that in now.

```C#
using Dak.AchievementLoader.CustomAchievement;

[BepInDependency("com.dakkhuza.plugins.achievementloader")]
[BepInPlugin("pluginnamethatviolatesnamescheme", "super cool", "999.999.999")]
public class SuperCoolPlugin: BaseUnityPlugin
{
   [CustomUnlockable("Cool.Unlock", "ACHIEVEMENT_COOL_NAME")]
   [RegisterAchievement("Cool", "Cool.Unlock", null, null)]
   public class CoolAchievement : BaseAchievement {}
}
```

## Granting
Great! Now we've got the boiler plate finished we can actually write the code that checks if the conditions for unlocking our achievement have been met! There's three main methods you need to know about when making an achievement.

* **OnInstall()**
This method is used to setup tracking for the achievement, use this to hook into any events you need to use to check if the unlock criteria has been met. 
* **OnUninstall()**
This method gets called when the achievement no longer needs to be tracked, use this to remove all the events you setup in OnInstall and any other cleanup you may have to do.
* **Grant()**
Call this method when your unlock criteria has been met, as this will give the user the achievement.

Lets make our cool achievement unlock when a run is started.

```C#
using Dak.AchievementLoader.CustomAchievement;

[BepInDependency("com.dakkhuza.plugins.achievementloader")]
[BepInPlugin("pluginnamethatviolatesnamescheme", "super cool", "999.999.999")]
public class SuperCoolPlugin: BaseUnityPlugin
{
   [CustomUnlockable("Cool.Unlock", "ACHIEVEMENT_COOL_NAME")]
   [RegisterAchievement("Cool", "Cool.Unlock", null, null)]
   public class CoolAchievement : BaseAchievement {
     public override void OnInstall() {
       base.OnInstall();
       Run.onRunStartGlobal += AutoGrant;
     }
     public override void OnUninstall() {
       base.OnUninstall();
       Run.onRunStartGlobal -= AutoGrant;
     }
     public void AutoGrant(Run run) {
       Grant();
     }
   }
}
```

If you start a run now the achievement should automatically be given to you!

## Tokens
All that's left to do is to add language tokens to the games files for "ACHIEVEMENT_NAME_NAME" and "ACHIEVEMENT_NAME_DESCRIPTION". I would recommend you use R2API's [AssetPlus](https://github.com/risk-of-thunder/R2API/wiki/AssetPlus) module for this since it makes it as easy as placing a .language file in your plugins folder. 

Though not recommend, adding the language tokens to the base games files will also work.

And that's all! You should now have a working achievement.

More guides on how to do specific unlocks (items, characters, etc) coming soon!

![Working on it.](http://dakkhuza.com/images/WIP_animated.gif)