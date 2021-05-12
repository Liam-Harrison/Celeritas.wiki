**Scene:** Scenes/RunStart  
**Scripts:** Scripts/UI/RunStartUI/ShipSelection.cs

#### KNOWN BUGS (last updated 12/05/2021)

Ship rotates once instantiated.

Weapons do not show up on ship model, though they are added as modules

#### TODO

- Implement blueprint system 
  
  - Prereq: custom modules must exist

- Implement ship data display 
  
  - Prereq: must have some idea of scale for each stat

- Implement better ship sorting 
  
  - Prereq: multiple ships must exist

- Locked/unlocked system 
  
  - Prereq: save system

- Button: Continue/Confirm/something, sends player to actual game 
  
  - Prereq: save system

- Nicer graphics 
  
  - Priority: LOW

- Loading from last selected choices 
  
  - Prereq: save system

#### Public Variables

!important: There are apparently two types of TextMeshPro objects.  As this is a UI context, it uses TextMeshProUGUI, which you create via UI/Text - TextMeshPro, rather than 3D Object/Text - TextMeshPro

- ShipSpawn (gameobject) 
  - Location you want the ship to spawn onscreen. 
  - Edit THIS if you want to move the ship/rotate it/whatever, not the ship prefab 
- Weapon Name Txt (TextMeshProUGUI)
  - Text box for the weapon name 
- Weapon Desc Txt (TextMeshProUGUI)
  - Text box for the weapon description 
- Weapon Icon (Image) 
  - Image for the weapon icon 
- Ship Class Txt (TextMeshProUGUI) 
  - Text box for the ship class (size) 
- Ship Rank Txt (TextMeshProUGUI) 
  - Text box for the ship rank/type/whatever 
- Ship Name Txt (TextMeshProUGUI) 
  - Text box for the ship name, including run number
- Ship Desc Txt (TextMeshProUGUI) 
  - Text box for the ship description

#### Code Walkthrough

##### Possibly Weird Design Choice: PseudoIterators

C#'s List<T> classes apparently don't do iterators (at least by default?), and it became very obvious very quickly that trying to figure out how to implement one was going to be more trouble than it was worth, for me (T).  Thus: pseudoIterators, which are just ints with a check every time the value changes, so they loop properly.

  Ideally, this will be changed to a proper iterator later, if someone with better C# knowledge can fix it! Practically, it might not be worth anyone's time, since these list aren't going to get very long.  But this is why it's like that! Basically T is a dumbass as usual, news at 11, etc. etc.

##### private void Awake()

```EntityDataManager.OnLoadedAssets += () =>```

Makes sure that the EntityDataManager has loaded everything before it runs any more code.  Will not be needed in the final version, as all the managers etc. will be instantiated before this scene, but required at the moment.

Code then:
    - Destroys placeholder ship 
    - Instantiates all player ships at ShipSpawn, and keeps them to refer to later 
    - Sets the ShipPseudoIterator 
    - Grabs all the weapon data and keeps it to refer to later 
      - Sets the WeaponPseudoIterator
      - Sets the active ship and weapon.

##### private void SetActiveWeapon()

- Sets the current weapon using the WeaponPseudoIterator
- Populates the UI fields with the relevant data
- Updates the current ship to use the current weapon

##### public void  WeaponScrollRight() & WeaponScrollLeft()

- Does what it says on the tin.  Increments/decrements the WeaponPseudoIterator, and calls SetActiveWeapon()
- This is probably not the best way to do this but as always I (T) am a dumbass.

##### private void SetActiveShip()

- Sets current ship using the ShipPseudoIterator
- Populates the UI fields with the relevant data
- Loops through all ships and makes sure the current ship is active, and the rest of them aren't.
- Calls SetActiveWeapon, to make sure this newly active ship has the correct weapon

##### public void ShipScrollRight() & ShipScrollLeft()

- Loops through the current ships.
- As, at the time of writing, there is only one player ship, they appear to do nothing.  Nothing crashes, though, and they're near-identical to the weapon scrolling classes, so they should work just fine!
- This will need a major overhaul once better ships sorting is implemented! (See TODO section above)
