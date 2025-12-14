## Script Lifecycle

This page explains the lifecycle of a BmSDK script, including when each method is called and how to use them effectively.

## Overview

Every BmSDK script inherits from the `Script` base class and can override several lifecycle methods:

1. **OnInit()** - Called once when the script is first loaded
2. **OnTick()** - Called every frame while the game is running
3. **OnKeyDown(ConsoleKey key)** - Called when a key is pressed

## Lifecycle Methods

### OnInit()

**When it's called**: Once, when your script is first loaded (typically when the game starts).

**Use cases**:
- Initialize variables
- Set up initial state
- Display welcome messages
- Perform one-time setup

**Example**:
```csharp
public override void OnInit()
{
    Log("MyScript initialized!");
    // Initialize variables
    timer = 0f;
    isActive = false;
}
```

**Important notes**:
- This is called **before** the game world is fully loaded
- Some game objects may not be available yet
- Avoid accessing player pawns or world objects here if possible
- This is NOT called every time you load a save file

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

### OnKeyDown(ConsoleKey key)

**When it's called**: Whenever a keyboard key is pressed.

**Use cases**:
- Handle player input
- Toggle features on/off
- Trigger one-time actions
- Activate cheats or debug features

**Example**:
```csharp
public override void OnKeyDown(ConsoleKey key)
{
    if (key == ConsoleKey.F5)
    {
        Log("F5 was pressed!");
        Game.GetCheatManager().Ghost();
    }
}
```

**Available keys**: You can use any key from the `ConsoleKey` enum:
- Function keys: `ConsoleKey.F1` through `ConsoleKey.F12`
- Letters: `ConsoleKey.A` through `ConsoleKey.Z`
- Numbers: `ConsoleKey.D0` through `ConsoleKey.D9`
- Numpad: `ConsoleKey.NumPad0` through `ConsoleKey.NumPad9`
- Special keys: `ConsoleKey.Spacebar`, `ConsoleKey.Enter`, `ConsoleKey.Escape`, etc.

**Important notes**:
- Key presses are detected globally, even when the game is paused or in menus
- There's no `OnKeyUp()` method to detect key releases
- Modifier keys (Ctrl, Shift, Alt) can be detected but require manual tracking

**Multiple key handling**:
```csharp
public override void OnKeyDown(ConsoleKey key)
{
    switch (key)
    {
        case ConsoleKey.F1:
            Log("F1 pressed");
            break;
        case ConsoleKey.F2:
            Log("F2 pressed");
            break;
        case ConsoleKey.G:
            Game.GetCheatManager().God();
            break;
    }
}
```

## Complete Lifecycle Example

Here's a script that demonstrates all three lifecycle methods working together:

```csharp
using BmSDK.Framework;

public class LifecycleDemo : Script
{
    // State variables
    private float timer = 0f;
    private int tickCount = 0;
    private bool isFeatureEnabled = false;

    // Called once on script load
    public override void OnInit()
    {
        Log("=== LifecycleDemo Script Loaded ===");
        Log("Press F5 to toggle the feature");
        Log("Press F6 to display stats");

        // Initialize variables
        timer = 0f;
        tickCount = 0;
        isFeatureEnabled = false;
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
    public override void OnKeyDown(ConsoleKey key)
    {
        if (key == ConsoleKey.F5)
        {
            // Toggle the feature
            isFeatureEnabled = !isFeatureEnabled;
            Log($"Feature is now: {(isFeatureEnabled ? "ENABLED" : "DISABLED")}");
        }
        else if (key == ConsoleKey.F6)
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

1. **Script is loaded** → Constructor is called (if you have one)
2. **OnInit() is called** → Perform one-time initialization
3. **Game loop begins**:
   - OnTick() is called every frame
   - OnKeyDown() is called when keys are pressed
4. **Game continues** → OnTick() and OnKeyDown() continue to be called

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

### Always Available (even in OnInit)
- `Game.GetEngine()`
- `Game.GetConsole()`

### Available After Game Starts (use in OnTick, not OnInit)
- `Game.GetWorldInfo()`
- `Game.GetPlayerController()`
- `Game.GetPlayerPawn()`
- `Game.GetGameInfo()`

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

### 1. Initialize in OnInit()
```csharp
public override void OnInit()
{
    // Set up initial state
    myTimer = 0f;
    myList = new List<string>();
    Log("Script ready!");
}
```

### 2. Use Timers in OnTick()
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

### 3. Handle Input in OnKeyDown()
```csharp
public override void OnKeyDown(ConsoleKey key)
{
    if (key == ConsoleKey.F7)
    {
        // Respond to F7 press
    }
}
```

### 4. Keep OnTick() Fast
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

### 5. Avoid Accessing Game Objects in OnInit()
```csharp
// BAD - Player might not exist yet
public override void OnInit()
{
    var player = Game.GetPlayerPawn(); // May throw exception!
}

// GOOD - Wait for first tick
private bool initialized = false;

public override void OnTick()
{
    if (!initialized)
    {
        try
        {
            var player = Game.GetPlayerPawn();
            // Now safe to use player
            initialized = true;
        }
        catch
        {
            // Not ready yet, try again next frame
            return;
        }
    }

    // Normal tick logic...
}
```

## Common Patterns

### Delayed Initialization
```csharp
private bool initialized = false;

public override void OnTick()
{
    if (!initialized)
    {
        try
        {
            // Try to access game objects
            var player = Game.GetPlayerPawn();
            var worldInfo = Game.GetWorldInfo();

            // If we got here, everything is ready
            Log("Game world is ready!");
            initialized = true;
        }
        catch
        {
            // Not ready yet, try again next frame
            return;
        }
    }

    // Normal update logic goes here
}
```

### Toggle with Key
```csharp
private bool featureEnabled = false;

public override void OnKeyDown(ConsoleKey key)
{
    if (key == ConsoleKey.F8)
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
private float cooldown = 0f;

public override void OnTick()
{
    if (cooldown > 0f)
    {
        cooldown -= Game.GetDeltaTime();
    }
}

public override void OnKeyDown(ConsoleKey key)
{
    if (key == ConsoleKey.F9)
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
