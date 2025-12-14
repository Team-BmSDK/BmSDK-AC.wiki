## Game Class API

The `Game` static class is your primary interface to the Batman: Arkham City game engine. This page documents all available methods.

**Namespace**: `BmSDK.Framework`

**Source**: `src/BmSDK/Framework/Game.cs:7`

## Table of Contents

- [Player Access](#player-access)
- [Game System Access](#game-system-access)
- [Engine Access](#engine-access)
- [Object Management](#object-management)
- [Advanced Methods](#advanced-methods)

## Player Access

### GetPlayerController

```csharp
public static RPlayerController GetPlayerController(int controllerId = 0)
```

Gets the player controller belonging to the local player.

**Parameters**:
- `controllerId` (int, optional) - The controller ID (default: 0 for local player)

**Returns**: `RPlayerController` - The player controller object

**Throws**: Exception if the controller doesn't exist

**Example**:
```csharp
var controller = Game.GetPlayerController();
var rotation = controller.Rotation;
```

**Source**: `src/BmSDK/Framework/Game.cs:17`

---

### GetPlayerPawn

```csharp
public static RPawn GetPlayerPawn(int controllerId = 0)
```

Gets the pawn (character) currently possessed by the local player controller.

**Parameters**:
- `controllerId` (int, optional) - The controller ID (default: 0 for local player)

**Returns**: `RPawn` - The player's pawn object

**Throws**: Exception if the controller is not possessing a pawn

**Example**:
```csharp
var player = Game.GetPlayerPawn();
var position = player.Location;
Log($"Player at: {position.X}, {position.Y}, {position.Z}");
```

**Source**: `src/BmSDK/Framework/Game.cs:26`

---

## Game System Access

### GetCheatManager

```csharp
public static RCheatManager GetCheatManager()
```

Gets or creates the cheat manager owned by the local player controller. The cheat manager provides access to debug commands and cheats.

**Returns**: `RCheatManager` - The cheat manager object

**Example**:
```csharp
var cheatManager = Game.GetCheatManager();
cheatManager.Ghost();  // Toggle ghost mode
cheatManager.God();    // Toggle god mode
cheatManager.Fly();    // Enable flight
```

**Common RCheatManager Methods**:
- `Ghost()` - Toggle ghost mode (no collision)
- `Walk()` - Disable ghost/fly mode
- `Fly()` - Enable flight mode
- `God()` - Toggle god mode (invincibility)
- `Slomo(float speed)` - Change game speed (1.0 = normal)

**Source**: `src/BmSDK/Framework/Game.cs:35`

---

### GetWorldInfo

```csharp
public static WorldInfo GetWorldInfo()
```

Gets the world info object for the currently-loaded world.

**Returns**: `WorldInfo` - The world info object

**Example**:
```csharp
var worldInfo = Game.GetWorldInfo();
var timeSeconds = worldInfo.TimeSeconds;
var deltaSeconds = worldInfo.DeltaSeconds;
```

**Common WorldInfo Properties**:
- `DeltaSeconds` (float) - Time since last tick
- `TimeSeconds` (float) - Total time since level started
- `WorldGravityZ` (float) - Gravity strength

**Source**: `src/BmSDK/Framework/Game.cs:12`

---

### GetGameInfo

```csharp
public static RGameInfo GetGameInfo()
```

Gets the game info object for the currently-loaded world.

**Returns**: `RGameInfo` - The game info object

**Example**:
```csharp
var gameInfo = Game.GetGameInfo();
```

**Source**: `src/BmSDK/Framework/Game.cs:46`

---

### GetGameRI

```csharp
public static RGameRI GetGameRI()
```

Gets the game replication info object for the currently-loaded world.

**Returns**: `RGameRI` - The game replication info object

**Example**:
```csharp
var gameRI = Game.GetGameRI();
```

**Source**: `src/BmSDK/Framework/Game.cs:55`

---

### GetPersistentData

```csharp
public static RPersistentData GetPersistentData()
```

Gets the persistent data object for the currently-loaded world. This contains game state that persists across levels.

**Returns**: `RPersistentData` - The persistent data object

**Example**:
```csharp
var persistentData = Game.GetPersistentData();
```

**Source**: `src/BmSDK/Framework/Game.cs:64`

---

## Engine Access

### GetEngine

```csharp
public static GameEngine GetEngine()
```

Gets the global engine object.

**Returns**: `GameEngine` - The game engine object

**Example**:
```csharp
var engine = Game.GetEngine();
```

**Source**: `src/BmSDK/Framework/Game.cs:73`

---

### GetGameViewportClient

```csharp
public static RGFxGameViewportClient GetGameViewportClient()
```

Gets the global viewport client object. The viewport client manages the game's rendering viewport.

**Returns**: `RGFxGameViewportClient` - The viewport client object

**Example**:
```csharp
var viewport = Game.GetGameViewportClient();
var player = viewport.FindPlayerByControllerId(0);
```

**Source**: `src/BmSDK/Framework/Game.cs:78`

---

### GetConsole

```csharp
public static _Console GetConsole()
```

Gets the global console object. Use this to execute console commands.

**Returns**: `_Console` - The console object

**Example**:
```csharp
var console = Game.GetConsole();
console.ConsoleCommand("god");
console.ConsoleCommand("say Hello!");
```

**Common Console Commands**:
- `say <message>` - Display a message in-game
- `god` - Toggle god mode
- `ghost` - Toggle ghost mode
- `fly` - Enable flight
- `walk` - Disable flight/ghost
- `slomo <speed>` - Change game speed
- `teleport <x> <y> <z>` - Teleport to coordinates

**Source**: `src/BmSDK/Framework/Game.cs:87`

---

### GetDeltaTime

```csharp
public static float GetDeltaTime()
```

Gets the time in seconds since the last world tick. This is essential for frame-rate independent timing in `OnTick()`.

**Returns**: `float` - Time in seconds since last frame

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
        Log("One second elapsed");
    }
}
```

**Source**: `src/BmSDK/Framework/Game.cs:96`

---

## Object Management

### FindObject

```csharp
public static T? FindObject<T>(string pathName) where T : GameObject, IGameObject
```

Finds and returns the object with the given path. Returns null if the object hasn't been loaded yet (see `LoadPackage`).

**Type Parameter**:
- `T` - The type of object to find (must inherit from `GameObject`)

**Parameters**:
- `pathName` (string) - The full path to the object

**Returns**: `T?` - The object if found, null otherwise

**Example**:
```csharp
// Find a specific actor
var actor = Game.FindObject<Actor>("TheWorld.PersistentLevel.StaticMeshActor_42");
if (actor != null)
{
    Log($"Found actor at: {actor.Location}");
}

// Find a mesh
var mesh = Game.FindObject<StaticMesh>("SomePackage.SomeMesh");
```

**Source**: `src/BmSDK/Framework/Game.cs:105`

---

### SpawnActor

```csharp
public static Actor SpawnActor(
    Class Class,
    GameObject.FVector Location = default,
    GameObject.FRotator Rotation = default,
    Actor? Template = null,
    GameObject? Owner = null,
    GameObject? Instigator = null
)
```

Spawns a new actor of the given class.

**Parameters**:
- `Class` (Class) - The actor class to spawn
- `Location` (FVector, optional) - The spawn location (default: origin)
- `Rotation` (FRotator, optional) - The spawn rotation (default: zero)
- `Template` (Actor?, optional) - Template actor to copy properties from
- `Owner` (GameObject?, optional) - The owner of the spawned actor
- `Instigator` (GameObject?, optional) - The instigator

**Returns**: `Actor` - The spawned actor

**Example**:
```csharp
var location = new GameObject.FVector(1000, 2000, 300);
var rotation = new GameObject.FRotator(0, 0, 0);
var actor = Game.SpawnActor(
    SomeActorClass.StaticClass(),
    location,
    rotation
);
```

**Source**: `src/BmSDK/Framework/Game.cs:111`

---

### SpawnActor (Generic)

```csharp
public static T? SpawnActor<T>(
    GameObject.FVector Location = default,
    GameObject.FRotator Rotation = default,
    Actor? Template = null,
    GameObject? Owner = null,
    GameObject? Instigator = null
) where T : Actor, IGameObject
```

Spawns a new actor of the given type (generic version).

**Type Parameter**:
- `T` - The type of actor to spawn (must inherit from `Actor`)

**Parameters**:
- `Location` (FVector, optional) - The spawn location (default: origin)
- `Rotation` (FRotator, optional) - The spawn rotation (default: zero)
- `Template` (Actor?, optional) - Template actor to copy properties from
- `Owner` (GameObject?, optional) - The owner of the spawned actor
- `Instigator` (GameObject?, optional) - The instigator

**Returns**: `T?` - The spawned actor

**Example**:
```csharp
var player = Game.GetPlayerPawn();
var actor = Game.SpawnActor<PlayerStart>(
    Location: player.Location,
    Rotation: player.Rotation
);
```

**Source**: `src/BmSDK/Framework/Game.cs:142`

---

### SpawnCharacter

```csharp
public static TPawn? SpawnCharacter<TPawn, TCharacter>(
    GameObject.FVector Position,
    GameObject.FRotator Rotation
)
where TPawn : RBMPawnAI, IGameObject
where TCharacter : RCharacter, IGameObject
```

Spawns a new character pawn with the specified pawn and character classes. This is the proper way to spawn NPCs and enemies.

**Type Parameters**:
- `TPawn` - The pawn class (must inherit from `RBMPawnAI`)
- `TCharacter` - The character class (must inherit from `RCharacter`)

**Parameters**:
- `Position` (FVector) - The spawn position
- `Rotation` (FRotator) - The spawn rotation

**Returns**: `TPawn?` - The spawned pawn

**Example**:
```csharp
var position = new GameObject.FVector(1000, 2000, 100);
var rotation = new GameObject.FRotator(0, 16384, 0); // 90 degree rotation

var enemy = Game.SpawnCharacter<RBMPawnAI, RCharacter>(
    position,
    rotation
);

if (enemy != null)
{
    Log("Enemy spawned successfully!");
}
```

**Source**: `src/BmSDK/Framework/Game.cs:155`

---

### LoadPackage

```csharp
public static Package? LoadPackage(string Filename)
```

Loads a package (.upk file) into memory. This is necessary before you can use objects from that package.

**Parameters**:
- `Filename` (string) - The .upk filename to load (without path)

**Returns**: `Package?` - The loaded package, or null if loading failed

**Example**:
```csharp
// Load character packages
Game.LoadPackage("Playable_Catwoman_SF");
Game.LoadPackage("Playable_Catwoman_Std_SF");

// Load custom content
var package = Game.LoadPackage("MyCustomContent.upk");
if (package != null)
{
    Log("Package loaded successfully!");
}
```

**Common Packages**:
- `Playable_Batman_SF` - Batman base package
- `Playable_Catwoman_SF` - Catwoman base package
- `Playable_Robin_SF` - Robin base package
- `Playable_Nightwing_SF` - Nightwing base package

**Source**: `src/BmSDK/Framework/Game.cs:178`

---

## Advanced Methods

### SetFunctionRedirect

```csharp
public static void SetFunctionRedirect(
    Type targetClass,
    string targetMethodName,
    Delegate newDelegate
)
```

Redirects an UnrealScript function to run your own C# code instead of the original. This is an advanced feature that allows you to hook into game functions.

**Parameters**:
- `targetClass` (Type) - The class containing the function to redirect
- `targetMethodName` (string) - The name of the function to redirect
- `newDelegate` (Delegate) - The C# delegate to run instead

**Example**:
```csharp
// Redirect a function to custom C# code
Game.SetFunctionRedirect(
    typeof(SomeGameClass),
    "SomeFunction",
    new Action(() => {
        Log("Function was called!");
        // Your custom logic here
    })
);
```

**Warning**: This is an advanced feature. Incorrect use can crash the game or cause unexpected behavior.

**Source**: `src/BmSDK/Framework/Game.cs:193`

---

## Data Types

### FVector

A 3D vector structure representing a position or direction.

**Properties**:
- `X` (float) - X coordinate
- `Y` (float) - Y coordinate
- `Z` (float) - Z coordinate

**Example**:
```csharp
var position = new GameObject.FVector(100.0f, 200.0f, 300.0f);
var player = Game.GetPlayerPawn();
player.SetLocation(position);
```

---

### FRotator

A rotation structure using Unreal Engine's rotation units.

**Properties**:
- `Pitch` (int) - Rotation around Y axis
- `Yaw` (int) - Rotation around Z axis
- `Roll` (int) - Rotation around X axis

**Rotation Units**:
- 0 units = 0 degrees
- 16384 units = 90 degrees
- 32768 units = 180 degrees
- 49152 units = 270 degrees
- 65536 units = 360 degrees (full rotation)

**Example**:
```csharp
// 90 degree rotation on yaw axis
var rotation = new GameObject.FRotator(0, 16384, 0);

var player = Game.GetPlayerPawn();
player.SetRotation(rotation);
```

**Conversion**:
```csharp
// Degrees to Unreal units
float degrees = 90.0f;
int unrealUnits = (int)(degrees * 65536.0f / 360.0f);

// Unreal units to degrees
int unrealUnits = 16384;
float degrees = unrealUnits * 360.0f / 65536.0f;
```

---

## Usage Guidelines

### When to Use Which Method

**For player access**:
- Use `GetPlayerPawn()` to interact with the player character (position, health, etc.)
- Use `GetPlayerController()` for input, camera, and player state

**For game state**:
- Use `GetWorldInfo()` for timing and world properties
- Use `GetGameInfo()` for game rules and state
- Use `GetPersistentData()` for cross-level data

**For cheats/debug**:
- Use `GetCheatManager()` for all debug commands (ghost, god, fly, etc.)
- Use `GetConsole()` for executing console commands

**For spawning**:
- Use `SpawnActor<T>()` for simple actors
- Use `SpawnCharacter<TPawn, TCharacter>()` for NPCs and enemies

**For finding objects**:
- Use `FindObject<T>()` to locate existing objects by path
- Use `LoadPackage()` before trying to find objects from that package

### Error Handling

Many of these methods throw exceptions if the requested object doesn't exist. Use try-catch blocks when necessary:

```csharp
try
{
    var player = Game.GetPlayerPawn();
    // Use player...
}
catch (Exception ex)
{
    Log($"Could not get player: {ex.Message}");
}
```

### Performance Considerations

- `GetDeltaTime()`, `GetPlayerPawn()`, and `GetPlayerController()` are safe to call frequently (e.g., in `OnTick()`)
- `FindObject<T>()` can be expensive; cache results when possible
- `LoadPackage()` is expensive; only load packages once

## See Also

- [Getting Started for Script Authors](Getting-Started-for-Script-Authors)
- [Core Classes Reference](Core-Classes-Reference)
- [Script Lifecycle](Script-Lifecycle)
- [Common Patterns and Examples](Common-Patterns-and-Examples)
