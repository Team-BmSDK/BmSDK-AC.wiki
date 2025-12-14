## Script Lifecycle

This page explains the lifecycle of a BmSDK script, including when each method is called and how to use them effectively.

## Overview

Every BmSDK script inherits from the `Script` base class and can override several lifecycle methods:

1. **Main()** - Called once when the engine first becomes ready
2. **OnEnterMenu()** - Called when loading into the main menu
3. **OnEnterGame()** - Called when loading into a game world
4. **OnTick()** - Called every frame while the game is running
5. **OnKeyDown(Keys key)** - Called when a key is pressed

## Lifecycle Methods

### Main()

**When it's called**: Once, when the engine first becomes ready. This is the script entry point.

**Use cases**:
- Initialize variables
- Set up initial state that doesn't need access to the game world
- Display welcome messages
- Perform one-time setup

**Example**:
```csharp
public override void Main()
{
    Log("MyScript initialized!");
    // Initialize variables
    timer = 0f;
    isActive = false;
}
```

**Important notes**:
- This is called early, before game worlds are loaded
- The game world, player pawn, and related objects are NOT available here
- This is called only once per game launch, not per level load

### OnEnterMenu()

**When it's called**: When you first load into the main menu, after all actors have begun play.

**Use cases**:
- Perform setup specific to the main menu
- Initialize menu-related state
- Display messages when returning to menu

**Example**:
```csharp
public override void OnEnterMenu()
{
    Log("Entered main menu!");
    // Menu-specific initialization
}
```

**Important notes**:
- This is called AFTER actors have begun play, so menu objects are available
- Called each time you return to the main menu from gameplay

### OnEnterGame()

**When it's called**: Every time you load into a new world (level), after all actors have begun play.

**Use cases**:
- Initialize level-specific state
- Spawn custom actors
- Set up gameplay modifications
- Log level information

**Example**:
```csharp
public override void OnEnterGame()
{
    Log("Entered game world!");
    var player = Game.GetPlayerPawn();
    Log($"Player spawned at: {player.Location}");
}
```

**Important notes**:
- This is called AFTER all actors have begun play, so the player pawn and world objects are available
- Called each time you load a save or start a new game
- Does NOT get called when levels are streamed in dynamically
- This is the right place to access the player pawn for initial setup

### OnTick()

**When it's called**: Every frame while the game is running (typically 30-60 times per second).

**Use cases**:
- Update timers
- Monitor game state
- Perform continuous checks
- Update visual effects
- Handle time-based logic

**Example**:
```csharp
private float timer = 0f;

public override void OnTick()
{
    float deltaTime = Game.GetDeltaTime();
    timer += deltaTime;

    if (timer >= 1.0f)
    {
        timer = 0f;
        Log("One second has passed!");
    }
}
```

**Important notes**:
- This method runs **very frequently** (30-60+ times per second)
- Avoid expensive operations here (file I/O, complex calculations, etc.)
- Always use `Game.GetDeltaTime()` for frame-rate independent timing
- Be careful with logging in OnTick() - it will spam your console

**Performance tip**:
```csharp
// BAD - This will spam the console
public override void OnTick()
{
    Log("Tick!"); // Called 60 times per second!
}

// GOOD - Use a timer
private float logTimer = 0f;
public override void OnTick()
{
    logTimer += Game.GetDeltaTime();
    if (logTimer >= 1.0f)
    {
        logTimer = 0f;
        Log("One second elapsed");
    }
}
```

### OnKeyDown(Keys key)

**When it's called**: Whenever a keyboard key is pressed.

**Use cases**:
- Handle player input
- Toggle features on/off
- Trigger one-time actions
- Activate cheats or debug features

**Example**:
```csharp
using BmSDK.Framework;

public override void OnKeyDown(Keys key)
{
    if (key == Keys.F5)
    {
        Log("F5 was pressed!");
        Game.GetCheatManager().Ghost();
    }
}
```

