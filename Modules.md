### This page contains documentation on a system that is a significant work in progress. Please make sure to discuss with other team members prior to implementing these features.

# How do modules work?
Modules are powerful upgrades to your ship that can be placed tetris-style into module slots on your ship. They range in size from 1x1 (Basic Modules) to 1x2 (Custom Modules) and finally 1x4 or 2x2 (Boss Modules). Modules can be unlocked in a variety of ways, with basic modules starting unlocked and can be purchased with scrap at any time, custom modules being unlocked between rounds at the space station shop and boss modules randomly dropping from bosses. Will some of the Modules with more “blocks” sometimes be oddly shaped? Like the 2x2 with 4 blocks total, would that ever be an L shape, or would it always be square? Perhaps examine this in terms of whether it’s an extra challenge, or just plain frustrating - you already have to be careful in what you choose in case you max out your space quickly, does this need to be there?

AidenM - Suggestion* L shapes or peculiar shaped modules could be called “Warped Module” or “Infected Module”, which may be “challenge” modules which change the game play drastically on the run with positive and negative effects, similar to blue items in risk of rain, or cursed items in synthetic. Love this idea!
# What is *not* a module?
Any character progression that you choose at the start of the run, before starting, is not a ‘ship module’. These things include:
* Ship Weapons (Chosen before launch?)Could perhaps be the first option, like as you’re escaping, you’re told you can only grab one weapon before leaving, and that choice is the weapon you begin with?
* Ship Hull (Chosen before launch) (What does Hull mean here? Space/size of the ship and how many modules it can take?)
* Space Station Upgrades (Totally different progression system)
* Perhaps some unique ship ability chosen at the start of the run? (If dev-time allows)
# Basic Modules
## What is a ‘basic module’?
A basic module is typically one that provides an incremental change to your ship. This is not to say that they are not powerful, in fact many of them will be somewhat required to perform well. For this reason these modules are always available and consume minimal amounts of the resource that limits your build options (Module space).
If you think to yourself ‘this module would be useful for almost any ship build’, then that module probably belongs here.
## Examples of a basic module
* Weapon damage
* Ship speed/acceleration
* Weapon projectile count
* Ship Hull Strength
* Deflective plating (Reduces damage by a %)
* Ship Shield Strength
* Ship Repair Speed
* Ship Blink
* Projectile Fire Rate

# Custom Modules
## What is a ‘custom module’?
A custom module is a module that you can bring a limited number of to a mission. For example, before starting a run, you may bring a set of 6 custom modules with you that you have the option to build during that run. These are the modules that are fairly niche, those upgrades that are not generally applicable (and therefore don’t work as basic modules) and have a decent potential to not work for a particular ship build (And therefore will be a disappointment to see as a random boss-drop).

## Examples of a custom module
* Mine converter (Your ship stops firing projectiles, and instead drops mines that detonate when enemy ships approach, firing a few bonus projectiles and doing a bit more damage.)
* Knockback
* Collateral damage (Increased weapon damage, but your projectile harm allies)
* Lock on
* Gravity Well (Pulls enemy ships close to you)
* Space/time Folder (Enables screen wrapping for you and your projectiles)
* Mass Compression Unit (Massively increases ship mass, increases ramming damage)
* Mass Expulsion Unit (Massively reduces ship mass, reduces ramming damage)
* Extradimensional Storage Unit (1x2 module that can additional modules placed inside it)
* Projectile Travel distance
* Projectiles drain your shields to fire, dealing bonus damage based on your maximum shields.
* Projectile Compressor (Massively increases damage and size of projectiles based on your projectile count, reduces maximum number of projectiles to 1.)
* Shield Burn (Disables your shield, instead burning nearby enemies for a % of what your max shield would be) Is this on contact or when hit by projectiles? Or just by close proximity?
* Energy Convalescence Drive (Projectiles do more damage based on distance traveled)
* Containment Module (Deal extra damage and fire additional projectiles when you spend a certain period of time without firing)

# Boss Modules
## What is a ‘boss module’?
Boss modules are those that are exceptionally powerful in a base mechanical sense. These are the modules that any player should be excited to see, regardless of the build they are pursuing. That being said, if we do our job right, there should be enough available builds that we can possibly make modules that are appropriate for all of them.

