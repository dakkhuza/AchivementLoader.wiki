AchievementLoader is a very basic RoR2 plugin that patches the way the game loads achievements (Referred to in game as "Challenges") so that other plugins can add custom achievements or even override the unlock conditions for vanilla achievements.

# Contents
AchievementLoader has two main components "Dak.AchievementLoader" which contains the core patching functions and "Dak.AchievementLoader.CustomAchievement" which contains the attributes used to mark a custom achievement.

## Dak.AchievementLoader.CustomAchievement
This namespace has three classes in it, used to create custom achievements
* CustomAchievementAttribute
* CustomUnlockable
* OverrideAchievement

### CustomAchievementAttribute
This is an abstract class that your mod can inherit that will allow it to load custom achievement icons using the AssetAPI from R2API.

[More Info](https://github.com/dakkhuza/AchivementLoader/wiki/Your-first-achievement)

### CustomUnlockable
This class is used to specify a custom unlockable, which is required to have the description load correctly in the logbook. This is also used to lock a item, character, skill, skin or artifact behind the achievement.

[More Info](https://github.com/dakkhuza/AchivementLoader/wiki/Unlockables-and-you)

### OverrideAchievement
This class is used to override a vanilla achievement with a custom one.

[More Info](https://github.com/dakkhuza/AchivementLoader/wiki/Overriding-vanilla-achievements)

## Dak.AchievementLoader
This namespace has three classes in it
* AchievementLoader
* PatchUnlockable
* PatchManager

### AchievementLoader
This class is responsible for running the patches and that's literally it lmao. [It's two lines](https://github.com/dakkhuza/AchivementLoader/blob/01df7911841fa9edfb4019e57ca1f389a352cf66/AchivementLoader/AchievementLoader.cs#L20).

### PatchUnlockable
This class is responsible for finding all [CustomUnlockable] attributes, building and adding them to the UnlockableCatalog.

### PatchManager
This class patches the "CollectAchievementDefs" method and makes it search all loaded assemblies for classes inheriting from BaseAchievement, then build and adds them to the AchievementList

![Working on it.](http://dakkhuza.com/images/WIP_animated.gif)