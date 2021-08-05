(06/08/2021)
Proposed UI update based on feedback from Andrew Trevilian. 
![Updated UI 06/08/2021](https://media.discordapp.net/attachments/829326500809539604/872871773274796132/UI_Update.png?width=719&height=407)
* Active abilities to be placed above health bar to improve information density
* Minimap moved to bottom right to avoid screen bracketing
* Top left module and metal display removed as information is irrelevant in combat


(24/4/2021)
Basic HUD has been implemented. See image below for current implementation:
![image](https://user-images.githubusercontent.com/19755210/115946411-402bda00-a504-11eb-8d6a-857b9bd09a90.png)
Top left is the loot information, showing how many rare metals and modules the player has obtained. When loot is picked up, a message is also temporarily displayed to the player, right above their ship, which gradually floats up and fades away.
Top right is the minimap.
Bottom left is the player's health (red) bar and shield (blue) bar.
Bottom right is the ability bar, showing what key is to be used to activate the corresponding ability, and how many seconds it is away from cooldown.
On all ships is a 'floating' health and shield bar, which follow the ship around to make everything's health clearer to the player.

here is a video showing the temporary loot pickup notification message:
https://user-images.githubusercontent.com/19755210/115946498-e841a300-a504-11eb-8526-571b28aaf398.mp4






Currently (13/4/2021) two designs are being considered for the in-combat HuD. Note that these images were primarily used to communicate and refine the layout of the HuD, so they are not highly polished.

![](https://cdn.discordapp.com/attachments/819755549993336874/830985634804924456/unknown.png)

Design 1, inspired by games such as league of legends and path of exile. A result of iterations from more cluttered interfaces

![](https://media.discordapp.net/attachments/829326500809539604/838392024335777832/Screen_Shot_2021-05-02_at_22.29.38.png?width=719&height=541)

Design 2, with a more futuristic interface to match the theme of the game, and with a focus on leaving more of the screen free so the player may have better situational awareness.

![](https://cdn.discordapp.com/attachments/819755549993336874/831329674017243156/unknown.png)

Design 2, modified to allow for a greater number of active abilities.