**Available keys**: You can use any key from the `Keys` enum:
- Function keys: `Keys.F1` through `Keys.F12`
- Letters: `Keys.A` through `Keys.Z`
- Numbers: `Keys.D0` through `Keys.D9`
- Numpad: `Keys.NumPad0` through `Keys.NumPad9`
- Special keys: `Keys.Space`, `Keys.Enter`, `Keys.Escape`, etc.
- Mouse buttons: `Keys.LButton`, `Keys.RButton`, `Keys.MButton`

**Important notes**:
- Key presses are detected globally, even when the game is paused or in menus
- There's no `OnKeyUp()` method to detect key releases
- Modifier keys (Shift, Ctrl, Alt) can be detected via the Keys enum

**Multiple key handling**:
```csharp
using BmSDK.Framework;

public override void OnKeyDown(Keys key)
{
    switch (key)
    {
        case Keys.F1:
            Log("F1 pressed");
            break;
        case Keys.F2:
            Log("F2 pressed");
            break;
        case Keys.G:
            Game.GetCheatManager().God();
            break;
    }
}
```

## Complete Lifecycle Example

Here's a script that demonstrates all lifecycle methods working together:

```csharp
using BmSDK.Framework;

public class LifecycleDemo : Script
{
    // State variables
    private float timer = 0f;
    private int tickCount = 0;
    private bool isFeatureEnabled = false;

    // Called once when engine becomes ready
    public override void Main()
    {
        Log("=== LifecycleDemo Script Loaded ===");
        Log("This is Main() - called once at startup");

        // Initialize variables
        timer = 0f;
        tickCount = 0;
        isFeatureEnabled = false;
    }

    // Called when entering main menu
    public override void OnEnterMenu()
    {
        Log("=== Entered Main Menu ===");
    }

    // Called when entering a game world
    public override void OnEnterGame()
    {
        Log("=== Entered Game World ===");
        Log("Press F5 to toggle the feature");
        Log("Press F6 to display stats");

        var player = Game.GetPlayerPawn();
        Log($"Player spawned at: {player.Location}");
    }

    // Called every frame
    public override void OnTick()
    {
        tickCount++;
        timer += Game.GetDeltaTime();

        // Only do something every second (not every frame)
        if (timer >= 1.0f)
        {
            timer = 0f;

            if (isFeatureEnabled)
            {
                // Do something when feature is enabled
                Log("Feature is active!");
            }
        }
    }

    // Called when a key is pressed
    public override void OnKeyDown(Keys key)
    {
        if (key == Keys.F5)
        {
            // Toggle the feature
            isFeatureEnabled = !isFeatureEnabled;
            Log($"Feature is now: {(isFeatureEnabled ? "ENABLED" : "DISABLED")}");
        }
        else if (key == Keys.F6)
        {
            // Display stats
            Log($"Total ticks since start: {tickCount}");
            Log($"Feature enabled: {isFeatureEnabled}");
        }
    }
}
```

## Execution Order

When the game starts:

1. **Game launches** → `Main()` is called once
2. **Main menu loads** → `OnEnterMenu()` is called
3. **You start/load a game** → `OnEnterGame()` is called
4. **Game loop begins**:
   - `OnTick()` is called every frame
   - `OnKeyDown()` is called when keys are pressed
5. **You return to menu** → `OnEnterMenu()` is called again
6. **You load a different save** → `OnEnterGame()` is called again

## Frame-Rate Independent Timing

Because `OnTick()` is called at different rates depending on the player's frame rate, you must use delta time for timing:

```csharp
// BAD - This will run faster on high frame rate systems
private int counter = 0;
public override void OnTick()
{
    counter++;
    if (counter >= 60) // Assumes 60 FPS!
    {
        counter = 0;
        Log("1 second?"); // Not necessarily!
    }
}

// GOOD - This works correctly at any frame rate
private float timer = 0f;
public override void OnTick()
{
    timer += Game.GetDeltaTime();
    if (timer >= 1.0f)
    {
        timer = 0f;
        Log("Exactly 1 second!");
    }
}
```

## When Game Objects Are Available

Different game objects become available at different times:

