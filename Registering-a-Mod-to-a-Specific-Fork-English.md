# Add ActLikeIt2 as a dependency and register on a specific Fork

When your mod already provides `YourAct : ActModel`, integration has three parts: a compile-time reference, a runtime dependency, and an Act registration. `ActRegistrationOptions.ActNumber` selects the Fork slot.


## 1. Add the compile-time reference

Reference the `ActLikeIt2.dll` installed by Steam Workshop directly from the `.csproj` file:

```xml
<ItemGroup>
  <Reference Include="ActLikeIt2">
    <HintPath>...steamapps\workshop\content\2868840\3788402582\ActLikeIt2.dll</HintPath>
    <Private>false</Private>
  </Reference>
</ItemGroup>
```

`2868840` is the Steam App ID for Slay the Spire 2, and `3788402582` is the Workshop item ID for ActLikeIt2. 

Replace the Steam library prefix when Steam is installed on another drive. 

`Private=false` keeps the DLL as a compile-time API reference, prevents your release package from carrying a duplicate ActLikeIt2.dll, and lets the game load the framework DLL installed by Steam Workshop.

## 2. Declare the runtime dependency

Add ActLikeIt2 to the existing `dependencies` array in your mod manifest:

```json
{
  "dependencies": [
    { "id": "ActLikeIt2", "min_version": "0.1.7" }
  ]
}
```

The loader will load ActLikeIt2 first and report a dependency error when the framework is missing or too old.

## 3. Select the target Fork

`ActNumber` is 1-based and `ActModel.Index` is 0-based. They must satisfy `ActNumber == YourAct.Index + 1`.

| `ActNumber` | `YourAct.Index` | Fork location |
| --- | --- | --- |
| `1` | `0` | The Fork shown when entering Act 1 |
| `2` | `1` | The Fork shown when entering Act 2 |
| `3` | `2` | The Fork shown when entering Act 3 |
| `4` | `3` | The Act 4 Fork after Act 3, including the direct victory option |
| `5` and later | `ActNumber - 1` | The matching extended-Act Fork, including the direct victory option |

Slots 1 through 3 enter directly when only one candidate exists. The Fork opens when the slot contains the run's vanilla Act and at least one registered custom Act. Slots 4 and later open the Fork whenever at least one registered candidate exists.

## 4. Register from your mod initializer

Add one registration call to your mod initializer, replace `YourAct` with your Act type, and replace `4` with the target Act number:

```csharp
using ActLikeIt2;
using MegaCrit.Sts2.Core.Modding;

namespace YourMod;

[ModInitializer(nameof(Initialize))]
public static class ModEntry
{
    public static void Initialize()
    {
        ActRegistry.Register<YourAct>(actNumber: 4);
    }
}
```

ActLikeIt2 stores the `YourAct` type and Fork configuration, then resolves the canonical model after `ModelDb.InitIds` completes. 

The registering mod needs no Harmony patch, duplicate-call guard, or ModelDb lifecycle code. 

Add the registration line to an existing `Initialize()` method when your mod already has one.

## 5. Add the Fork title and description

`ActModel.Title` reads the title from `acts.json`. Add the following entry to both `localization/eng/acts.json` and the other locale files shipped by your mod. `YOUR_ACT` must match the entry used by `YourAct.Id.Entry`:

```json
{
  "YOUR_ACT.title": "Your Fourth Act",
  "YOUR_ACT.choiceDescription": "Enter this custom Act."
}
```

Use the full registration configuration when the Fork option needs a separate description:

```csharp
using ActLikeIt2;
using MegaCrit.Sts2.Core.Localization;

ActRegistry.Register<YourAct>(new ActRegistrationOptions
{
    ActNumber = 4,
    OptionDescription = new LocString("acts", "YOUR_ACT.choiceDescription")
});
```

## 6. Control availability from run state

`IsAvailable` controls whether the candidate appears for the current run. The predicate should read only synchronized `IRunState` data so every multiplayer peer produces the same result:

```csharp
ActRegistry.Register<YourAct>(new ActRegistrationOptions
{
    ActNumber = 4,
    IsAvailable = run => run.AscensionLevel >= 10,
    OptionDescription = new LocString("acts", "YOUR_ACT.choiceDescription"),
    ForcedBossOrder =
    [
        "YOUR_FIRST_BOSS_ENCOUNTER",
        "YOUR_FINAL_BOSS_ENCOUNTER"
    ]
});
```

### Combine multiple Acts into one Fork option

Give every registration in the same Act slot the exact same non-empty `SelectionGroupId`:

```csharp
ActRegistry.Register<YourFirstAct>(new ActRegistrationOptions
{
    ActNumber = 4,
    SelectionGroupId = "YourMod.Act4Alternatives",
    OptionDescription = new LocString(
        "acts",
        "YOUR_FIRST_ACT.choiceDescription")
});

ActRegistry.Register<YourSecondAct>(new ActRegistrationOptions
{
    ActNumber = 4,
    SelectionGroupId = "YourMod.Act4Alternatives",
    OptionDescription = new LocString(
        "acts",
        "YOUR_SECOND_ACT.choiceDescription")
});
```

`SelectionGroupId` is a stable internal identifier and needs no localization entry. 

Group members must use the same `ActNumber` and the exact same `SelectionGroupId`; each member may keep its own `OptionDescription`. 

ActLikeIt2 filters unavailable members first, then uses `runState.Rng.UpFront` to preselect one remaining member. 

The Fork displays the selected Act's title and description. The log records the result:

```text
[ActLikeIt2] [Fork] Pre-rolled group 'YourMod.Act4Alternatives' to 'YOUR_FIRST_ACT' from [YOUR_FIRST_ACT,YOUR_SECOND_ACT].
```

`CustomCreateMap` may return a complete `ActMap`; returning `null` falls through to standard map generation. 

`ForcedBossOrder` lists unbeaten boss encounter `ModelId.Entry` values in priority order.

## BaseLib mods

ActLikeIt2 automatically imports BaseLib `CustomActModel` instances from `CustomContentDictionary.CustomActs` through its soft-compatibility layer. It reads BaseLib's `ActNumber()` when available and falls back to `ActModel.Index + 1`. A BaseLib mod can call `ActRegistry.Register<YourAct>(new ActRegistrationOptions { ... })` when it needs `OptionDescription`, `SelectionGroupId`, `IsAvailable`, a custom map, or forced boss order.
