## Core Classes Reference

This page documents the core classes you'll interact with when writing BmSDK scripts.

## Game Static Class

The `Game` class is defined in `BmSDK.Framework` and provides static methods to access various game systems. This is your primary interface to the game.

**Location**: `src/BmSDK/Framework/Game.cs:7`

### Player Access Methods

#### GetPlayerController(int controllerId = 0)
Gets the player controller belonging to the local player.

```csharp
var controller = Game.GetPlayerController();
```

**Returns**: `RPlayerController` - The player's controller object

#### GetPlayerPawn(int controllerId = 0)
Gets the pawn (character) currently possessed by the local player controller.

```csharp
var player = Game.GetPlayerPawn();
var position = player.Location;
```

**Returns**: `RPawn` - The player's pawn object

**Throws**: Exception if the controller is not possessing a pawn

### Game System Access Methods

#### GetCheatManager()
Gets or creates the cheat manager owned by the local player controller. The cheat manager provides access to debug commands.

```csharp
var cheatManager = Game.GetCheatManager();
cheatManager.Ghost();  // Toggle ghost mode
cheatManager.God();    // Toggle god mode
cheatManager.Fly();    // Enable flight
cheatManager.Walk();   // Disable flight/ghost
```

**Returns**: `RCheatManager` - The cheat manager object

**Common CheatManager Methods**:
- `Ghost()` - Toggle ghost mode (walk through walls)
- `Walk()` - Disable ghost/fly mode
- `Fly()` / `Flight()` - Enable flight mode
- `God()` - Toggle god mode (invincibility)

#### GetWorldInfo()
Gets the world info object for the currently-loaded world.

```csharp
var worldInfo = Game.GetWorldInfo();
```

**Returns**: `WorldInfo` - The world info object

#### GetGameInfo()
Gets the game info object for the currently-loaded world.

```csharp
var gameInfo = Game.GetGameInfo();
```

**Returns**: `RGameInfo` - The game info object

#### GetGameRI()
Gets the replication info object for the currently-loaded world.

```csharp
var gameRI = Game.GetGameRI();
```

**Returns**: `RGameRI` - The game replication info object

#### GetPersistentData()
Gets the persistent data object for the currently-loaded world.

```csharp
var persistentData = Game.GetPersistentData();
```

**Returns**: `RPersistentData` - The persistent data object

### Engine Access Methods

#### GetEngine()
Gets the global engine object.

```csharp
var engine = Game.GetEngine();
```

**Returns**: `GameEngine` - The game engine object

#### GetGameViewportClient()
Gets the global viewport client object.

```csharp
var viewport = Game.GetGameViewportClient();
```

**Returns**: `RGFxGameViewportClient` - The viewport client object

#### GetConsole()
Gets the global console object. Useful for executing console commands.

```csharp
var console = Game.GetConsole();
console.ConsoleCommand("say Hello!");
```

**Returns**: `_Console` - The console object

#### GetDeltaTime()
Gets the time in seconds since the last world tick. Use this in `OnTick()` for frame-rate independent timing.

```csharp
public override void OnTick()
{
    float deltaTime = Game.GetDeltaTime();
    timer += deltaTime;
}
```

**Returns**: `float` - Time in seconds since last frame

### Object Management Methods

#### FindObject<T>(string pathName)
Finds and returns the object with the given path. Returns null if the object hasn't been loaded yet.

```csharp
var obj = Game.FindObject<Actor>("TheWorld.PersistentLevel.MyActor");
```

**Type Parameter**: `T` - The type of object to find (must inherit from `GameObject`)

**Parameters**:
- `pathName` (string) - The full path to the object

**Returns**: `T?` - The object if found, null otherwise

**Example**:
```csharp
// Find a specific mesh
var mesh = Game.FindObject<StaticMeshActor>("TheWorld.PersistentLevel.StaticMeshActor_42");
```

#### SpawnActor<T>(...)
Spawns a new actor of the given type.

```csharp
var actor = Game.SpawnActor<MyActorType>(
    Location: new GameObject.FVector(100, 200, 300),
    Rotation: new GameObject.FRotator(0, 0, 0)
);
```

**Type Parameter**: `T` - The type of actor to spawn

**Parameters**:
- `Location` (FVector) - The spawn location (default: origin)
- `Rotation` (FRotator) - The spawn rotation (default: zero rotation)
- `Template` (Actor?) - Template actor to copy properties from (default: null)
- `Owner` (GameObject?) - The owner of the spawned actor (default: null)
- `Instigator` (GameObject?) - The instigator (default: null)

