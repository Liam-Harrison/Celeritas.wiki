## This feature is currently on hold, and will likely not be implemented in time for PAX. The page will remain in the case that we decide to implement a smaller sub-section of the feature.

# How does the Space Station work?
The space station acts as home base for players and as a source of long-term progression. The space station is also the centre of the narrative loop, it is this station that allows the player to survive having their ship destroyed, to deploy ever larger ships to complete their missions and to have the support they need to complete their runs.

There are three primary features of the space station: Station Modules, The Station Shop and the Station Tier. Each of these three features contains their own progression path and rewards.
Whilst the station does provide many upgrades that will assist a player during their run, care should be taken to not allow this upgrades to ‘out-shine’ the player. These upgrades exist to assist them, not replace them.
## What is *not* affected by the Space Station?


## Systems not customized by the Space Station include:

* Pretty much nothing. All systems are impacted in some way by this system. If a system is completely untouched by space station upgrades, new upgrades should be added to allow for that.

# Station Modules
## What is a ‘station module’?
A station module acts much like a ship module in that it is a distinct structure that provides an effect when built. Whilst ship modules upgrade your ship, station modules upgrade your runs. Station modules will tend to be immediately less impactful than a ship module, but are with you at the start of every one of your runs. These are the primary form of non-personal power in the game.

The number of modules that may fit in the station increases with each tier (See below), it is currently assumed that apex of progression in the game will allow the player to have every station module installed simultaneously.

Station modules tend to have two modes, an ‘military’ footing and a ‘economic’ footing. Military footing station modules provide a direct in-run benefit that will assist you in-combat. Whilst a economic footing module will provide some kind of benefit that assists you between runs.
Examples of a station module (How many do we want? 12? [4 per station tier])

### Auto-fleet fabricator
**Description:** This module produces a large number of weak vessels that can either defend the station in combat or attempt to collect asteroids during combat.

**Military footing:** A small number of ships spawn at the start of each wave, they patrol around the station and attack enemies that approach them, attack them, or attack the station.

**Economic footing:** A small number of ships spawn at the start of each wave and attempt to harvest rare metal from the nearest asteroids to the station. Tend to die if not well protected.

**Upgrade Bonus:** Increase the number and power of ships spawned

**Potential Implementation Issues:** High potential to render the player redundant if tuned to be too powerful. May require art, but can easily use recoloured versions of basic player hulls.

### Defence Matrix
**Description:** This module can project a shield around the station that reduces damage taken by you and other allied ships in range by a small amount. Alternatively, the shields can be reconfigured to contain escaping asteroid debris that would typically escape into space during the refining process, increasing your rare metals yield.

**Military footing:** Projects a shield around the station that reduces damage taken by #% for allied ships.

**Economic footing:** Increases rare metal income by #%

**Upgrade Bonus:** 10%->15%->20%->25%->30%

**Potential Implementation Issues:** Art for the shield might be hard to make look good? The economic one is as simple as multiplying a number at the end of a run, would be cool to have art for it, but that’s out of scope for now.

### Gravity Defence Cannons
**Description:** This module adds a number of cannons to the space station that occasionally fire blasts of force, knocking away enemy projectiles and ships. Alternatively, the cannons can be reconfigured to very slowly pull asteroids towards the station, this effect is global, but very weak.

**Military footing:** Fires a gravity cannon every 10 seconds at in a 25 degree cone that will knock as many enemies as possible back a short distance.

**Economic footing:** Pulls asteroids towards the station VERY slowly, making it easier for the player or auto-fleets to bring them back the rest of the way.

**Upgrade Bonus:** Military: 10/9/8/7/5 seconds, 25/30/35/40/50 degree cone. Both: Each upgrade increases momentum applied slightly.

**Potential Implementation Issues:** Might be computationally expensive for the grav cannon to calculate the perfect cone placement each time? Could just divide it into pizza slices and have it choose the best slice. Have to be careful about economic footing not completely trivialising the asteroid mechanic.

### Name
**Description:** This module...

**Military footing:** ...

**Economic footing:** ...

**Upgrade Bonus:** ...

**Potential Implementation Issues:** …

![Space station in build mode vs combat](https://cdn.discordapp.com/attachments/819755549993336874/827068440950865951/unknown.png)

# Station Tiers
## What is a station tier?
As the player progresses through the story and makes it steadily further and further into their runs, it will eventually become clear that they are going to require more firepower than their station can currently output. To improve this situation the player will need to complete a narrative goal to upgrade the ‘tier’ of their station. This will unlock additional station module slots and unlock the next tier of ship hulls for them. Additionally this will somewhat increase the base stats of the station itself, allowing it to take more of a beating before the player loses a run.
## What does each station tier allow?

### Tier 1
Description: A basic trading station. Has probably seen better times and could definitely use an extra roomba or two.

* Max Hull Size: Corvette
* Number of station module slots: 4
* In-run health: 1000 

### Tier 2
Description: With some upgrades, WD40 and aesthetic improvements, now we’re starting to look like a real military operation. 

* Max Hull Size: Destroyer
* Number of station module slots: 8
* In-run health: 1500 

### Tier 3
Description: The station now rivals the great battle forts that once guarded the core-worlds, if we can’t fight off the infection with this then that doesn’t bode well for humanity at large...

* Max Hull Size: Battleship
* Number of station module slots: 12
* In-run health: 2500 

# Station Shops
## What are the station shops?
The station shops allow the player to purchase a variety of items with their rare metal between runs. There are three shops that each have their own unique inventory that will be randomly determined after each run. As the player upgrades their station tiers, the shops will offer a larger variety of items each run, with the potential to offer rarer items.
## What does each shop provide?
### Module Blueprint shop
Description: This shop allows the player to purchase the blueprints for ‘custom modules’, unlocking them to be equipped for the start of their next run.

Typical inventory: 3 (If possible) custom modules, sold for a moderate price.
Inventory when no items left in pool: If less than 3 custom modules are available for purchase, the shop will sell a number of cheap ‘module kits’ equal to the amount their inventory is short by. The module kits allow the player to build the corresponding module for free during their next run.
They can also potentially sell 1 boss module component for a moderate price, allowing the player to construct a boss module from the start of their run.

### Weapon fabricator
Description: This store sells the weapons that can be equipped to your ship at the start of a run.

Typical inventory: 3 (If possible) weapons, sold for an expensive price.
Inventory when no items left in pool: Sells 3 moderately priced and randomly chosen ‘weapon accessories’ that increase the base stats of a corresponding weapon by a small amount in the next run.

### Shipwright
Description: Sells the ship hulls that the player can choose at the start of a run.

Typical inventory: 1 ship hull, sold for a very expensive price.
Inventory when no items left in pool: Sells an random experimental spec ship hull, for an expensive price, that increases the base stats of that ship hull on the next run it is chosen.
