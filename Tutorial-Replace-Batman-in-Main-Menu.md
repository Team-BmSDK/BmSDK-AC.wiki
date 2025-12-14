## Tutorial: Replace Batman in Main Menu

In this tutorial, you'll learn how to swap the player character from Batman to another playable character (like Catwoman, Robin, or Nightwing) when you press a key.

## What You'll Learn

- How to work with the player controller
- How to load packages (game assets)
- How to switch player characters
- How to spawn actors

## Prerequisites

Before starting this tutorial, make sure you've read the [Getting Started for Script Authors](Getting-Started-for-Script-Authors) guide and have BmSDK installed.

## Understanding Character Switching

In Batman: Arkham City, character switching involves several steps:

1. Loading the character's package files (assets)
2. Creating a spawn point for the new character
3. Using the game's character switch system
4. Restarting the player with the new character

## Step 1: Create the Script File

Create a new file called `CharacterSwitcher.cs` in your `BmGame/Scripts` folder.

## Step 2: Basic Structure with Available Characters

Let's start by defining the available characters:

```csharp
using BmSDK.Framework;
using BmSDK.Engine;
using BmSDK.BmGame;

public class CharacterSwitcher : Script
{
    private int currentCharacterIndex = 0;

    // List of available characters
    private readonly RPlayerController.FPlayableCharacterItem[] characters = new[]
    {
        new RPlayerController.FPlayableCharacterItem { BaseId = 0, Name = "Batman" },
        new RPlayerController.FPlayableCharacterItem { BaseId = 0, Name = "Batman_Beyond" },
        new RPlayerController.FPlayableCharacterItem { BaseId = 0, Name = "Batman_Year_One" },
        new RPlayerController.FPlayableCharacterItem { BaseId = 1, Name = "Catwoman" },
        new RPlayerController.FPlayableCharacterItem { BaseId = 2, Name = "Robin" },
        new RPlayerController.FPlayableCharacterItem { BaseId = 3, Name = "NightWing" },
        new RPlayerController.FPlayableCharacterItem { BaseId = -1, Name = "BruceWayne" }
    };

    public override void OnInit()
    {
        Log("Character Switcher loaded! Press F3 to switch characters.");
    }
}
```

## Step 3: Add the Character Switch Method

Now let's add the method that actually switches the character:

```csharp
using BmSDK.Framework;
using BmSDK.Engine;
using BmSDK.BmGame;

public class CharacterSwitcher : Script
{
    private int currentCharacterIndex = 0;

    // List of available characters
    private readonly RPlayerController.FPlayableCharacterItem[] characters = new[]
    {
        new RPlayerController.FPlayableCharacterItem { BaseId = 0, Name = "Batman" },
        new RPlayerController.FPlayableCharacterItem { BaseId = 0, Name = "Batman_Beyond" },
        new RPlayerController.FPlayableCharacterItem { BaseId = 0, Name = "Batman_Year_One" },
        new RPlayerController.FPlayableCharacterItem { BaseId = 1, Name = "Catwoman" },
        new RPlayerController.FPlayableCharacterItem { BaseId = 2, Name = "Robin" },
        new RPlayerController.FPlayableCharacterItem { BaseId = 3, Name = "NightWing" },
        new RPlayerController.FPlayableCharacterItem { BaseId = -1, Name = "BruceWayne" }
    };

    public override void OnInit()
    {
        Log("Character Switcher loaded! Press F3 to switch characters.");
    }

    private void SwitchToCharacter(RPlayerController.FPlayableCharacterItem character)
    {
        var playerPawn = Game.GetPlayerPawn();
        var playerController = Game.GetPlayerController();

        // Step 1: Load required packages for the character
        LoadCharacterPackages(character);

        // Step 2: Create a spawn point at the current player location
        var spawnPoint = Game.SpawnActor<PlayerStart>(
            playerPawn.Location,
            playerPawn.Rotation
        );

        // Step 3: Create the character switch action
        var switchAction = new RSeqAct_SwitchPlayerCharacter(Game.GetWorldInfo());
        switchAction.CharacterName = character.Name;
        switchAction.PlayerStartPoint = spawnPoint;

        // Step 4: Load the character into the game
        Game.GetGameInfo().LoadPC("Playable_" + character.Name);

        // Step 5: Prepare for the switch
        playerController.PrepareForPlayerSwitch();

        // Step 6: Execute the switch
        switchAction.RestartPlayer(playerController);

        Log($"Switched to {character.Name}!");
    }

    private void LoadCharacterPackages(RPlayerController.FPlayableCharacterItem character)
    {
        // Load base character package based on BaseId
        switch (character.BaseId)
        {
            case -1: Game.LoadPackage("Playable_BruceWayne_SF"); break;
            case 0: Game.LoadPackage("Playable_Batman_SF"); break;
            case 1: Game.LoadPackage("Playable_Catwoman_SF"); break;
            case 2: Game.LoadPackage("Playable_Robin_SF"); break;
            case 3: Game.LoadPackage("Playable_Nightwing_SF"); break;
            case 4: Game.LoadPackage("Playable_Joker_SF"); break;
        }

        // Load specific skin package
        string packageName = character.Name.ToString().Contains("_")
            ? $"Playable_{character.Name}_SF"
            : $"Playable_{character.Name}_Std_SF";

        Game.LoadPackage(packageName);

        Log($"Loaded packages for {character.Name}");
    }
}
```

