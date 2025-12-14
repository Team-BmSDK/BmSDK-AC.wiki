## Tutorial: Toggle Ghost Mode

In this tutorial, you'll learn how to create a script that toggles ghost mode when you press a key. Ghost mode allows the player to walk through walls and other objects.

## What You'll Learn

- How to handle keyboard input in BmSDK
- How to use the CheatManager class
- How to track state in your script
- How to provide user feedback

## Prerequisites

Before starting this tutorial, make sure you've read the [Getting Started for Script Authors](Getting-Started-for-Script-Authors) guide and have BmSDK installed.

## Step 1: Create the Script File

Create a new file called `GhostModeToggle.cs` in your `BmGame/Scripts` folder.

## Step 2: Basic Script Structure

Start with the basic script structure:

```csharp
using BmSDK.Framework;

public class GhostModeToggle : Script
{
    public override void OnInit()
    {
        Log("Ghost Mode Toggle script loaded! Press F2 to toggle ghost mode.");
    }
}
```

## Step 3: Add Key Handling

Now add the `OnKeyDown` method to handle keyboard input:

```csharp
using BmSDK.Framework;

public class GhostModeToggle : Script
{
    public override void OnInit()
    {
        Log("Ghost Mode Toggle script loaded! Press F2 to toggle ghost mode.");
    }

    public override void OnKeyDown(ConsoleKey key)
    {
        if (key == ConsoleKey.F2)
        {
            // Toggle ghost mode
            Game.GetCheatManager().Ghost();
            Log("Ghost mode toggled!");
        }
    }
}
```

That's the basic version! Save the file, launch the game, and press F2 to toggle ghost mode.

## Step 4: Add State Tracking (Optional)

If you want to track whether ghost mode is currently enabled, you can add a state variable:

```csharp
using BmSDK.Framework;

public class GhostModeToggle : Script
{
    private bool isGhostMode = false;

    public override void OnInit()
    {
        Log("Ghost Mode Toggle script loaded! Press F2 to toggle ghost mode.");
    }

    public override void OnKeyDown(ConsoleKey key)
    {
        if (key == ConsoleKey.F2)
        {
            // Toggle the state
            isGhostMode = !isGhostMode;

            // Apply the change
            Game.GetCheatManager().Ghost();

            // Provide feedback
            if (isGhostMode)
            {
                Log("Ghost mode ENABLED - You can walk through walls!");
            }
            else
            {
                Log("Ghost mode DISABLED");
            }
        }
    }
}
```

## Step 5: Add In-Game Visual Feedback (Advanced)

For better user feedback, you can use the console command to display messages in-game:

```csharp
using BmSDK.Framework;

public class GhostModeToggle : Script
{
    private bool isGhostMode = false;

    public override void OnInit()
    {
        Log("Ghost Mode Toggle script loaded! Press F2 to toggle ghost mode.");
    }

    public override void OnKeyDown(ConsoleKey key)
    {
        if (key == ConsoleKey.F2)
        {
            // Toggle the state
            isGhostMode = !isGhostMode;

            // Apply the change
            Game.GetCheatManager().Ghost();

            // Provide console feedback
            string message = isGhostMode ? "Ghost Mode ON" : "Ghost Mode OFF";
            Log(message);

            // Provide in-game feedback
            Game.GetConsole().ConsoleCommand($"say {message}");
        }
    }
}
```

## Complete Script

Here's the complete script with all features:

```csharp
using BmSDK.Framework;

public class GhostModeToggle : Script
{
    private bool isGhostMode = false;

    public override void OnInit()
    {
        Log("Ghost Mode Toggle script loaded! Press F2 to toggle ghost mode.");
    }

    public override void OnKeyDown(ConsoleKey key)
    {
        if (key == ConsoleKey.F2)
        {
            // Toggle the state
            isGhostMode = !isGhostMode;

            // Apply the change
            Game.GetCheatManager().Ghost();

            // Provide feedback
            string message = isGhostMode ? "Ghost Mode ON" : "Ghost Mode OFF";
            Log(message);
            Game.GetConsole().ConsoleCommand($"say {message}");
        }
    }
}
```

## Testing Your Script

1. Save the script as `GhostModeToggle.cs` in your `BmGame/Scripts` folder
2. Launch Batman: Arkham City
3. Start a game or load a save
4. Press F2 to toggle ghost mode
5. Try walking through walls when ghost mode is enabled
6. Press F2 again to disable ghost mode

## Understanding the Code

- `Game.GetCheatManager().Ghost()` - This calls the Ghost() method on the cheat manager, which toggles ghost mode (no collision)
- `isGhostMode` - This tracks the current state so we can provide appropriate feedback
- `Game.GetConsole().ConsoleCommand()` - This executes console commands, which can display messages in-game

## Common Issues

### Ghost mode doesn't seem to work
Make sure you're in actual gameplay, not in a menu or cutscene.

### The state tracking is wrong
The `isGhostMode` variable only tracks what your script thinks the state is. If ghost mode is toggled through other means (like the console), the variable won't update automatically.

## Variations and Extensions

### Use a different key
Change `ConsoleKey.F2` to any other key:
```csharp
if (key == ConsoleKey.G)  // Use G key instead
```

### Prevent toggling during certain conditions
```csharp
public override void OnKeyDown(ConsoleKey key)
{
    if (key == ConsoleKey.F2)
    {
        var player = Game.GetPlayerPawn();

        // Only allow toggle if player is on the ground
        if (player.Physics == 1)  // 1 = PHYS_Walking
        {
            Game.GetCheatManager().Ghost();
            Log("Ghost mode toggled!");
        }
        else
        {
            Log("Cannot toggle ghost mode while in the air!");
        }
    }
}
```

### Auto-disable after a duration
```csharp
using BmSDK.Framework;

public class TimedGhostMode : Script
{
    private bool isGhostMode = false;
    private float ghostTimer = 0f;
    private const float GHOST_DURATION = 5.0f; // 5 seconds

    public override void OnKeyDown(ConsoleKey key)
    {
        if (key == ConsoleKey.F2 && !isGhostMode)
        {
            isGhostMode = true;
            ghostTimer = 0f;
            Game.GetCheatManager().Ghost();
            Log($"Ghost mode enabled for {GHOST_DURATION} seconds!");
        }
    }

    public override void OnTick()
    {
        if (isGhostMode)
        {
            ghostTimer += Game.GetDeltaTime();

            if (ghostTimer >= GHOST_DURATION)
            {
                isGhostMode = false;
                Game.GetCheatManager().Walk(); // Disable ghost mode
                Log("Ghost mode disabled!");
            }
        }
    }
}
```

## Next Steps

- Try the [Tutorial: Replace Batman in Main Menu](Tutorial-Replace-Batman-in-Main-Menu) tutorial
- Learn about other CheatManager methods in the [Core Classes Reference](Core-Classes-Reference)
- Explore the [Common Patterns and Examples](Common-Patterns-and-Examples) page
- Study the [CHAOS Script](https://github.com/TheIceMage/BatmanAC-CHAOS/blob/main/BmGame/Scripts/CHAOSScript.cs) for more advanced techniques
