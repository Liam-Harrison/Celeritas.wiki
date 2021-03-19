## Contents
* [Code Style](#code-style)
* [Code Design](#code-design)
* [Components and Fields](#components-and-fields)

### Code Style

1. File names use [PascalCase](https://techterms.com/definition/pascalcase), i.e. `ShipController.cs `

2. Brackets should always open on a newline, unless they are empty or apart of an accessor (see item 3), i.e.
```csharp
public void ShipController 
{
    public void Start()
    {
        // some logic
    }
}
```

3. Classes, structs, enums, enum values, methods and properties use [PascalCase](https://techterms.com/definition/pascalcase), i.e. 
```csharp
// Everything here should have XML comments, as described above in item 6 .

public struct State { } // It is okay to use brackets on a single line if they have no content

public enum ShipType { }

public class ShipController
{ 
    public bool IsAlive { get; private set; } // It is okay to use brackets on a single line for accessors
    public void Change(State state)
    {

    }
}
```

4. Constants use Uppercase Snake Case, i.e.
```csharp
public const int FILE_PATH = "Resources/Module.asset"; // For compile time constants

private static readonly int PLAYER_MASK = LayerMask.GetMask("Player"); // For dynamic constants
```

5. Variables and non-public fields (excluding constants) use [camelCase](https://techterms.com/definition/camelcase) with no prefixs, i.e.
```csharp
private float health;
```

6. All classes, public methods and public properties should have `XML` comments (prefixed with `///`). Document and explain code which other classes can interact with. You can create these very quickly in Visual Studio by typing `///` just above a function, Intellisense will auto-fill the template for you.
```csharp
/// <summary>
/// This is an example description.                       <- (normal sentence)
/// </summary>
/// <param name="value">the new value to set</param>      <- (all lowercase, no fullstop)
/// <returns>true if succeeded, otherwise false</returns> <- (all lowercase, no fullstop)
```

7. Use spaces for indenting and `CRLF` for line endings, I would prefer tabs but these are Unity's defaults and Git will not match up otherwise. Just make sure you have Adaptive Formatting enabled and you won't need to worry about it (`Options / Text Editor / Advanced / Use Adaptive Formatting`).

### Code Design
1. Keep cohesion high; a script should contain exactly what it needs to, it should not have various random functions or classes within it.
2. Don't indent too much; if you have more than 6 or 7 tabs you need to un-nest your code with sensible functions.
3. Prefer hard-types over strings; use an enum, numeric type or custom class (whatever is more appropriate).
4. Most strings should be constants; if you have strings in your scripts use constants to limit the possibility of mistakes.
5. Don't let a script get too long; most scripts should not contain more than 500 lines of code. Consider refactoring if a script gets too large.

### Components and Fields

---

From here if you need to contribute to the Git project you need to checkout the [[Git Conventions|Git Conventions]]