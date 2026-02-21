In script modding, you often want to **override in-game behavior** rather than add code at specific entry points. This is what BmSDK's redirect API is for. It allows scripts to detour UFunctions, add custom behavior, and optionally call the base implementation.

We differentiate between two types of redirects: **global** and **local** (sometimes called conditional). Global redirects apply globally and unconditionally to _all objects of a specific in-game type_. Local redirects are _specific to a ScriptComponent_. If the component is attached to an Actor, the detour will apply; otherwise, the default behavior will run.

## Global redirectors
You can define global redirects using two methods: The `RedirectAttribute` and `Game.SetFunctionRedirect()`. We recommend defaulting to the RedirectAttribute because it requires less boilerplate code and lets BmSDK manage the registration and updating on script reload for you.

### RedirectAttribute
This is an example of a global redirect through RedirectAttribute:
```csharp
// The class doesn't have to be static but this pattern is nice for grouping
static class GlobalRedirects
{
    // The function must be static
    [Redirect(typeof(RGameRI), nameof(RGameRI.GetDifficulty))]
    static int GetDifficultyRedirect(RGameRI self)
    {
        if (Game.GetGameInfo().bStoryDLC)
        {
            return (int)RPersistentOptions.DifficultyLevels.Difficulty_Hard;
        }

        return self.GetDifficulty();
    }
}
```
This function overrides the internal mechanism for determining the difficulty. Usually the game hard-codes the difficulty of the Harley Quinn's Revenge DLC to Normal. The redirect, however, checks if the game is in the PDLC (`RGameInfo.bStoryDLC`) in which case it returns the Hard difficulty. Otherwise, the default implementation takes over.

### Game.SetFunctionRedirect
This is how it would look using `Game.SetFunctionRedirect()`:
```csharp
[Script]
public class RedirectTestScript : Script
{
    // Doesn't have to be static because we manually register
    int GetDifficultyRedirect(RGameRI self)
    {
        if (Game.GetGameInfo().bStoryDLC)
        {
            return (int)RPersistentOptions.DifficultyLevels.Difficulty_Hard;
        }

        return self.GetDifficulty();
    }

    public override void Main()
    {
        Game.SetFunctionRedirect(
            typeof(RGameRI),
            nameof(RGameRI.GetDifficulty),
            GetDifficultyRedirect);
    }

    public override void OnLoad() => Main();
}
```
You could replace the delegate with a lambda:
```csharp
// In Main()
Game.SetFunctionRedirect(
    typeof(RGameRI),
    nameof(RGameRI.GetDifficulty),
    // Lambda/anonymous function
    (RGameRI self) =>
    {
        if (Game.GetGameInfo().bStoryDLC)
        {
            return (int)RPersistentOptions.DifficultyLevels.Difficulty_Hard;
        }
        return self.GetDifficulty();
    });
}

// OnLoad override...
```

### Similarities and differences between both
Both the `RedirectAttribute` `Game.`