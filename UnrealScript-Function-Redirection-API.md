In script modding, you often want to **override in-game behavior** rather than add code at specific entry points. This is what BmSDK's redirect API is for. It allows scripts to detour UFunctions, add custom behavior, and optionally call the base implementation.

We differentiate between two types of redirects: **global** and **local** (sometimes called conditional). Global redirects apply globally and unconditionally to _all objects of a specific in-game type_. Consequently, only they can be used to detour static function (they also support instance methods). Local redirects are _specific to a ScriptComponent_. If the component is attached to an Actor object, the detour will apply; otherwise, the default behavior will run.

You may declare multiple redirects to the same function in which case the redirectors will be queued: When the first redirect calls the base implementation, the second will be executed and so on until there are none left. Then, the vanilla function is run. If one of the redirects doesn't call the base implementation, the chain is broken and the remaining redirects won't be called. The local detours are run first, then the global ones.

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
    }
);
// OnLoad() should call Main()
```

### Similarities and differences between both
Both `RedirectAttribute` and `Game.SetFunctionRedirect()` declare global redirects. RedirectAttributes are always registered during game start up. You could run Game.SetFunctionRedirect() whenever you like but you'd usually want to use local redirects for late registration. Therefore, manual registration is done inside of `Script.Main()` for the most part.

The syntax of the detour function is mostly same for both: Keep the original return type, parameter types, and parameter order. Function name, parameter names, and access modifier do not matter. If the function is an instance method (non-static), BmSDK supplies the artificial self argument as the first parameter; it's the instance the function is called on. The main difference in the syntax is that functions which use RedirectAttribute must be static while manually registered ones can be non-static.
Putting all this together, let's tale `RGameRI.GetDifficulty()` as an example. It's function signature looks like this:
```uc
final event int GetDifficulty()
```
`final` means that no child class overrides this function and `event` changes the way the function is called internally but is not important for redirects. The important thing is that the function is not static, returns `int`, and has no parameters. This is the signature of the global redirect with the least amount of keywords:
```csharp
int GetDifficultyRedirect(RGameRI self)
```
We also return `int` but have one parameter which is the `RGameRI` object itself. If the function were static, we wouldn't need it.