**Returns**: `T?` - The spawned actor

#### SpawnCharacter<TPawn, TCharacter>(FVector Position, FRotator Rotation)
Spawns a new character pawn with the specified pawn and character classes.

```csharp
// Spawn a new enemy
var enemy = Game.SpawnCharacter<RBMPawnAI, RCharacter>(
    new GameObject.FVector(1000, 2000, 100),
    new GameObject.FRotator(0, 16384, 0)
);
```

**Type Parameters**:
- `TPawn` - The pawn class (must inherit from `RBMPawnAI`)
- `TCharacter` - The character class (must inherit from `RCharacter`)

**Parameters**:
- `Position` (FVector) - The spawn position
- `Rotation` (FRotator) - The spawn rotation

**Returns**: `TPawn?` - The spawned pawn

#### LoadPackage(string Filename)
Loads a package (.upk file) into memory.

```csharp
var package = Game.LoadPackage("MyCustomContent.upk");
```

**Parameters**:
- `Filename` (string) - The .upk filename to load

**Returns**: `Package?` - The loaded package, or null if loading failed

### Advanced Methods

#### SetFunctionRedirect(Type targetClass, string targetMethodName, Delegate newDelegate)
Redirects an UnrealScript function to run your own C# code instead of the original.

```csharp
// Redirect a function call
Game.SetFunctionRedirect(
    typeof(MyClass),
    "MyFunction",
    new Action(() => { Log("Function was called!"); })
);
```

**Parameters**:
- `targetClass` (Type) - The class containing the function to redirect
- `targetMethodName` (string) - The name of the function to redirect
- `newDelegate` (Delegate) - The C# delegate to run instead

## RPlayerController

The player controller handles player input and camera control.

**Common Properties**:
- `Pawn` - The pawn currently possessed by this controller
- `CheatManager` - The cheat manager for this controller

**Common Methods**:
- `ConsoleCommand(string command)` - Execute a console command

## RPawn

Represents a player or NPC character in the game.

**Common Properties**:
- `Location` (FVector) - The pawn's current position in the world
- `Rotation` (FRotator) - The pawn's current rotation
- `Controller` - The controller possessing this pawn
- `Health` - Current health value
- `HealthMax` - Maximum health value

**Common Methods**:
- `SetLocation(FVector newLocation)` - Move the pawn to a new location
- `SetRotation(FRotator newRotation)` - Set the pawn's rotation

## RCheatManager

Provides access to debug/cheat commands. This is specific to Batman: Arkham City and extends the standard UE3 CheatManager.

**Common Methods**:
- `Ghost()` - Toggle ghost mode (no collision, walk through walls)
- `Walk()` - Return to normal walking (disable ghost/fly)
- `Fly()` / `Flight()` - Enable flying mode
- `God()` - Toggle god mode (invincibility)
- `Slomo(float speed)` - Set game speed (1.0 = normal, 0.5 = half speed, 2.0 = double speed)

## WorldInfo

Contains information about the current world/level.

**Common Properties**:
- `DeltaSeconds` - Time since last tick (same as `Game.GetDeltaTime()`)
- `TimeSeconds` - Total time since level started
- `Game` - The current GameInfo object
- `GRI` - The Game Replication Info

## FVector

A 3D vector structure representing a position or direction.

**Properties**:
- `X` (float) - X coordinate
- `Y` (float) - Y coordinate
- `Z` (float) - Z coordinate

**Example**:
```csharp
var position = new GameObject.FVector(100.0f, 200.0f, 300.0f);
player.SetLocation(position);
```

## FRotator

A rotation structure using Unreal's rotation units (16384 units = 90 degrees).

**Properties**:
- `Pitch` (int) - Rotation around Y axis
- `Yaw` (int) - Rotation around Z axis
- `Roll` (int) - Rotation around X axis

**Example**:
```csharp
var rotation = new GameObject.FRotator(0, 16384, 0); // 90 degree yaw
player.SetRotation(rotation);
```

**Rotation Reference**:
- 0 units = 0 degrees
- 16384 units = 90 degrees
- 32768 units = 180 degrees
- 49152 units = 270 degrees

## See Also

- [Getting Started for Script Authors](Getting-Started-for-Script-Authors)
- [Game Class API](Game-Class-API)
- [UE3 API Reference](https://github.com/etkramer/BmSDK/blob/main/src/api-reference.json)
