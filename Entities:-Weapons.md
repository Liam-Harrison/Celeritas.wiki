# Entities: Weapons

Weapons are modules you can add to your ship that are able to damage enemies.  They may potentially have other functions, such as mining.

## Codebase

__Base:__

Logic: [Assets/Scripts/Game/Entities/WeaponEntity](https://github.com/Liam-Harrison/Celeritas/blob/main/Assets/Scripts/Game/Entities/WeaponEntity.cs)

Data: [Assets/Scripts/Scriptables/Data/WeaponData](https://github.com/Liam-Harrison/Celeritas/blob/main/Assets/Scripts/Scriptables/Data/WeaponData.cs)


__Implemented Entities:__

Data: [Assets/Gamedata/Weapons](https://github.com/Liam-Harrison/Celeritas/tree/main/Assets/GameData/Weapons)

Prefabs: [Assets/Prefabs/Weapons](https://github.com/Liam-Harrison/Celeritas/tree/main/Assets/Prefabs/Weapons)

## Generic

Weapons get their logic from the WeaponEntity script, and base their data file off the WeaponData file found in Scriptables.  _If you do not need to add new functionality, you do not need to edit these files,_ you only need to create and link a data file with a prefab.

### Generic: Weapon Data

These are the currently available options for weapon data.

![Autocanon weapon data](https://cdn.discordapp.com/attachments/362621360285155328/829337640842166332/autocanon_data.PNG)

__Common__

Title: [the name of the weapon]

Prefab: [the prefab of the weapon]

Size: [Small/Medium/Large]


__Projectile__

Projectile: [the projectile the weapon shoots; a ProjectileData file]


__RateOfFire__

Rate of Fire: [number of shots fired per second]


__Aiming__

Aims: [T/F - does this weapon automatically target your cursor?]

Ang Per Sec: [How quickly the weapon moves to point towards your cursor, in degrees/second]


__Charge__

Charge: [T/F - does this weapon charge when you hold the button down, rather than fire at a given rate?]

Max Charge: [how much energy can this weapon hold?]

[NB: charge time is taken from the rate of fire variable above]

### Generic: Weapon Entity Configuration

![WeaponEntity config](https://cdn.discordapp.com/attachments/362621360285155328/829337644843401226/WeaponEntityConfig.PNG)

__Weapon Entity (Script)__
Has Default Effects: [Y/N, check if the weapon has any particular effects by default, which will allow you to add the effect(s) and their base levels.]
Damage: [Possibly contact damage? There is some debate, and it may disappear.]
Projectile Spawn: [The point projectiles spawn from (as a Transform).  Generally will be a child of this object.] 



### How To Add New Weapon Logic

0. [Remember to read the style guide](https://github.com/Liam-Harrison/Celeritas/wiki/Programming-Conventions) if you haven't already!

1. Weapon logic is almost entirely coded in [WeaponEntity](https://github.com/Liam-Harrison/Celeritas/blob/main/Assets/Scripts/Game/Entities/WeaponEntity.cs). (There may be some small edits elsewhere, for example adding to the PlayerController.)

2. You can more or less add your logic how you would in any C# class (as long as you keep the programming conventions in mind).  However, some things to keep in mind...

3. __Set initial/default values in Initialize()__ This ensures that everything gets set correctly! Also it keeps things neat, so everyone knows where to find stuff if it needs to be tweaked.

4. __Add any checking logic to Update()__ Unless you really know what you're doing, this is the place to put things.

5. Checking bools in an if statement every update seems to be more efficient than coroutines when it comes to weapons - if you're not sure what you should be using, default to bools, but also Liam Harrison will know for sure which is better.

![Current WeaponEntity Update method (08/04/2021)](https://cdn.discordapp.com/attachments/362621360285155328/829690219686789170/WeaponEntity_update.PNG)

### How To Add New Data Fields

0. [Remember to read the style guide](https://github.com/Liam-Harrison/Celeritas/wiki/Programming-Conventions) if you haven't already!

1. Edit [the generic WeaponData script](https://github.com/Liam-Harrison/Celeritas/blob/main/Assets/Scripts/Scriptables/Data/WeaponData.cs), not any of the data files found in [Assets/Gamedata/Weapons](https://github.com/Liam-Harrison/Celeritas/tree/main/Assets/GameData/Weapons).  This ensures that all the weapons get your new fields!  Also that you don't break anything.  (Theoretically.)

2. You need to add two things - the variable itself, which holds the information, as well as a getter, which allows Unity to actually use the data.

3. An Example - Charge & MaxCharge

```csharp
[SerializeField, Title("Charge")] private bool charge;
[SerializeField, ShowIf(nameof(charge))] private float maxCharge;
```

![The config options for charge in Unity](https://cdn.discordapp.com/attachments/362621360285155328/829698636522848296/charge_config.PNG)

We use SerializeField rather than public variables, [as outlined in the style guide](https://github.com/Liam-Harrison/Celeritas/wiki/Programming-Conventions).  Title("Some Title") tells Unity to put a title above this variable in its config panel.  ShowIf(nameof(variablename)) tells Unity to only show this field if variablename is true (ie, the tickybox is checked).

This is all the code you need to have it show up in the config panel.  HOWEVER, there's absolutely no point in having data if you're not using it for anything, so you also need to let other scripts access the data.  (If you can see the fields in Unity but they don't seem to do anything, double-check this next bit is correct.  It may be the problem.)

```csharp
/// <summary>
/// Is this a charge weapon?
/// </summary>
public bool Charge { get => charge; }

/// <summary>
/// The maximum limit to charge to.
/// </summary>
public float MaxCharge { get => maxCharge; }
```

The `<summary>` tags are very useful magic that let intelliSense give you some information about what the variable actually does when you're coding in another file.  If you forget to do this bit all the other programmers will be some combination of sad, mad, and confused.  As you can see in the example, you don't need to write a lot!  No stress! Just write a tiny summary, you can do it!

If you haven't come across the syntax for the getters before, it's an [expression-bodied member](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/statements-expressions-operators/expression-bodied-members), which is basically just a way of writing boilerplate code in a shorter, easier-to-read format.

4. Once you save your edits, your new fields should be available on _all WeaponData objects_.  If you've added something that requires a value to be added, remember to do so for all weapons! (But try to structure things so you only need to edit in the case of non-default values, if possible.)

### How To Add A New Weapon

NB. This guide assumes you have already created any projectile and effect entities you will need.  It also assumes WeaponEntity and WeaponData have all required fields and logic.  If any of those things are missing you may not be successful in creating a new weapon.

#### 1. Create your weapon prefab - this is the bit with the art, if we have art available.

1. Create an empty, weapon_name

2. Add the weapon mesh as a child of the weapon_name empty, and name appropriately.

3. Add another empty for the projectile spawn point, Spawn, as a child of the weapon_name empty.

4. Add the [WeaponEntity script](https://github.com/Liam-Harrison/Celeritas/blob/main/Assets/Scripts/Game/Entities/WeaponEntity.cs) to the weapon_name entity, and fill out the configuration details (see above)

5. Save as a prefab into [Assets/Prefabs/Weapons/weapon_name](https://github.com/Liam-Harrison/Celeritas/tree/main/Assets/Prefabs/Weapons)

![Autocanon prefab](https://cdn.discordapp.com/attachments/362621360285155328/829337644143607868/autocanon_prefab.PNG)

#### 2. Create your weapon data

1. In [Assets/Gamedata/Weapons](https://github.com/Liam-Harrison/Celeritas/tree/main/Assets/GameData/Weapons), create a new WeaponData. (Right click, Create > Celeritas > New Weapon

2. Name your WeaponData file weapon_[weaponname] (eg. weapon_autocannon)

3. Fill in the weapon configuration details.

## Implemented

//TODO: add pages for all weapon types & link here

* [weapon_autocannon](https://github.com/Liam-Harrison/Celeritas/wiki/Weapons:-weapon_autocannon)
* [weapon_basic_charge](https://github.com/Liam-Harrison/Celeritas/wiki/Weapons:-weapon_basic_charge)
* [weapon_gun](https://github.com/Liam-Harrison/Celeritas/wiki/Weapons:-weapon_gun)
* [weapon_gun_tracking](https://github.com/Liam-Harrison/Celeritas/wiki/Weapons:-weapon_gun_tracking)