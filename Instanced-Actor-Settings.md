## **NOTE**

The project being used here is the one created in the [step-by-step page](https://github.com/Theuntextured/mesh-auto-instancer-tool/wiki/Step-by-step) of this wiki, so if you are confused on some content, be sure to go back to that page!

## Instancer type

In the instanced actor settings, you will find a variable named InstanceType that can be set to "None," "Mesh Only" or "Actor."

![image](https://user-images.githubusercontent.com/69459631/187787177-399ae2e4-12c5-4045-9d01-236dd4e858d8.png)

These will define how the actor should be instanced.

### None

Quite self-explanatory: the actor will not be instanced.

### Mesh Only

Only the inherited static mesh will be instanced. This means that the actor will still be present in the level, but the static mesh will be replaced with an instance. This is useful if the actor has to maintain functionality for extended periods of time and cannot be reset. For example if it has an internal inventor, a machine processing items or a teleportation platform (has to detect a player on top). When attempting interaction, the instance will not be converted back to a static mesh.

### Actor

When instanced, the actor will be removed completely (destruction script will be ran) and replaced with an instance. When the instance requires interaction, the actor will therefore replace the instance, and therefore run the construction script. This is useful when the actor can reset to class defaults during game-play. (for example a rock will benefit from this setting since all rocks will be the same in functionality - excluding their transforms)

## Instancing the actor

By default, instanced actors will convert after 5 seconds of spawning. This can be changed in the Instancing Settings of the actor through the AutoConvertTimer value.

![image](https://user-images.githubusercontent.com/69459631/187789039-3574a528-ddfb-484d-be18-0c292b433758.png)

When set to 0 it will convert instantly and to disable automatic conversion, the value can be set to -1. This will allow you to call the instance function yourself. You can do this by calling the Instance Actor function in the instance manager, which can be accessed from the InstanceManager variable in every InstancedActor. Below is an example of an actor being instanced after 10 seconds.

![image](https://user-images.githubusercontent.com/69459631/187789795-6b51ca43-03f5-44b2-81f0-0ea8d699c899.png)

--NOTE--

Be aware that an actor should not be instanced twice, since this would cause a duplication of the mesh. (Will  only be possible if set in "MeshOnly.")
