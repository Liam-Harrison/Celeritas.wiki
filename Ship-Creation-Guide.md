This is a guide to creating new ships, both player and enemy. If you're looking for something else about ships, [try looking at the ship page](Ships).  If you're looking for how to create something else, try looking in The Machinery section of the sidebar.

***

## Introduction

All ships consist of:

* A ShipData file
* A prefab, which _must_ contain an Entity script.

There are a few differences between player and enemy ships.

|          | Player ships     | Enemy ships   |
| -------- | ---------------- | ------------- |
| Entity   | PlayerShipEntity | ShipEntity    |
| Requires | HullData         | An AI Script* |

\* At the moment the script assignment is less than optimal.  This doc should be updated once it's fixed!

## ShipData Files

While player and enemy ships are kept in different places, they're the same type of data files!

Player ships: GameData/Player Ships  
Enemy ships: GameData/Ships

To create a new ShipData file, right click, and select __Create > Celeritas > New Ship__ from the popup menu.  
![image of the popup menu](images/walkthroughs/shipData_createNew.png)

### ShipData - data required

__NB: All numbers currently in game are entirely made up and will need playtesting before we know what's even vaguely reasonable.__

![image of the popup menu](images/walkthroughs/shipData_sidebar.png)

#### Entity Settings

__Title:__ The ship name.
__Prefab:__ The ship prefab! Will be talked about in detail below.
__Capacity Hint:__ This helps the backend know how much memory it will need for this kind of thing.  If it's a player ship, it will be 1, since there will always only be one player ship on screen.  May need to be adjusted for enemy ships, testing pending.

#### Chunking

As far as this programmer is aware, not needed for ships.

#### Ship

__Movement Settings:__

>__Rotation__
>
>Torque Per Sec: How quickly the ship turns.  
>Rotation Curve: Affects how the ship turns. Can be edited, though all have been set to the nicely curved preset as of this writing.  
>Angular Drag  
>Rotation Maximum: The most a ship can turn in one movement.  
>Aim Deadzone  
>
>__Translation__
>
>Force Per Sec: How fast the ship can go.  
>Mass: How 'heavy' the ship is.  

__Rarity:__ Presently unused, can be ignored.  
__Ship Class:__ Corvette (small), Destroyer (medium), Dreadnought (large). (Dreadnought currently reads 'Battleship' in Unity. Needs fixing!)  
__Icon:__ Depreciated, ignore.  
__Description:__ Text description of the ship! For player ships, this text will be shown in the ship select screen.

#### Ship Start Settings

As described.

## Prefabs

### Prefab structure

![Dotterel player ship prefab parts](images/walkthroughs/shipData_prefab_parts.png)

From top to bottom:

![Dotterel parent empty](images/walkthroughs/shipData_dotterel_1.png)

#### 1. An empty, named according to the ship naming conventions.

- Transform has the same value for x, y, and z for all three fields, Position: 0, Rotation: 0, Scale: 1.
- Rigidbody 2D attached
- PlayerShipEntity or ShipEntity attached.

![Dotterel mesh (parent)](images/walkthroughs/shipData_dotterel_2.png)

#### 2. Mesh.

- Position should be 0, 0, 0.
- Rotation and Scale may need to be edited.
- May be composed of several parts in an empty.
- If lights/cameras/etc have been accidentally included, delete them.

![Dotterel collider](images/walkthroughs/shipData_dotterel_3.png)

#### 3. Collider

- An empty with an Edge Collider 2D attached.
- Yes you do have to create the edge collider points manually.

![Dotterel weapon](images/walkthroughs/shipData_dotterel_4.png)

#### 4. Weapon(s)

- As many weapons as the ship needs (see the [Hulls page](Hulls) for relevant data).
- If the ship model doesn't have somewhere obvious to put them, just try and start with somewhere not-stupid.  You can move them later!
- These are empties with the Module script attached, Is Weapon ticked, and a weapon set as a default module.
- You can create these from scratch if needed, but there's also a prefab in Assets > Prefabs > Ships

![Dotterel HullGen](images/walkthroughs/shipData_dotterel_5.png)

#### 5. PLAYER SHIPS ONLY: Hull Generator

- An empty with the Hull Manager script added.
- Remember to add the ship you're working on - ie, the empty with the Entity script - to the Player Ship Entity.
- You'll need to select the relevant Hull Data file to the Hull Data field.  If you don't know how [try the Hull Data Creation Guide](Hull-Data-Creation-Guide).
- This particular programmer doesn't know enough to know exactly what the other Hull Manager fields need, but if you copy the ones in the picture below, or use the prefab in Assets > Prefabs > Ships, it should work.
- Transform > Position - the hull outline should fit the mesh snugly where possible.  This involves __resizing the mesh__, but leaving it at 0,0,0, and __repositioning the Hull Gen__.
- The Z value should be -4, as the hull will be floating above the ship when used in game.

![Dotterel engine](images/walkthroughs/shipData_dotterel_6.png)

#### 6. Engines

- As many engines as the ship needs.  This will depend on the model.
- Engine prefabs can be found in Assets > Prefabs > Particles
- If you click on the engine_particles part, you should get a preview of the animation, which will help with placement.
- However move the __top level engine empty__ - this means that if the particle systems are changed in the future, they can be swapped out without needing to reposition things.

__NB:__ Weapons and Engine prefabs have (1) at the end of their names _for a reason_.  It means that if you duplicate them (if you need more than one), Unity will auto-increment the number in the end parenthesis.  This may seem frivolous, but when it comes to ships with many instances of things, it makes setting up the ShipEntity data _much easier_.

For example, the weapons on the Dromaius:  
![Dromaius > ShipEntity > Modules](images/walkthroughs/shipData_dromaiusWeaponModules.png)

Unfortunately, as they're children, the engine_particles and internal_engine_particles don't automatically update their (1), so you have to do that manually. But it's just as important, if not moreso, particularly when you come to ships with large numbers of engines like the Takahe:  
![Takahe > ShipEntity > Engine Effects](images/walkthroughs/shipData_takaheEngineParticles.png)

It's much easier to take the time to rename things than to have multiple particle systems named the same and make sure you've got them all in! Please don't skip this step, for your own sanity!

### Entity Files

As mentioned above, for player ships use PlayerShipEntity, and for enemy ships use ShipEntity.

![Dotterel > PlayerShipEntity](images/walkthroughs/shipData_dotterel_playerShipEntity.png) ![Dotterel > ShipEntity](images/walkthroughs/shipData_dotterel_enemy_ShipEntity.png)

#### Common Fields

##### Modules

Any modules the ship has by default.  For player ships, this is likely just the weapons! Enemy ships may have more.

##### Settings

You can leave this one alone, it's for runtime!

##### Loot Config

For player ships, ignore this.

For enemy ships, you may need to modify the gain.  Current testing settings are 1/5/15 (S/M/L), but this is subject to change!

Additionally, if it's a boss, click Is Boss and change the Drop Type to Boss

##### Effects

Put all the engine_partcles and internal_engine_particles particle systems under Engine Effects.  These are the two effects that change depending on the ship's movement!  You shouldn't add Ember_engine_particles, as those are supposed to be active at all times.

#### Player Ship Only Fields

##### Camera

There should be no need to edit this, but it's there if you do need to.

##### Inventory

Currently, all ships have the same size inventory, so this shouldn't need editing.  However, if that changes, you'd edit it here.

You do not need to put anything into the inventory.  While the test ship does have an inventory will modules in it, those are strictly for testing purposes!

##### Hull

Add your HullGen here! It shows all the hull manager data here too,  it's pretty cool, but mainly this is just so the ship can actually find the hull stuff.