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

![Autocanon weapon data](https://cdn.discordapp.com/attachments/362621360285155328/829337640842166332/autocanon_data.PNG)

### Generic: Weapon Entity Configuration

__Weapon Entity (Script)__
Has Default Effects: [Y/N, check if the weapon has any particular effects by default, which will allow you to add the effect(s) and their base levels.]
Damage: [The base damage level for this weapon, before any effects are applied)
Projectile Spawn: [The point projectiles spawn from (as a Transform).  Generally will be a child of this object.] 

![WeaponEntity config](https://cdn.discordapp.com/attachments/362621360285155328/829337644843401226/WeaponEntityConfig.PNG)

### How To Add New Weapon Logic

//TODO: add guide

### How To Add New Data Fields

//TODO: add guide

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

* weapon_autocannon
* weapon_basic_charge
* weapon_gun
* weapon_gun_tracking