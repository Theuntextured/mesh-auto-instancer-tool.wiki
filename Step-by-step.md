# Creating the project setting up the tool
This page will show you the basic steps to set up the tool in a new or existing Unreal Engine 5 project.

## NOTE

Blueprint classes now have BP_ as a prefix, so any name of actor type in this documentation will have BP_ as a prefix in the files. (eg. InstanceManager becomes BP_InstanceManager)

## Adding the tool to the project

To start, I will use the First Person Template project.

![image](https://user-images.githubusercontent.com/69459631/186724324-1b79e2fe-0fc8-4830-8564-c3d113e66884.png)

Once it has been created, create a project from the ActorInstancerTool template project and to add the tool to the project migrate the folder named MeshAutoInstancer (located inside the ActorAutoInstancerTool folder) to your project.
Now you are ready to start creating the assets!

## Creating an isntance manager

To start Create an actor of class InstanceManager to handle the instancing.

![image](https://user-images.githubusercontent.com/69459631/186726577-ba4e94db-3e30-4f7d-b05e-d8915b1f8677.png)


![image](https://user-images.githubusercontent.com/69459631/186726688-49019695-6819-4e0f-8822-1be52a0f022a.png)

Edit it and in the class defaults, find the variable group named "Settings" and adjust them to your likings.
MaxInstancesPerInstancer indicates the maximum amount of instances that a single instanced static mesh can have. Having it too low will reduce the benefit of this tool while having it too high will increase lag when adding new actors to an already numerous amount. Default = 1000

![image](https://user-images.githubusercontent.com/69459631/187491838-10bcf2ac-dc9a-4eee-a25a-74f48942b960.png)


Load on Begin Play will allow the manager to load instances from the disc as soon as the level loads.
Auto Save Delay is the time between each auto save in seconds. Set it to -1 to disable it.
Save debug will print to screen information about saving and loading (dev only).

Now place the manager anywhere in the level to use it.

## Creating an instanced actor

You can now create (or use) an actor, I will call the first one FullInstance_Example

![image](https://user-images.githubusercontent.com/69459631/186728121-20ae6298-e889-4ca0-aa68-03673f5de473.png)

Edit it and in the class settings, set the parent class to InstancedActor.

![image](https://user-images.githubusercontent.com/69459631/186728487-2f37d494-12c2-4457-b9b4-13f4d2fb35c4.png)

Set the static mesh, material and location to your need. This will be the mesh that will be instanced.

![image](https://user-images.githubusercontent.com/69459631/186728758-3f5e3329-05a1-429a-9108-951ddfa3d5bc.png)

### Material

Remember that the material has to be set to "Used with Instanced Static Meshes" in its settings, as shown: 

![image](https://user-images.githubusercontent.com/69459631/186732490-f5eb891e-a6cd-4863-982a-7f4655e1649b.png)

In the class defaults, find the instancing settings and adjust them as you wish.

![image](https://user-images.githubusercontent.com/69459631/186729102-d6cb9fe0-579d-4823-a44e-52d7d590d955.png)

As of the instance type, mesh only will keep the actor in the level but it will only hide the static mesh to replace it with an instanced static mesh. The actor type will remove the actor completely and replace it with an instance. Mesh only may result useful if the actor should have functionality **while** it is in its instanced form, otherwise, actor type will be more efficient.
Note: Only actors that fully instance will be saved automatically by the plugin.

## Interacting with the actor

To add functionality to the actor, you can override the Interact function.

![image](https://user-images.githubusercontent.com/69459631/186729565-d0d69aea-6631-48ab-9292-9c3f21efecd3.png)

When implementing functionality, call the parent function for events:
* BeginPlay
* Destroyed
* PointDamage

For this example, the only functionality I have implemented is a print string.

![image](https://user-images.githubusercontent.com/69459631/186730118-3daa50e3-fe2a-4812-a1f5-ef3d07cde013.png)


To interact with the actor, apply point damage to it with damage type Damage_Interact. To remove it, you use damage type Damage_Destroy. I did this using a line trace in the player character.

![image](https://user-images.githubusercontent.com/69459631/186731693-58af17d4-1807-40ca-83d0-11ce6346cc3b.png)

I have also implemented a fucntion that places the actor in the world, as shown:

![image](https://user-images.githubusercontent.com/69459631/186731946-e835971b-e275-4207-8ac3-458a4e68bd69.png)

THe actor is now ready to be used, and it will work as expected in game:

![image](https://user-images.githubusercontent.com/69459631/186733233-458954e1-7200-4872-bcdd-c5f50ca00a5e.png)

To learn more, browse the other pages in the documentation.