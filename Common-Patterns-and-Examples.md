## Common Patterns and Examples

This page contains common patterns, code snippets, and techniques you'll use when writing BmSDK scripts.

## Table of Contents

- [Player Manipulation](#player-manipulation)
- [Spawning Actors](#spawning-actors)
- [Timers and Delays](#timers-and-delays)
- [Console Commands](#console-commands)
- [Physics and Movement](#physics-and-movement)
- [Script Components](#script-components)
- [Finding Objects](#finding-objects)

## Player Manipulation

### Get Player Position
```csharp
var player = Game.GetPlayerPawn();
var position = player.Location;
Log($"Player is at: X={position.X}, Y={position.Y}, Z={position.Z}");
```

### Teleport Player
```csharp
var player = Game.GetPlayerPawn();
var newPosition = new GameObject.FVector(1000.0f, 2000.0f, 100.0f);
player.SetLocation(newPosition);
```

### Rotate Player
```csharp
var player = Game.GetPlayerPawn();
// Rotate 90 degrees (16384 units = 90 degrees in Unreal rotation)
var newRotation = new GameObject.FRotator(0, 16384, 0);
player.SetRotation(newRotation);
```

### Teleport Player to Camera View
```csharp
var controller = Game.GetPlayerController();
var viewTarget = controller.ViewTarget;
var player = Game.GetPlayerPawn();

if (viewTarget != null)
{
    player.SetLocation(viewTarget.Location);
}
```

### Get Player Health
```csharp
var player = Game.GetPlayerPawn();
var health = player.Health;
var maxHealth = player.HealthMax;
Log($"Health: {health}/{maxHealth}");
```

### Set Player Invincible
```csharp
Game.GetCheatManager().God();
Log("God mode toggled!");
```

## Spawning Actors

### Spawn an Actor at Player Location
```csharp
var player = Game.GetPlayerPawn();
var actor = Game.SpawnActor<Actor>(
    Location: player.Location,
    Rotation: player.Rotation
);
```

### Spawn a Character/Enemy
```csharp
var position = new GameObject.FVector(1000, 2000, 100);
var rotation = new GameObject.FRotator(0, 0, 0);

var enemy = Game.SpawnCharacter<RBMPawnAI, RCharacter>(position, rotation);
if (enemy != null)
{
    Log("Enemy spawned!");
}
```

### Spawn Actor in Front of Player
```csharp
var player = Game.GetPlayerPawn();
var controller = Game.GetPlayerController();

// Get the direction the player is facing
var rotation = controller.Rotation;

// Calculate position 500 units in front
float distance = 500.0f;
float yawRadians = rotation.Yaw * (Math.PI / 32768.0f); // Convert Unreal units to radians

var spawnLocation = new GameObject.FVector(
    player.Location.X + (float)(Math.Cos(yawRadians) * distance),
    player.Location.Y + (float)(Math.Sin(yawRadians) * distance),
    player.Location.Z
);

var actor = Game.SpawnActor<Actor>(
    Location: spawnLocation,
    Rotation: rotation
);
```

## Timers and Delays

### Simple Timer
```csharp
public class TimerScript : Script
{
    private float timer = 0f;
    private const float INTERVAL = 5.0f; // 5 seconds

    public override void OnTick()
    {
        timer += Game.GetDeltaTime();

        if (timer >= INTERVAL)
        {
            timer = 0f;
            Log("Timer triggered!");
            // Do something every 5 seconds
        }
    }
}
```

### Countdown Timer
```csharp
public class CountdownScript : Script
{
    private float timeRemaining = 60.0f; // 60 seconds
    private bool isActive = true;

    public override void OnTick()
    {
        if (!isActive) return;

        timeRemaining -= Game.GetDeltaTime();

        if (timeRemaining <= 0f)
        {
            timeRemaining = 0f;
            isActive = false;
            Log("Countdown finished!");
        }
    }

    public override void OnKeyDown(ConsoleKey key)
    {
        if (key == ConsoleKey.F5)
        {
            // Reset timer
            timeRemaining = 60.0f;
            isActive = true;
            Log("Countdown reset!");
        }
    }
}
```

### Delayed Action
```csharp
public class DelayedActionScript : Script
{
    private float? actionTime = null;

    public override void OnKeyDown(ConsoleKey key)
    {
        if (key == ConsoleKey.F6)
        {
            // Schedule action for 3 seconds from now
            actionTime = Game.GetWorldInfo().TimeSeconds + 3.0f;
            Log("Action scheduled for 3 seconds from now...");
        }
    }

    public override void OnTick()
    {
        if (actionTime.HasValue && Game.GetWorldInfo().TimeSeconds >= actionTime.Value)
        {
            Log("Delayed action executing!");
            // Perform your action here
            actionTime = null; // Clear the scheduled time
        }
    }
}
```

## Console Commands

### Execute Console Command
```csharp
Game.GetConsole().ConsoleCommand("god");
```

### Display In-Game Message
```csharp
Game.GetConsole().ConsoleCommand("say Hello World!");
```

### Slow Motion
```csharp
// Half speed
Game.GetCheatManager().Slomo(0.5f);

// Normal speed
Game.GetCheatManager().Slomo(1.0f);

// Double speed
Game.GetCheatManager().Slomo(2.0f);
```

### Teleport to Specific Location
```csharp
// Note: You can use the console to teleport
Game.GetConsole().ConsoleCommand("teleport 1000 2000 300");
```

## Physics and Movement

### Enable Flight Mode
```csharp
Game.GetCheatManager().Fly();
Log("Flight enabled!");
```

### Disable Flight Mode
```csharp
Game.GetCheatManager().Walk();
Log("Flight disabled!");
```

### Change Player Velocity
```csharp
var player = Game.GetPlayerPawn();
player.Velocity = new GameObject.FVector(1000.0f, 0.0f, 500.0f);
```

### Make Player Jump
```csharp
var player = Game.GetPlayerPawn();
player.Velocity = new GameObject.FVector(
    player.Velocity.X,
    player.Velocity.Y,
    800.0f // Upward velocity
);
```

### Apply Gravity Changes
```csharp
var worldInfo = Game.GetWorldInfo();
worldInfo.WorldGravityZ = -520.0f; // Default gravity
// worldInfo.WorldGravityZ = -100.0f; // Low gravity
// worldInfo.WorldGravityZ = -2000.0f; // High gravity
```

## Script Components

Script components are objects that can be attached to actors to extend their functionality.

### Create a Custom Component
```csharp
public class MyComponent : ScriptComponent
{
    public override void OnTick()
    {
        // Called every frame while attached
    }

    public override void OnAttached(Actor owner)
    {
        base.OnAttached(owner);
        Log($"Component attached to {owner}");
    }

    public override void OnDetached()
    {
        Log("Component detached");
        base.OnDetached();
    }
}
```

### Attach Component to Player
```csharp
var player = Game.GetPlayerPawn();
var component = new MyComponent();
player.ScriptComponents.Add(component);
component.OnAttached(player);
```

### Remove Component from Player
```csharp
var player = Game.GetPlayerPawn();
foreach (var component in player.ScriptComponents.ToList())
{
    if (component is MyComponent)
    {
        component.OnDetached();
        player.ScriptComponents.Remove(component);
    }
}
```

## Finding Objects

### Find Object by Path
```csharp
// Find a specific actor in the level
var actor = Game.FindObject<Actor>("TheWorld.PersistentLevel.StaticMeshActor_42");
if (actor != null)
{
    Log($"Found actor at: {actor.Location.X}, {actor.Location.Y}, {actor.Location.Z}");
}
```

### Load a Package
```csharp
// Load a game package (for custom content or DLC)
var package = Game.LoadPackage("MyCustomContent.upk");
if (package != null)
{
    Log("Package loaded successfully!");
}
```

## Random Number Generation

### Random Integer
```csharp
var random = new Random();
var randomNumber = random.Next(1, 11); // Random number between 1 and 10
Log($"Random number: {randomNumber}");
```

### Random Float
```csharp
var random = new Random();
var randomFloat = (float)random.NextDouble(); // 0.0 to 1.0
Log($"Random float: {randomFloat}");
```

### Random Element from Array
```csharp
var items = new[] { "Item1", "Item2", "Item3", "Item4" };
var random = new Random();
var randomItem = items[random.Next(items.Length)];
Log($"Random item: {randomItem}");
```

## Multiple Key Combinations

### Detect Multiple Keys
```csharp
public class MultiKeyScript : Script
{
    private bool isCtrlPressed = false;

    public override void OnKeyDown(ConsoleKey key)
    {
        // Track modifier keys
        if (key == ConsoleKey.LeftCtrl || key == ConsoleKey.RightCtrl)
        {
            isCtrlPressed = true;
        }

        // Ctrl + T combination
        if (isCtrlPressed && key == ConsoleKey.T)
        {
            Log("Ctrl+T pressed!");
        }
    }

    // Note: OnKeyUp doesn't exist in BmSDK, so we can't track key releases
    // For complex key combinations, you may need to use a different approach
}
```

## Error Handling

### Safe Object Access
```csharp
try
{
    var player = Game.GetPlayerPawn();
    var position = player.Location;
    Log($"Player position: {position.X}, {position.Y}, {position.Z}");
}
catch (Exception ex)
{
    Log($"Error accessing player: {ex.Message}");
}
```

### Null Checking
```csharp
var actor = Game.FindObject<Actor>("TheWorld.PersistentLevel.SomeActor");
if (actor != null)
{
    // Safe to use actor
    Log($"Actor found: {actor.Location}");
}
else
{
    Log("Actor not found!");
}
```

## Advanced Patterns

### Effect System (inspired by CHAOS script)
```csharp
public abstract class Effect
{
    public string Name { get; set; }
    public float Duration { get; set; }
    public bool IsActive { get; set; }
    public float ElapsedTime { get; set; }

    public abstract void Start();
    public abstract void Update(float deltaTime);
    public abstract void End();
}

public class SpeedBoostEffect : Effect
{
    public SpeedBoostEffect()
    {
        Name = "Speed Boost";
        Duration = 10.0f;
    }

    public override void Start()
    {
        Game.GetCheatManager().Slomo(2.0f);
        IsActive = true;
        ElapsedTime = 0f;
    }

    public override void Update(float deltaTime)
    {
        ElapsedTime += deltaTime;
        if (ElapsedTime >= Duration)
        {
            End();
        }
    }

    public override void End()
    {
        Game.GetCheatManager().Slomo(1.0f);
        IsActive = false;
    }
}

public class EffectManagerScript : Script
{
    private List<Effect> activeEffects = new List<Effect>();

    public override void OnKeyDown(ConsoleKey key)
    {
        if (key == ConsoleKey.F7)
        {
            var effect = new SpeedBoostEffect();
            effect.Start();
            activeEffects.Add(effect);
        }
    }

    public override void OnTick()
    {
        float deltaTime = Game.GetDeltaTime();

        // Update all active effects
        foreach (var effect in activeEffects.ToList())
        {
            if (effect.IsActive)
            {
                effect.Update(deltaTime);
            }
            else
            {
                activeEffects.Remove(effect);
            }
        }
    }
}
```

### State Machine Pattern
```csharp
public enum PlayerState
{
    Normal,
    Flying,
    Ghost,
    GodMode
}

public class StateMachineScript : Script
{
    private PlayerState currentState = PlayerState.Normal;

    public override void OnKeyDown(ConsoleKey key)
    {
        switch (key)
        {
            case ConsoleKey.F1:
                SetState(PlayerState.Flying);
                break;
            case ConsoleKey.F2:
                SetState(PlayerState.Ghost);
                break;
            case ConsoleKey.F3:
                SetState(PlayerState.GodMode);
                break;
            case ConsoleKey.F4:
                SetState(PlayerState.Normal);
                break;
        }
    }

    private void SetState(PlayerState newState)
    {
        // Exit current state
        ExitState(currentState);

        // Change state
        currentState = newState;

        // Enter new state
        EnterState(currentState);

        Log($"State changed to: {currentState}");
    }

    private void EnterState(PlayerState state)
    {
        switch (state)
        {
            case PlayerState.Flying:
                Game.GetCheatManager().Fly();
                break;
            case PlayerState.Ghost:
                Game.GetCheatManager().Ghost();
                break;
            case PlayerState.GodMode:
                Game.GetCheatManager().God();
                break;
            case PlayerState.Normal:
                // Do nothing, already exited other states
                break;
        }
    }

    private void ExitState(PlayerState state)
    {
        switch (state)
        {
            case PlayerState.Flying:
            case PlayerState.Ghost:
                Game.GetCheatManager().Walk();
                break;
            case PlayerState.GodMode:
                Game.GetCheatManager().God(); // Toggle off
                break;
        }
    }
}
```

## See Also

- [Getting Started for Script Authors](Getting-Started-for-Script-Authors)
- [Core Classes Reference](Core-Classes-Reference)
- [Tutorial: Toggle Ghost Mode](Tutorial-Toggle-Ghost-Mode)
- [Tutorial: Replace Batman in Main Menu](Tutorial-Replace-Batman-in-Main-Menu)
- [CHAOS Script Example](https://github.com/TheIceMage/BatmanAC-CHAOS/blob/main/BmGame/Scripts/CHAOSScript.cs)
