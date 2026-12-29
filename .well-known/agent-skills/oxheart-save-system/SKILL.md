---
name: oxheart-save-system
description: Integrate OxHeart save slots and versioned PersistableData domains in Unity, then verify round trips and migrations with disposable test data.
---

# Save and restore game progress with OxHeart

Use the [version list](https://oxheart.moomoo.games/latest/) to select the installed release before following the links below. For older releases, replace `latest` in each guide URL with the matching minor version.

## How do I persist player state in a save slot?

1. Check the active initializer's service configuration for data persistence and inspect the slot settings in `SaveConfig`. Confirm method signatures in the installed release.
2. Reuse the project's data domain or define a serializable `PersistableData` subclass with a stable, unique `DataId`. Keep scene references out of the saved fields. Use durable identifiers for content that must be looked up after loading.
3. After services are ready, resolve `ISaveSystem`. Use `GetData<T>()` to access the registered data or create it on first use. Copy the current gameplay state into that data before writing.
4. Save to the selected slot. Check the result of loading before applying state to the scene. Reacquire the data after a successful load and refresh the UI.

For a test project with an existing `PlayerData.Health` property and a fresh test slot, exercise the synchronous API:

```csharp
var saves = ServiceLocator.Instance.Get<ISaveSystem>();
saves.GetData<PlayerData>().Health = 73;
saves.SaveGame(testSlot);
saves.GetData<PlayerData>().Health = 1;
bool loaded = saves.LoadGame(testSlot);
Debug.Assert(loaded && saves.GetData<PlayerData>().Health == 73);
```

For asynchronous calls, await completion before reading back values. Also restart Play mode and load the saved slot before writing anything. This checks that the value survived beyond the in-memory object.

## How do I keep older saves working?

Keep the same domain identifier. When the serialized structure changes, check the release's `SchemaVersion` and `RegisterDomainMigration` APIs. Exercise each supported transition against a copy of a previous-version fixture and verify both retained fields and new defaults.

For a failed load, inspect `LastLoadReport` where available. Preserve the original save and any backup while diagnosing the failure. Avoid auto-saving defaults over the slot.

[Data persistence guide](https://oxheart.moomoo.games/latest/DataPersistence/)
