###### [< back to main weapons page](Weapons)

- [How do weapons work?](#how-do-weapons-work)  
- [What is not a weapon?](#what-is-not-a-weapon)
- [Proposed Weapons](#proposed-weapons)
  - [Autocannon](#autocannon)
  - [Overcharged Docking Clamps](#overcharged-docking-clamps)
  - [Mining Laser](#mining-laser)
  - [Shrapnel Cannon](#shrapnel-cannon)
  - [Sunburst Plasma Cannon](#sunburst-plasma-cannon)

---

## How do weapons work?

Weapons are the basic attack pseudo-modules that a player will use to attack enemies. These weapons are designed to all be fairly basic at their core, as they are merely a base upon which modules build.
Weapons should be built with an eye to variety and compatibility with modules. This may end up being difficult as variety inherently increases the number of edge cases that modules will need to allow for.

## What is *not* a weapon?

Weapons are not customizable after the initial ship selection (At Least not in the current scope of the game). A player will choose their weapon(s) at the start of a run, and will be committed to that choice until the start of their next run.

Customization options that are *not* weapons include:

* Ship Modules
* Ship Hull (Chosen at the same time as weapons and determine how many you have)
* Space Station Upgrades (Totally different progression system)
* Perhaps some unique ship ability chosen at the start of the run? (If dev-time allows)

## Proposed Weapons

Below is a list of potential candidates for weapons that could be implemented into the game:

### Autocannon

Description: The standard loadout equipped on civilian and trading vessels, typically designed for the destruction of asteroids and space debris. Has a high fire rate of small projectiles ideal for screening a large number of small targets.

* Pros: High Fire Rate, Good Damage 
* Cons: Low accuracy, Bullets can only hit a single target, low damage per bullet.
* Potential Implementation Issues: Most modules are likely to be implemented using this weapon as their test-bed, so hopefully they should all function well with this from the start. High fire rate may be a concern late-game for performance.

Projectile look: a small oval, like a bullet, firing straight from the gun. As it rotates, it curves along its path, warping its' shape slightly to follow the cursor.

### Overcharged Docking Clamps

Description: Two large magnetic clamps, typically used to grab two sides of a ship to allow for easy docking. These docking clamps have been massively overcharged well beyond their safety limits, allowing them to slam together and crush any ship caught between them.

* Pros: Enormous damage, large area of effect
* Cons: Very slow attack speed, Very short range.
* Potential Implementation Issues: Projectile logic may break down a bit here, likely solution is generating a large invisible projectile in the area where the clamp animation plays. We will need a ‘ghost clamp’ art asset that can be used to represent chained and multiple projectile clamps.

Weapon look: two jaw-like, extendable limbs protruding from the ship. Matching the general colour of the ship, when they close they create a loud thud and crushing sounds to display the crunching of metal, as well as squishing sounds to show the organic matter plaguing enemy ships.

### Mining Laser

Description: A powerful mining laser that emits a precision beam of energy. Ionicly charged leading pathways allow the laser to inherently track to where the pilot aims. 

* Pros: Perfect accuracy, No travel time, Constant ‘Attack speed’
* Cons: Low damage, moderate range
* Potential Implementation Issues: We need to be careful about how we implement the base weapon here. I know Aiden and Liam H had some good ideas about drawing a path to an instantly fired projectile? The beam should also potentially curve, so that even if the turret can’t keep up, the beam will always hit where the mouse is aiming.

Projectile look: a light blue beam of energy, with small crackles of energy along it, has a glowing aura around it. Has a very soft humming sound when activated. The beam narrows to a small point at the end of its' range, creating a triangular shape overall. At the end of the beam, when it contacts an object, it should have a bright cluster of light that deals damage consistently.

### Shrapnel Cannon

Description: Fire collected masses of space debris at enormous speeds in front of the ship, after traveling a very short distance, the masses break apart into many smaller projectiles that drench an entire area in low damage debris.

* Pros: Fantastic area coverage, high damage at short range
* Cons: Low attack speed, low damage at long range, projectiles slow down over time (Despawn at 0 speed)
* Potential Implementation Issues: The child projectiles should only spawn more child projectiles when performing projectile logic behaviours, otherwise there’s too much potential for recursion. Child projectiles should inherit properties of parent projectiles however.

Projectile look: a dark red clump of smaller projectiles; after travelling a short bit, the clump changes from dark red to bright red and bursts apart with a faint explosion effect, and little jagged triangular shapes projectiles fly in different directions. The initial clump should be kind of polygonal, but messy and unstable looking. It could pulse, twitch, change colour as suggested above, anything to show its’ instability. The smaller projectiles should look dangerous, punchy, damaging.

### Sunburst Plasma Cannon

Description: Hold down the weapon button to charge up your attack; the longer you hold it, the larger the projectile will be (up to a maximum size). Once it has been shot, a large, slow projectile will be released, which shoots many small short-range projectiles around it, perhaps in a spiral pattern.

* Pros: Great AOE damage, the large bullet may penetrate enemies (?) or cause heavy damage
* Cons: Slow projectile would make hitting distant or very fast targets difficult. Unless you get a mod to make the projectile faster. C:
* Potential Implementation Issues: Holding down the trigger to charge up the weapon is new. Might cause some weird effects with modules. Imagine this with nova! Also, might cause too many bullets on the screen; though the little projectiles should have a very short lifespan/range, so hopefully not. Also need to avoid recursion.

Projectile look: a small, orange/light yellow transparent bubble looking thing that travels slowly, pulsing with light in the centre. As it travels, it releases lots of spurts of energy. These little projectiles look like small orange circles, more concentrated energy that dissolve after travelling a short distance. As the large orb travels and dispenses small projectiles, the large orb decreases in size, until eventually it disappears and a new one can be launched.

### Weapon Name

Description: 

* Pros: 
* Cons: 
* Potential Implementation Issues: 

###### [< back to main weapons page](Weapons)
