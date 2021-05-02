# One game consists of one single run, although the player can repeat the game as many times as they desire.
![Game loop diagram, with images](images/diagrams/game_loops_2.png)

## In one wave, there is 30 OR 60 seconds of enemies to battle against.

The waves are fast, and frenzied. Waves may have certain patterns, behaviour, or could be sent forth randomly. Between each wave, there is time to craft small upgrades using materials you have brought in small supply, or from what you find in the environment. The downtime between each wave is quieter, although tense, and the player has as much time as they desire.

## In one level, there are 4 waves, and a boss wave at the very end.
![Wave-structure and difficulty diagram](images/diagrams/game_structure-difficulty_v2.png)

## In one run, there are 3 levels.

A run is complete once a player is able to beat all the levels or they die. If a run is complete, the ending scene will play and then the title screen will appear again. A new run can be started from here and anything unlocked in the previous run will now be available.

## Time loops
Below is our gameplay broken up into what a player does in three tiers of time loops.

EVERY 5 SECONDS, the player will:
-Shoot
-Move
-Evade

EVERY 30 SECONDS, the player will:
-fight enemies
-face a wave of said enemies
-craft
-prepare for the next wave

EVERY 30 MINUTES, the player will:
-complete one run of the game, consisting of multiple levels which in turn feature multiple waves of enemies

![Diagram of every 5sec, 30sec, and 30min game loops](images/diagrams/game_loops.png width 500px)