## ---NOTE---

The project being used here is the one created in the [step-by-step page](https://github.com/Theuntextured/mesh-auto-instancer-tool/wiki/Step-by-step) of this wiki, so if you are confused on some content, be sure to go back to that page!

## Saving the instances

By default, instances will be saved every 10 seconds starting from when the instance manager is constructed. This can be changed in the settings for the instance manager:

![image](https://user-images.githubusercontent.com/69459631/187779983-d3b1d406-ef95-42f7-8380-885798605ff6.png)

Just set it to what you need it to be, or to disable it, set it to -1. This will allow you to save when **you** need. (or to not save at all if you really wish...)

In order to save, you can call the SaveEvent function in the instance manager. For example, below is a custom timer for 60 seconds to save.

![image](https://user-images.githubusercontent.com/69459631/187780742-c69cffcc-5272-4e04-b1d4-ec53cbc9a618.png)

## Loading the instances

If you, for some reason, do not want the instances to be spawned when the manager is constructed, then you can disable LoadOnBeginPlay in the InstanceManager.

![image](https://user-images.githubusercontent.com/69459631/187781274-d90a0fbe-89c6-4b43-b727-0d4f935311df.png)

You will then be able to call it with the LoadSave function.

![image](https://user-images.githubusercontent.com/69459631/187781541-62b142f2-009d-410c-a37b-4698b2e979cc.png)

## Changing save name

In order to set a different save name than "Default" that will be used by the tool, head into the InstanceManager and override the function named GetSaveName.

![image](https://user-images.githubusercontent.com/69459631/187782143-f3e6a734-4547-497b-9381-9f41395b4980.png)

Here you can set the save name and player index in blueprint, an example is shown below:

![image](https://user-images.githubusercontent.com/69459631/187782473-2acc809d-3784-4f8b-92f4-50969c3a5c01.png)

## Save debug

You may have noticed the SaveDebug checkbox in the manager settings, this will simply print a string when the game saves. (Development only)

## Saved actors

The system will save and load any actor and instance that is set to instance mode "Actor," meaning that actors set to "MeshOnly" and "None" will not be saved by the system and will have to be saved in other ways.

The system will not only save instanced meshes but it will also save actors that are yet to be instanced (as long as they are set to "Actor" instance mode) but will be loaded as instances.