## Step 4: Add Key Handling

Finally, add keyboard input to trigger the character switch:

```csharp
public override void OnKeyDown(ConsoleKey key)
{
    if (key == ConsoleKey.F3)
    {
        // Cycle to next character
        currentCharacterIndex = (currentCharacterIndex + 1) % characters.Length;
        var nextCharacter = characters[currentCharacterIndex];

        Log($"Switching to {nextCharacter.Name}...");
        SwitchToCharacter(nextCharacter);
    }
}
```

## Complete Script

Here's the complete script:

```csharp
using BmSDK.Framework;
using BmSDK.Engine;
using BmSDK.BmGame;

public class CharacterSwitcher : Script
{
    private int currentCharacterIndex = 0;

    // List of available characters
    private readonly RPlayerController.FPlayableCharacterItem[] characters = new[]
    {
        new RPlayerController.FPlayableCharacterItem { BaseId = 0, Name = "Batman" },
        new RPlayerController.FPlayableCharacterItem { BaseId = 0, Name = "Batman_Beyond" },
        new RPlayerController.FPlayableCharacterItem { BaseId = 0, Name = "Batman_Year_One" },
        new RPlayerController.FPlayableCharacterItem { BaseId = 1, Name = "Catwoman" },
        new RPlayerController.FPlayableCharacterItem { BaseId = 2, Name = "Robin" },
        new RPlayerController.FPlayableCharacterItem { BaseId = 3, Name = "NightWing" },
        new RPlayerController.FPlayableCharacterItem { BaseId = -1, Name = "BruceWayne" }
    };

    public override void OnInit()
    {
        Log("Character Switcher loaded! Press F3 to switch characters.");
        Log($"Available characters: {characters.Length}");
    }

    public override void OnKeyDown(ConsoleKey key)
    {
        if (key == ConsoleKey.F3)
        {
            // Cycle to next character
            currentCharacterIndex = (currentCharacterIndex + 1) % characters.Length;
            var nextCharacter = characters[currentCharacterIndex];

            Log($"Switching to {nextCharacter.Name}...");
            SwitchToCharacter(nextCharacter);
        }
    }

    private void SwitchToCharacter(RPlayerController.FPlayableCharacterItem character)
    {
        var playerPawn = Game.GetPlayerPawn();
        var playerController = Game.GetPlayerController();

        // Step 1: Load required packages for the character
        LoadCharacterPackages(character);

        // Step 2: Create a spawn point at the current player location
        var spawnPoint = Game.SpawnActor<PlayerStart>(
            playerPawn.Location,
            playerPawn.Rotation
        );

        // Step 3: Create the character switch action
        var switchAction = new RSeqAct_SwitchPlayerCharacter(Game.GetWorldInfo());
        switchAction.CharacterName = character.Name;
        switchAction.PlayerStartPoint = spawnPoint;

        // Step 4: Load the character into the game
        Game.GetGameInfo().LoadPC("Playable_" + character.Name);

        // Step 5: Prepare for the switch
        playerController.PrepareForPlayerSwitch();

        // Step 6: Execute the switch
        switchAction.RestartPlayer(playerController);

        Log($"Switched to {character.Name}!");
    }

    private void LoadCharacterPackages(RPlayerController.FPlayableCharacterItem character)
    {
        // Load base character package based on BaseId
        switch (character.BaseId)
        {
            case -1: Game.LoadPackage("Playable_BruceWayne_SF"); break;
            case 0: Game.LoadPackage("Playable_Batman_SF"); break;
            case 1: Game.LoadPackage("Playable_Catwoman_SF"); break;
            case 2: Game.LoadPackage("Playable_Robin_SF"); break;
            case 3: Game.LoadPackage("Playable_Nightwing_SF"); break;
            case 4: Game.LoadPackage("Playable_Joker_SF"); break;
        }

        // Load specific skin package
        string packageName = character.Name.ToString().Contains("_")
            ? $"Playable_{character.Name}_SF"
            : $"Playable_{character.Name}_Std_SF";

        Game.LoadPackage(packageName);

        Log($"Loaded packages for {character.Name}");
    }
}
```

