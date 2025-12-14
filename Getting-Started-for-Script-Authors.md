## Getting Started for Script Authors

This guide will help you write your first BmSDK script for Batman: Arkham City.

## Prerequisites

Before you start, make sure you have:
- Batman: Arkham City installed
- BmSDK installed (see the [main README](https://github.com/etkramer/BmSDK))
- A code editor (Visual Studio Code, Visual Studio, or any text editor)
- Basic knowledge of C# programming

## Your First Script

BmSDK scripts are C# files (.cs) that inherit from the `Script` class. Here's a minimal example:

```csharp
using BmSDK.Framework;

public class MyFirstScript : Script
{
    public override void Main()
    {
        Log("Hello from BmSDK!");
    }
}
```

### How to Run Your Script

1. Save this code as `MyFirstScript.cs`
2. Place it in your `BmGame/Scripts` folder (e.g., `C:\Program Files\Epic Games\BatmanArkhamCity\BmGame\Scripts\`)
3. Launch Batman: Arkham City
4. The script will automatically load and run

## Script Lifecycle Methods

Your script can override these methods to hook into the game:

### Main()
Called once when the engine first becomes ready. This is the entry point for your script.

```csharp
public override void Main()
{
    Log("Script initialized!");
}
```

### OnEnterMenu()
Called when you first load into the main menu, after all actors have begun play.

```csharp
public override void OnEnterMenu()
{
    Log("Entered main menu!");
}
```

### OnEnterGame()
Called every time you load into a new world, after all actors have begun play. Does not get called when levels are streamed in dynamically.

```csharp
public override void OnEnterGame()
{
    Log("Entered game world!");
}
```

### OnTick()
Called every frame while the game is running. Use `Game.GetDeltaTime()` to get the time since the last frame.

```csharp
public override void OnTick()
{
    float deltaTime = Game.GetDeltaTime();
    // Your per-frame logic here
}
```

### OnKeyDown(Keys key)
Called whenever a key is pressed.

```csharp

public override void OnKeyDown(Keys key)
{
    if (key == Keys.F1)
    {
        Log("F1 was pressed!");
    }
}
```

## The Game Static Class

The `Game` class is your main interface to the game. It provides static methods to access game systems:

```csharp
// Get the player's pawn (character)
var player = Game.GetPlayerPawn();

// Get the player controller
var controller = Game.GetPlayerController();

// Get the cheat manager (for debug commands)
var cheatManager = Game.GetCheatManager();

// Get world info
var worldInfo = Game.GetWorldInfo();

// Get the console
var console = Game.GetConsole();
```

See the [Game Class API](Game-Class-API) page for a complete reference.

## Example: Display a Message on Key Press

Here's a simple script that displays a message when you press F5:

```csharp
using BmSDK.Framework;

public class MessageScript : Script
{
    public override void OnKeyDown(Keys key)
    {
        if (key == Keys.F5)
        {
            Log("You pressed F5!");

            // You can also use the console to display messages in-game
            Game.GetConsole().ConsoleCommand("say Hello from my script!");
        }
    }
}
```

## Example: Track Player Position

This script logs the player's position every second:

```csharp
using BmSDK.Framework;

public class PositionTracker : Script
{
    private float timer = 0f;

    public override void OnTick()
    {
        timer += Game.GetDeltaTime();

        if (timer >= 1.0f)
        {
            timer = 0f;

            var player = Game.GetPlayerPawn();
            var location = player.Location;

            Log($"Player position: X={location.X}, Y={location.Y}, Z={location.Z}");
        }
    }
}
```

## Tips for Script Development

1. **Use Log() for debugging**: The `Log()` method outputs messages to the BmSDK console, which is invaluable for debugging.

2. **Check for null**: Game objects might be null (e.g., if a level isn't loaded yet). The `Game` methods will throw exceptions if objects are null, so wrap calls in try-catch if needed.

3. **Be careful with OnTick()**: This method runs every frame (potentially 60+ times per second), so avoid expensive operations here.

4. **Study the CHAOS script**: The [CHAOS Script](https://github.com/TheIceMage/BatmanAC-CHAOS/blob/main/BmGame/Scripts/CHAOSScript.cs) is an excellent reference with many advanced techniques.

5. **Use the api-reference.json**: The [api-reference.json](https://github.com/etkramer/BmSDK/blob/main/src/api-reference.json) file contains documentation for all stock UE3 classes and their methods.

## Next Steps

- Read the [Core Classes Reference](Core-Classes-Reference) to understand the main game classes
- Try the [Tutorial: Toggle Ghost Mode](Tutorial-Toggle-Ghost-Mode) tutorial
- Explore the [Common Patterns and Examples](Common-Patterns-and-Examples) page
- Join the [Arkham Workshop Discord](https://discord.gg/FN84a5MRsz) to get help and share your scripts
