This page will show you how to convert instances from a FoliageInstancedStaticMeshComponent to an interactable instanced actor.

## Setting up the manager

Since update V1.2.0 5.0, You will find a new variable in the BP_InstanceManager class. This is a map called FolaigeAcors:

![image](https://user-images.githubusercontent.com/69459631/188278366-b28b307b-f2e7-4bca-a8e3-d0fbfacf5a48.png)

This will map what mesh will be converted into what actor. So following from the [step-by-step page](https://github.com/Theuntextured/mesh-auto-instancer-tool/wiki/Step-by-step), where we created an actor using the cone mesh, we can set the map to be mapping from mesh Cone to FullInstance_Example class, as shown:

![image](https://user-images.githubusercontent.com/69459631/188278470-7b536c1d-83ad-4203-ada8-035f02e4f0ba.png)

## Setting up foliage

Now create a static mesh foliage, I will call mine InstanfcedStaticMeshFoliage_Example. Then set the mesh to what has been set in the map, in this case "cone" and set the component class to BP_ActorInstancingToolFoliageInstancedStaticMeshComponent. (Yes, very long name)

![image](https://user-images.githubusercontent.com/69459631/188278603-3d53eb87-5184-4215-804a-7f94121d11db.png)

If the material does not match what the actor has, don't panic. It will be converted automatically. Same with instance settings in the StaticMeshFoliage, they should be set in the actor, not here.

Now go into foliage mode, add the created foliage to selection and place it in the level.

![image](https://user-images.githubusercontent.com/69459631/188278832-da5bf8d4-9f5d-40ab-aa90-89fd23313275.png)

### --Notes--

* When editing foliage in the editor, in order to see the effects in game, you should delete the previous save using DeleteGameInSlot.
* Only actors with instance type "Actor" can be converted from foliage

Now you will be able to interact with foliage in your level.

![image](https://user-images.githubusercontent.com/69459631/188279272-066522e6-f872-4eb4-871f-c7d38667dffa.png)

