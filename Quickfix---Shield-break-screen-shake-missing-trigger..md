While this bug has been fixed, it may reoccur!  Luckily if it breaks again (annoyingly likely given the Unity-Git issues), it's a pretty straightforward fix.

##### 1. Go to shield slider in the game scene.
(Main > hud_game_main > combat_hud > main info box > slider shields)

##### 2. Scroll down to the On Value Changed section

##### 3. Add the trigger.
Use the Main Camera object (Main > CameraStateSwitcher > Main Camera), and select ScreenShake.triggerShake

##### 4. Test!

That should fix it!  If this doesn't work, or if the trigger is already present and it's still broken, it's broken in a different way! Exciting!!! :/ That is probably going to take a lot longer to fix, unfortunately.