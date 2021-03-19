## Contents
* [Assets](#Assets)
  * [Folder Structure](#folder-structure)
  * [Meta Files](#meta-files)

## Assets
This section of the convention document provides information relating to the structure of the Unity Projects assets folder.

### Folder Structure
The Assets folder in Unity will look something like this:
```csharp
Assets/Materials         // This is where materials are kept
Assets/Textures          // This is where textures are kept
Assets/Resources         // This is where game data is kept such as weapons info, projectile info, ect. It will have a strict setup
Assets/Scenes            // This is where scenes and scene data is kept
Assets/Scripts           // This is where all our game scripts will be kept
Assets/Scripts/../Editor // Any folder with the name "Editor" will be excluded from the built game, and contains only editor scripts
```
It's important to reduce the amount of files directly viewable at once, a cluttered project can easily be avoided by organizing and reorganizing. There should not be more than 10 kinds of an asset in a single folder, i.e. instead of having 20 weapons in a `Weapons` folder consider subdividing them into folders such as `Weapons/Energy/Small` or `Weapons/Kinetic/Large`

---

From here if you need to change the projects scripts make sure you checkout the [[Programming Conventions|Programming Conventions]]