## Examples of a boss module
Most if not all projectile behaviour modules. Typically projectiles fire in a straight line out in an arc from the front of your ship. These are the modules that change that. Many of these modules will have built in projectile number increases, so that they continue to function even if the player does not invest in the ‘weapon projectile count’ basic module.
* Projectiles Return to you
* Projectiles Move in a angular wave pattern (Increased projectile speed and distance to not penalize weapon range)
* Projectiles chain between targets
* Projectiles Fork from a target (No smart targeting)
* Projectiles nova (what does this mean?) if reaching max range without hitting a target
* Projectiles Fire in each cardinal direction (Inherently provides +3 to projectile count)
* Projectiles home in on enemies
* Projectiles pierce enemies (On the weaker side of these, probably also grants projectile damage)
* Projectiles perform a 360 loop around your ship when reaching max range
* Projectile Life/Shield Steal
* Projectiles Detonate on contact with enemies
* Disable enemy ships on hit
* Mind control enemy ships on kill (Self destruct in a few seconds)
* Deal bonus damage to enemy ships as damage over time
* Ship Plating (Reduces incoming damage by a flat amount)
* Deploy Repair Drones (Deploys small repair drones that follow you ship)
* Deploy Shield Drones (Deploys large drones that attempt to intercept projectiles heading for your ship)
* Deploy Gunner Drones (Deploys small drones that replicate a weakened form of your weapon)
* Time distortion drive (Slows enemies and projectiles that get too close to you)
* Revenge Module (Damage increased based on damage taken in the last few seconds)
* Last line module (Detonates a large explosion when dropping below a certain health threshold)
* Style-Module (Gain bonus damage based on how long it’s been since you were last hit)

# Module Practicalities
How many modules will fit in a ship?
This obviously greatly depends on the size of the ship you choose to bring into the mission. With larger hulls containing more slots, additionally, smaller ships may decide it to be worth forgoing a boss module to fit in 4 extra basic modules, or vice versa.

With a run expected to go for 30 minutes, with a shop every 1-2 minutes, we can expect the player to desire a meaningful upgrade at least half the time. As a result, the largest hulls should aim to fit at least 10-12 unique modules, with 3 of those being boss modules. Small hulls are not expected to consistently complete a full run, and therefore require fewer max slots, as they will have lesser opportunity to buy additional modules. (What does this sentence mean? “Consistently complete the game”, “can get away with fewer slots” - please reword this)

A small ship should be able to fit all the modules a player would be likely to encounter on their first run. If we anticipate the first boss to be our initial progression wall, they will not need to account for a 2x2 slot. Additionally, a new player will not have encountered the shop, and so will not have unlocked modules that require 1x2 slots. As a result (Assuming the first boss is 10 minutes into a run), a basic ship have at least 6 slots. 

Larger hulls, on the other hand, will likely top out at 24 slots, with the various hull tiers progressing between these two points.

![Modules system concept](https://cdn.discordapp.com/attachments/819755549993336874/827057007038169088/unknown.png)

## Module Upgrades
Modules are built and upgraded through the use of ‘scrap’. This is a resource collected by destroying enemies. Typically you will not be limited too much from *constructing* modules by the scrap, there is a just a small cost to stop you from buying every basic module in the game on the first wave. The lions (what are the lions?) share of your scrap will be going into upgrades. It was also suggested we look at the question of whether “If you're out from the base, do you pick up meteorite and space junk, or is that an upgrade you make to the ship?” Perhaps this can be incorporated here once we answer those questions, could be brought back to station to be processed into extra scrap metal

Upgrades increase in cost exponentially with each level (this is good, can work with this in the story too), with no level cap. There may be room later in development to have certain break-point levels for module upgrades that provide a choice the specializes that module. For the most part however, module upgrades are simply numbers upgrades. Here are some examples of modules progression:

Weapon damage: 
* Initial 15% increased damage 
* +10% each level.
* Ship speed/acceleration: 
* Initial 10% max speed, 20% acceleration
* +10, +15 each level.
* Weapon projectile count: 
* Initial: +2 projectiles
* +1 each level
* Mine converter: 
* Initial: Drops 3 mines, 100 unit* activation radius 
* +1, +20 each level.
* Knockback: 
* Initial: 100% of projectile damage applied as rear momentum
* +75% each level.
* Collateral damage: 
* 100% ally damage, 30% increased damage
* -5%, +15% each level.
* Projectiles Return to you: 
* Initial: Projectiles return 20% of the distance
* +20% per level, projectiles that make it back head out again.
* Projectiles Move in a angular wave pattern: 
* Initial: 100 unit wave distance, +100% projectile distance+speed
* +50, +50%, +50% each level.
* Projectiles Detonate on contact with enemies
* Initial: Projectiles hit all enemies within 100 units, dealing 15% damage +25, +5% each level.

*Note that ‘unit’ is being used in this section arbitrarily, simply to provide a round number that the upgrade scales.

## Acquiring modules
Modules are acquired through randomized component drops that sit within a specific category. ‘basic’, ‘custom’ or ‘boss’. These components will contain the parts required to construct one of 3 modules, or in the case of custom modules, any of the custom modules you selected at the start of the run.

Each component that drops will also have an ‘area effect’ attached to it, this effect is then applied to any module placed adjacent to it. These area effects are selected from a large random pool and bare no relation to the primary function of the module itself.

If a component randomly selects a module that you already have on your ship, rather than allowing you to build the same module again, it will instead give you the option to upgrade your current version of that module.


