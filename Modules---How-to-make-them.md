Note: to run the game now, you must click Celeritas > Load Main Menu Scenes first.

What is a System?
A system is something that modifies the way an entity behaves. It might give a ship extra health, a projectile extra damage, or in this case, pull enemy ships towards whatever entity its attached to:
![image](https://user-images.githubusercontent.com/19755210/118823152-1942a700-b8fc-11eb-89eb-9eb4319e9dac.png)

What is a Module?
A module is an in-game object. They are what you install onto your ship to get cool effects. They are what the player physically sees when they enter that neato build menu:
![image](https://user-images.githubusercontent.com/19755210/118823404-4ee79000-b8fc-11eb-8635-d3b1b6760a33.png)
In the image above, Modules are what's in the player's inventory and on the ship. When the player equips a Module to their ship, it will apply one or more Systems onto their ship, making cool things happen.


In other words, to create a Module, we need to create the logic for its behaviour. This is called a System. A module's effects can be caused by many modules, or just one.

## How to create a System

System c# code is contained in Scripts > Systems

![image](https://user-images.githubusercontent.com/19755210/118828581-bc95bb00-b900-11eb-9eef-a2d3391f4d8b.png)

Systems need to inherit from ModifierSystem. This means that they need to specify what types of entity the System will affect. For example, the GravityWell system affects Ships, while the RateOfFire System affects Weapons.

Systems should also have the following code at the top:
`[CreateAssetMenu(fileName = "Modifier Name", menuName = "Celeritas/Modifiers/Modifier Name")]`
This will let you create data for your System later.

Systems are event-based. For example, the RateOfFire System listens to two events: when it is added to the entity, and when it is removed. When it is added, it modifies the weapons stats such that its rate of fire is higher. When it is removed, it reverts that change.
The Gravity Well System listens for when the Ship entity is updated, and applies forces on all entities around it within a given radius, to pull or push them.

To allow your System to listen to an event, it must implement an interface. IEntityUpdated listens for when the Entity is updated, IEntityEffectAdded listens for when the effect is added, and so on and so forth.
You can see all of the interfaces available under Scriptables > Interfaces

![image](https://user-images.githubusercontent.com/19755210/118829976-f1564200-b901-11eb-89f3-e338c9e848d9.png)

You might notice that the structure for the event is like this:
`public void OnEntityUpdated(Entity entity, ushort level)`
'level' refers to the level of the Module that contains your System. The module should get stronger as it levels up.
Entity is the entity that the System is acting on. If your target is a ship, it'll be a ship (you'll need to cast it though, of course)

System code should be generalised. For example, the GravityWell.cs System logic allows for 2 different types of System data; one that causes enemy ships to be pulled towards the player, and one that causes enemy ships to be pushed away from the player. This is done by 


## How to put your System into a Module

System Data are stored in GameData>Systems:

![image](https://user-images.githubusercontent.com/19755210/118822813-d08aee00-b8fb-11eb-98bc-b75ac4ca25e4.png)

Ok, So now you've got your System all set up, how do you turn it into a Module the player can place on their ship?

Navigate to GameData>Modules
Right click. Create > Celeritas > New Module. You should create some data that looks like this:
![image](https://user-images.githubusercontent.com/19755210/118823857-abe34600-b8fc-11eb-8d42-c36a34bbf9de.png)

Awesome. Pick a name. We will be making a Gravity Geyser for this tutorial, but call it whatever your Module should be called. Give it a title and short description too.
If you click on the 'Icon' and 'Background' sections, you'll be able to pick a border and icon for your Module with some of the filler ones we currently have. Or you could use your own of course! (you need to hover over the square, and click the 'select' button that shows up)

Also, pick a prefab for your System by clicking the circle-with-dot under 'prefab'. If you're looking for something in the project, I like to click on 'assets' rather than 'scene', and search for 'module_'. For this tutorial, I'm just going to re-use the module_scrap prefab:
![image](https://user-images.githubusercontent.com/19755210/118825615-2bbde000-b8fe-11eb-853f-838d3de2d626.png)

Next, we want to add our System to the Module. Do that by clicking that little tick box, 'Has Default Ship Effects'. 
This should open up a little menu with a '+'. Click that too:

![image](https://user-images.githubusercontent.com/19755210/118824509-3fb51200-b8fd-11eb-99f0-c90f1a3416bd.png)

You should see a screen like the one below. Click the little circle-with-a-dot-in-it icon to choose the system data you've made:

![image](https://user-images.githubusercontent.com/19755210/118824763-725f0a80-b8fd-11eb-984d-0a8516c74ae9.png)

If you want to add multiple systems, just click the plus button again, and repeat the same steps.


Next, you can choose what shape you want your Module to be. Under Module Layout, click on the squares to toggle them on and off, to make whatever shape you want in the 3x3 grid. Here's what it should look like when it's done:

![image](https://user-images.githubusercontent.com/19755210/118825063-b6520f80-b8fd-11eb-9282-a844192a6479.png)


Now our system data is all good! But how do we test it?
Well as of (19/5), we are gonna put it straight into the player's inventory, so when you play the game you can test placing it, and then seeing what effect it has!

Navigate to Prefabs > Ships > Player Ships

![image](https://user-images.githubusercontent.com/19755210/118825817-5c057e80-b8fe-11eb-9438-6a8b0c92af24.png)

Click on the player_medium_ship.
Scroll down to its Inventory:

![image](https://user-images.githubusercontent.com/19755210/118826071-848d7880-b8fe-11eb-9d61-80ada8b290d9.png)

Hover your mouse over a free slot, and click on the 'select' button that appears.
Click on the Module that you've created to select it, and it'll be put into the player's inventory.

![image](https://user-images.githubusercontent.com/19755210/118826424-d46c3f80-b8fe-11eb-82c6-766ba589fd9b.png)

![image](https://user-images.githubusercontent.com/19755210/118826506-e3eb8880-b8fe-11eb-9821-aeb365a29db7.png)

Now all you need to do is save and run the game, and when you press tab to go into building mode, your module will appear for you to place and test!

![image](https://user-images.githubusercontent.com/19755210/118826872-3331b900-b8ff-11eb-8a34-e5df20c279ab.png)