### Available in Main()
- `Game.GetEngine()`
- `Game.GetConsole()`

### Available in OnEnterMenu() and OnEnterGame()
- `Game.GetWorldInfo()`
- `Game.GetPlayerController()`
- `Game.GetPlayerPawn()`
- `Game.GetGameInfo()`
- All level actors

### Available in OnTick() (with exceptions)
- Generally same as OnEnterGame(), but player may not exist in certain states (loading, menus, cutscenes)

**Safe access pattern**:
```csharp
public override void OnTick()
{
    try
    {
        var player = Game.GetPlayerPawn();
        // Use player...
    }
    catch (Exception ex)
    {
        // Player not available yet (in menu, loading, etc.)
        return;
    }
}
```

## Best Practices

### 1. Use Main() for Basic Setup
```csharp
public override void Main()
{
    // Set up initial state that doesn't need game world
    myTimer = 0f;
    myList = new List<string>();
    Log("Script ready!");
}
```

### 2. Use OnEnterGame() for World-Dependent Setup
```csharp
public override void OnEnterGame()
{
    // Now safe to access player and world
    var player = Game.GetPlayerPawn();
    initialPosition = player.Location;
}
```

### 3. Use Timers in OnTick()
```csharp
private float timer = 0f;

public override void OnTick()
{
    timer += Game.GetDeltaTime();

    if (timer >= 5.0f)
    {
        timer = 0f;
        // Do something every 5 seconds
    }
}
```

### 4. Handle Input in OnKeyDown()
```csharp
using BmSDK.Framework;

public override void OnKeyDown(Keys key)
{
    if (key == Keys.F7)
    {
        // Respond to F7 press
    }
}
```

### 5. Keep OnTick() Fast
```csharp
// BAD - Too slow for OnTick()
public override void OnTick()
{
    for (int i = 0; i < 1000000; i++)
    {
        // Complex calculation
    }
}

// GOOD - Spread work over multiple frames
private int processIndex = 0;
public override void OnTick()
{
    // Process one item per frame
    if (processIndex < items.Length)
    {
        ProcessItem(items[processIndex]);
        processIndex++;
    }
}
```

### 6. Don't Access Game Objects in Main()
```csharp
// BAD - Player doesn't exist yet
public override void Main()
{
    var player = Game.GetPlayerPawn(); // Will throw exception!
}

// GOOD - Wait for OnEnterGame()
public override void OnEnterGame()
{
    var player = Game.GetPlayerPawn(); // Now safe!
    Log($"Player is at: {player.Location}");
}
```

## Common Patterns

### Per-Level Initialization
```csharp
public override void OnEnterGame()
{
    Log("New level loaded, setting up...");
    var player = Game.GetPlayerPawn();

    // Spawn custom actors
    // Set initial state
    // etc.
}
```

### Toggle with Key
```csharp
using BmSDK.Framework;

private bool featureEnabled = false;

public override void OnKeyDown(Keys key)
{
    if (key == Keys.F8)
    {
        featureEnabled = !featureEnabled;
        Log($"Feature: {(featureEnabled ? "ON" : "OFF")}");
    }
}

public override void OnTick()
{
    if (featureEnabled)
    {
        // Feature logic
    }
}
```

### Cooldown Timer
```csharp
using BmSDK.Framework;

private float cooldown = 0f;

public override void OnTick()
{
    if (cooldown > 0f)
    {
        cooldown -= Game.GetDeltaTime();
    }
}

public override void OnKeyDown(Keys key)
{
    if (key == Keys.F9)
    {
        if (cooldown <= 0f)
        {
            // Perform action
            Log("Action executed!");
            cooldown = 3.0f; // 3 second cooldown
        }
        else
        {
            Log($"On cooldown! Wait {cooldown:F1} seconds");
        }
    }
}
```

## See Also

- [Getting Started for Script Authors](Getting-Started-for-Script-Authors)
- [Core Classes Reference](Core-Classes-Reference)
- [Common Patterns and Examples](Common-Patterns-and-Examples)
