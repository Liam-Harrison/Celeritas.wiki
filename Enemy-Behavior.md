# Enemy combat behavior

There are a large number of enemy ships in the game (Up to one for each player hull type, with the potential addition of a boss.)
Each of these enemies should have at least moderately differing behavior and abilities.

## Light Enemies

Light enemy ships are typically fast and aggressive, whatever entity controls the infested views ships such as these to be quite expendable.


### Infected Dotterel
One-line: Very basic and fast enemy the approaches to close-mid range and fires a single low damage projectile.
* Weapons: 1
* Speed: 400
* Mass: 1
* Turning Speed: 500 
* Base Health: 100
* Base Shields: 50

### Infected Sandpiper
One-line: Extremely maneuverable skirmishing ship, approaches player ship at an angle and attempts to fire on player from the rear with an extremely short-range-high-damage attack.
* Weapons: 1
* Speed: 300
* Mass: 2
* Turning Speed: 1000 
* Base Health: 100
* Base Shields: 100

### Infected Pardalote
One-line: This fast-yet-durable enemy ship will attempt to interpose itself between the player ship and its allies, in an attempt to body-block, firing off slow-moving-low-damage projectiles all the while, even from long range.
* Weapons: 2
* Speed: 400
* Mass: 3
* Turning Speed: 250 
* Base Health: 250
* Base Shields: 100

## Medium Enemies

Powerful enemy ships that provide support and utility roles to allied ships, the ships are about making their allies more dangerous (Not to say that they can't attack on their own)

## Heavy Enemies

Extremely deadly enemy ships that can end runs all on their own. The ships like to hang back and use allies as fodder, their weapons and powerful, but well telegraphed, skilled players should be able to take down a heavy enemy while taking no damage, but it should require skill and forethought.

## Proposed Designs
(Sarah) There is a FollowTheLeader system being implemented in my branch. It could be used to make enemies follow one-another in a chain; think like the space invaders type thing, with a swarm of enemies that move around in a wave-like pattern, following one-another. Or alternatively, a big centipede type enemy maybe, like the worm in terraria, with destroyable segments.