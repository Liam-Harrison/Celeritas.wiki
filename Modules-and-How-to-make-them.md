###### See also: [Modules](Modules), [Module tooltips](Module-tooltips)

- [Introduction](#introduction)
  - [What is a System?](#what-is-a-system)
  - [What is a Module?](#what-is-a-module)
- [How to create a System](#how-to-create-a-system)
  - [Creating the code for your System](#creating-the-code-for-your-system)
  - [Creating the data for your System](#creating-the-data-for-your-system)
- [How to put your System Data into a Module](#how-to-put-your-system-data-into-a-module)
- [How to create your Module Prefab](#how-to-create-your-module-prefab)

---

## Introduction

Note: to run the game now, you must click Celeritas > Load Main Menu Scenes first.

There will be three sections in this document:

- creating code for your Modifier System
- creating data for your Modifier System
- creating a Module that contains your Modifier System Data
- creating a Prefab (premade entity) object for your Module

### What is a System?

A system is something that modifies the way an entity behaves. It might give a ship extra health, a projectile extra damage, or in this case, pull enemy ships towards whatever entity its attached to:

![image](https://user-images.githubusercontent.com/19755210/118823152-1942a700-b8fc-11eb-89eb-9eb4319e9dac.png)

The full name for a System is 'Modifier System'. Effects are made up of Modifier Systems.

### What is a Module?

A module is an in-game object. They are what you install onto your ship to get cool effects. They are what the player physically sees when they enter that neato build menu:

![image](https://user-images.githubusercontent.com/19755210/118823404-4ee79000-b8fc-11eb-8635-d3b1b6760a33.png)

In the image above, Modules are what's in the player's inventory and on the ship. When the player equips a Module to their ship, it will apply one or more Systems onto their ship, making cool things happen.

In other words, to create a Module, we need to create the logic for its behaviour. This is called a System. A module's effects can be caused by many modules, or just one.

***

## How to create a System

### Creating the code for your System

System c# code is contained in Scripts > Scriptables > Systems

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

Note, you'll be making Data for your system. This means you'll probably want to make a few variations of it. For example, if the Force Multiplier of the Gravity Well is positive, it will pull enemies towards the player, whereas if it is negative, it will push them away -- this forms two different modules, the gravity well, and the gravity geyser.

So you should be making some of the variables of your System [SerializeField] s.
To summarise all of this, here is a simple example of some system code:

`
[CreateAssetMenu(fileName = "New Weapon Rate Of Fire Modifier", menuName = "Celeritas/Modifiers/Weapon Rate Of Fire")]
public class WeaponRateOfFire : ModifierSystem, IEntityEffectAdded, IEntityEffectRemoved
{
    [SerializeField, Title("Rate Of Fire Percentage (0.5 would add 50%)")]
    private float percentage;

    [SerializeField, Title("Extra Percentage to add per level")]
    private float percentageExtraPerLevel;
    public override bool Stacks => false;
    
    public override SystemTargets Targets => SystemTargets.Weapon;
    
    public void OnEntityEffectAdded(Entity entity, ushort level)
    {
        WeaponEntity weapon = (WeaponEntity)entity;
        float totalPercent = percentage + (level * percentageExtraPerLevel);
        float amountToAdd = totalPercent * weapon.RateOfFire;
        weapon.RateOfFire += (uint)(amountToAdd);
    }
    
    public void OnEntityEffectRemoved(Entity entity, ushort level)
    {
        WeaponEntity weapon = (WeaponEntity)entity;
        float totalPercent = percentage + (level * percentageExtraPerLevel);
        float amountToSubtract = totalPercent * weapon.RateOfFire;
        weapon.RateOfFire -= (uint)(amountToSubtract);
    }

}`

### Creating the data for your System

System Data is stored under GameData>Systems

![image](https://user-images.githubusercontent.com/19755210/118831222-f1a30d00-b902-11eb-9851-84d5f3a32c36.png)

Because of the CreateAssetFileMenu code you put into your system, it's relatively easy to make data for it. Simply: 

right click > Celeritas > Modifiers > -whatever name you gave your modifier-

Then modify its properties as you see fit.

![image](https://user-images.githubusercontent.com/19755210/118831610-3fb81080-b903-11eb-8416-5525e84ebcc0.png)

***

## How to put your System Data into a Module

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

Next, we want to add our System to the Module. Do that by clicking the ticky box that corresponds to the type of target your system has. So if your system targets weapons, tick the 'has weapon effects' box, if it targets ships, tick the 'has ship effects' box, and so on. 
This should open up a little menu with a '+'. Click that too:
(Note that the screenshot below is from an older version of the code, which is why it says 'has default ship effects' instead. The rest is the same!)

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

## How to create your Module Prefab

The last thing we need to do is set up a prefab for your module. Here are the steps:

1. right click anywhere in your hierarchy, and click >Create Empty. Call it whatever you are planning on calling your module.
2. Navigate to Assets/Prefabs/Modules. Drag your new, empty game object into that folder. It should turn blue in the hierarchy view.

![image](https://user-images.githubusercontent.com/19755210/119312555-dbf06780-bcb5-11eb-8886-42df0c6533c5.png)

3. Delete the hierarchy object. Double click the object you just copied into Prefabs/Modules.
4. Add 2 components to this object via the 'Add Component' Button. Search 'module' to make them both appear: we want to add 'Module Entity' and 'Module Builder'.

![image](https://user-images.githubusercontent.com/19755210/119312784-2671e400-bcb6-11eb-9b1e-78a51cc910a6.png)

5. Choose what type of effects your module will have under Module Entity > 'Has Ship/Ship Weapon/Ship Projectile Effects' tick boxes. Expand the menu that appears with '+', and then click the little circle button to choose the effect collection (s) you want associated with your module.

![image](https://user-images.githubusercontent.com/19755210/119313017-633ddb00-bcb6-11eb-8b5f-4b55797c82b9.png)

6. In Module Builder, setup the floor prefab by clicking the little circle with a dot in it, clicking the 'assets' tab and searching 'module'. Click on 'module_floor'. Also, by using the little circle-with-dot under the 'Module' menu, choose the Module Data for your module.

![image](https://user-images.githubusercontent.com/19755210/119313297-badc4680-bcb6-11eb-89df-18f4bf2b1a63.png)

7. Once this has all been completed, click 'Generate Floors'. If it throws you an error, try double-clicking on your object to re-open it and clicking the 'Generate Floors' Button again. Once you have done this, you should see that a FloorGroup object has been created inside your prefab's hierarchy:

![image](https://user-images.githubusercontent.com/19755210/119313575-0d1d6780-bcb7-11eb-9d33-9b902cda0ec0.png)

This structure is based off the layout you set up in your Module Data (GameData/Modules). If you want to change the structure and re-generate it, the Generate Floors button will create a second FloorGroup, so be sure to remember to delete your old one.

8. Now, reference your generated prefab inside your Module Data (Assets/GameData/Modules). Click the circle-with-a-dot under the Prefab title, navigate to the assets tab, and search & select the name of the prefab you just created.

![image](https://user-images.githubusercontent.com/19755210/119313932-7309ef00-bcb7-11eb-916d-a6dd0be65220.png)

9. Test our your new Module!

Note: If you open your Module Prefab (Assets/Prefabs/Modules), you can add extra objects to it, that will appear when the player places those modules onto their ship. For example, you can add cubes by right clicking > 3D Object > Cube. 

![image](https://user-images.githubusercontent.com/19755210/119314832-88334d80-bcb8-11eb-89f2-9b5b53a20a73.png)