## Testing Your Script

1. Save the script as `CharacterSwitcher.cs` in your `BmGame/Scripts` folder
2. Launch Batman: Arkham City
3. Start a game or load a save
4. Press F3 to cycle through characters
5. Each press of F3 will switch to the next character in the list

## Understanding the Code

### Character Structure
```csharp
new RPlayerController.FPlayableCharacterItem { BaseId = 0, Name = "Batman" }
```
- `BaseId`: Identifies the character type (-1=Bruce Wayne, 0=Batman, 1=Catwoman, 2=Robin, 3=Nightwing)
- `Name`: The specific character variant (e.g., "Batman_Beyond", "Catwoman_Animated")

### Package Loading
```csharp
Game.LoadPackage("Playable_Batman_SF");
```
This loads the game assets (models, textures, animations) for the character. You must load both the base character package and the specific skin package.

### Character Switching Steps
1. **Load packages**: Load the character's asset files
2. **Create spawn point**: Determine where the new character will appear
3. **Prepare switch**: Call `PrepareForPlayerSwitch()` to set up the transition
4. **Execute switch**: Use `RSeqAct_SwitchPlayerCharacter` to perform the actual switch

## Available Characters

Here are the available characters you can use:

### Batman Variants (BaseId = 0)
- `Batman` - Default Batman
- `Batman_Year_One` - Year One skin
- `Batman_Earth1` - Earth One skin
- `Batman_Beyond` - Batman Beyond skin
- `Batman_Seventies` - 1970s skin
- `Batman_Corps` - Batman Corps skin
- `Batman_Inc` - Batman Inc skin

### Other Characters
- `Catwoman` (BaseId = 1) - Catwoman
- `Catwoman_Animated` (BaseId = 1) - Animated Series Catwoman
- `Robin` (BaseId = 2) - Robin
- `Robin_Animated` (BaseId = 2) - Animated Series Robin
- `NightWing` (BaseId = 3) - Nightwing
- `NightWing_Animated` (BaseId = 3) - Animated Series Nightwing
- `BruceWayne` (BaseId = -1) - Bruce Wayne in a suit

## Common Issues

### Game crashes when switching
Make sure you're in actual gameplay, not in a menu, cutscene, or special sequence.

### Character doesn't appear correctly
Ensure both the base package and skin package are loaded before calling `RestartPlayer()`.

### Can't switch to certain characters
Some characters may only be available if you have the corresponding DLC installed.

## Variations and Extensions

### Switch to a Specific Character
```csharp
public override void OnKeyDown(ConsoleKey key)
{
    if (key == ConsoleKey.F3)
    {
        // Always switch to Catwoman
        var catwoman = new RPlayerController.FPlayableCharacterItem
        {
            BaseId = 1,
            Name = "Catwoman"
        };
        SwitchToCharacter(catwoman);
    }
}
```

### Random Character Selection
```csharp
public override void OnKeyDown(ConsoleKey key)
{
    if (key == ConsoleKey.F3)
    {
        // Switch to a random character
        var random = new Random();
        var randomCharacter = characters[random.Next(characters.Length)];
        SwitchToCharacter(randomCharacter);
    }
}
```

### Display Current Character Name
```csharp
public override void OnKeyDown(ConsoleKey key)
{
    if (key == ConsoleKey.F4)
    {
        var currentCharacter = characters[currentCharacterIndex];
        Game.GetConsole().ConsoleCommand($"say Current: {currentCharacter.Name}");
    }
}
```

## Next Steps

- Learn about spawning enemies in [Common Patterns and Examples](Common-Patterns-and-Examples)
- Explore more CheatManager methods in the [Core Classes Reference](Core-Classes-Reference)
- Study the [CHAOS Script](https://github.com/TheIceMage/BatmanAC-CHAOS/blob/main/BmGame/Scripts/CHAOSScript.cs) for advanced character manipulation
