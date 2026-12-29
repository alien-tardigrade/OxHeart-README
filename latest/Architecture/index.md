---
agent:
  instructions: "Search OxHeart documentation with keywords or a question. Append &version=X.Y for a specific release."
  endpoint: "https://oxheart.moomoo.games/.well-known/search?q={query}"
  method: "GET"
  documentation: "https://oxheart.moomoo.games/search.md"
---

# OxHeart Architecture Guide

This guide explains how OxHeart is structured and the patterns you should follow when **extending** the framework in your game project.

This package-facing guide focuses on the extension patterns needed by game projects.

---

## Overview

OxHeart is built on four pillars:

| Pillar | What it means |
|--------|----------------|
| **Service Locator** | Services implement `IOxHeartService` and are accessed via `ServiceLocator.Instance.Get<T>()` |
| **ScriptableObject config** | `ServiceConfiguration` toggles services; per-service configs live in `Resources/Configs/` |
| **Phased initialization** | Core → Feature → Game → Custom → External registrars → `LateInitialize()` |
| **Event-driven communication** | Type-safe `GameEvent` bus for decoupled systems |

```csharp
// Typical game code pattern
ServiceAwaiter.WaitForServices(this, () =>
{
    var audio = ServiceLocator.Instance.Get<IAudioService>();
    var save  = ServiceLocator.Instance.Get<ISaveSystem>();
});
```

See [Service Locator](https://oxheart.moomoo.games/1.3/ServiceLocator/), [Config](https://oxheart.moomoo.games/1.3/Config/), and [Getting Started](https://oxheart.moomoo.games/1.3/GettingStarted/) for setup details.

---

## Engine internals (good to know)

These patterns govern core engine code. You rarely need to change them, but understanding them prevents confusion when reading source or debugging initialization.

### ADR-001: Defensive initialization (ResourceService)

`ResourceService.Initialize()` works **without** `ResourceManagementConfig` registered — it falls back to a 512 MB memory budget and registers all loaders. Full configuration is applied in `InitializeAsync()`.

**For you:** If ResourceService boots before your config asset is wired, that is expected — not a bug.

### ADR-002: Cache invalidation (AudioExtensions)

Static extension caches use `ServiceLocator.Instance.GetHashCode()` as a version stamp. Same singleton instance → same hash (cache hits). After domain reload, a new singleton → new hash → cache invalidates automatically.

### ADR-003: Distributed domain reload

Multiple classes reset their own static state via `[RuntimeInitializeOnLoadMethod(SubsystemRegistration)]`. There is no central coordinator — each class manages its own cleanup independently.

### ADR-004: Multi-tier audio handle tracking (AudioService)

Three collections serve different roles: `_activeHandles` (fast GUID lookup), `_persistentHandles` (survive scene changes), `_monitoredHandles` (auto-cleanup for non-looping sounds). All three are cleaned up on completion, periodic sweep, and shutdown.

### ADR-005: Fail-fast service initialization

Core service init failures throw immediately — the game cannot run without EventManager, ResourceService, etc. Custom services use graceful degradation (catch and continue).

### ADR-006: Sink-based logging (OxLogger)

`OxLogger` is a thin static facade dispatching to pluggable `ILogSink` implementations (console, file, history). Formatting and I/O live in sinks, not in `OxLogger` itself. See [Logger.md](https://oxheart.moomoo.games/1.3/Logger/).

---

## Extending OxHeart (ADR-007)

Game projects register their own services without modifying engine code.

### Three layers

1. **`IServiceRegistrar`** — auto-discovered from your game assembly; runs after all engine services init
2. **`ServiceRegistrationInfo`** — inspector-driven custom services on `ServiceConfiguration`
3. **`LateInitialize()`** — default method on `IOxHeartService`; safe to resolve cross-service dependencies

### Initialization order

```
Phase 1: Core services (Events, Pool, Time, Resources)
Phase 2: Feature services (Audio, Serialization, Save, …)
Phase 3: Game services (GameStateManager, …)
Phase 4: Custom services (ServiceConfiguration inspector list)
Phase 5: External registrars (IServiceRegistrar auto-discovery)
Phase 6: LateInitialize() on ALL registered services
```

### Rules

- Use `IServiceRegistrar` for game-specific service registration
- Specify **both** interface and implementation types in `ServiceRegistrationInfo`
- Use `LateInitialize()` when a service needs other services that may not exist during `Initialize()`
- Don't resolve other services inside `Initialize()` — use `LateInitialize()` instead
- Don't register under the implementation type only — `Get<IMyService>()` won't find it
- **You own the lifecycle of a service you register with `Register`.** The engine calls
  `Initialize()`, `LateInitialize()`, and `Shutdown()` on the services *it* creates — from
  `ServiceConfiguration` toggles, and from `ServiceRegistrationInfo` entries. A service you construct
  inside a registrar and hand to `Register` is in the locator but not in that lifecycle list, so
  implementing `Shutdown()` on it is not enough: call it yourself if it holds buffered data, open
  handles, or an SDK that needs flushing. This is why the sample calls `wallet.Initialize()`
  explicitly before registering.
- **Use `RegisterManaged` to hand that lifecycle to the engine.** `locator.RegisterManaged<T>(service)`
  registers exactly like `Register` and additionally enrols the instance, so it receives
  `LateInitialize()` — which is what makes the cross-dependency rule above work for registrar
  services — and `Shutdown()` on engine shutdown. It never calls `Initialize()`: registrars run after
  service creation, so initialize before you register either way. If it replaces a service the engine
  created, that instance is retired rather than left enrolled and unreachable.
- **Pick one owner, not both.** A service registered with `RegisterManaged` *and* wired to your own
  `Application.quitting` handler will be shut down twice. Make `Shutdown()` idempotent regardless.

### Example: IServiceRegistrar

See `Samples/Scripts/09_GameServiceRegistrarSample.cs` for a complete working example.

```csharp
public class GameServiceRegistrar : IServiceRegistrar
{
    public int Priority => 0;

    public void RegisterServices(IServiceLocator locator, ServiceConfiguration config)
    {
        var wallet = new WalletService();
        wallet.Initialize();
        locator.Register<IWalletService>(wallet);
    }
}
```

---

## Deterministic RNG (ADR-008)

Use `IRngService` for any gameplay randomness that must be reproducible (replays, tests, save/load resume).

### Rules

- Give every concern its own named stream (combat, loot, AI, map, …)
- Call `SetSeed()` once at run start; store `RngServiceSnapshot` in save data
- Use `GetStream` / `SetStream` when mutating a stream across multiple operations
- Don't use `UnityEngine.Random` for reproducible gameplay logic
- Don't share one stream between unrelated systems
- Add new streams at the **end** of your enum and never reorder it. Seeds and saved snapshots are keyed by stream position, so inserting or reordering changes every later stream's sequence and restores old saves into the wrong streams, with no error. Renaming a stream is safe.

```csharp
public enum MyStreams { Combat, Loot, Map, Ai }

_rngService.SetStreamSet(new MyStreamSet());
_rngService.SetSeed(runSeed);

int roll = _rngService.DrawInt((int)MyStreams.Loot, 1, 101);

// Save/load
var snapshot = _rngService.TakeSnapshot();
_rngService.RestoreSnapshot(loadedSnapshot);
```

**Files:** `Runtime/Scripts/Core/Rng/`

---

## Content registry (ADR-009)

`ModelDb` maps stable `ModelId` keys to canonical content objects. Registration is **explicit** at bootstrap — no reflection at runtime (IL2CPP-safe).

### Rules

- Register canonical templates once at bootstrap (`ContentBootstrap.RegisterAll()`)
- Store `ModelId` strings in save data; resolve via `ModelDb.GetByIdOrNull<T>()` on load
- Keep IDs stable after shipping — saves depend on them
- Don't save the template object itself — save the ID and re-resolve
- Don't mutate canonical instances registered in ModelDb

```csharp
ModelDb.Register(new ModelId("Enemy", "goblin"), new GoblinModel());

var template = ModelDb.Require<GoblinModel>(new ModelId("Enemy", "goblin"));
```

**Files:** `Runtime/Scripts/Runtime/Models/ModelDb.cs`, `ModelId.cs`

---

## Canonical vs mutable models (ADR-010)

`AbstractModel` prevents silent template corruption: canonical instances (`IsMutable = false`) throw if mutated; runtime instances come from `MutableClone()`.

### Rules

- Register canonicals in `ModelDb`; spawn runtime copies via `MutableClone()`
- Call `AssertMutable()` at the top of every mutating method
- Don't call mutating methods on templates retrieved from `ModelDb`

```csharp
public class GoblinModel : AbstractModel
{
    private int _currentHp;

    public void TakeDamage(int amount)
    {
        AssertMutable();
        _currentHp -= amount;
    }
}

var instance = (GoblinModel)template.MutableClone();
instance.TakeDamage(10); // safe — template unchanged
```

---

## LocString (ADR-011)

Structured localized text with runtime variable substitution. Use instead of `GetText(key)` for dynamic tooltips, card descriptions, and upgrade previews.

### Key types

- **`LocString`** — `(LocTable, key, DynamicVar[])` resolved via `ILocalizationService.Format()`
- **`DynamicVar`** — `BaseValue`, `CalculatedValue`, `PreviewValue`, `WasJustUpgraded` flag
- **`ILocStringFormatter`** — custom specifiers like `{damage:highlight}`

### Rules

- Use `LocString` for any text with runtime numeric variables
- Run `Tools > OxHeart > Validate Localization Tables` (or `LocValidator.ValidateAll()`) in CI
- Don't store resolved strings — re-format when values change

See [Localization.md](https://oxheart.moomoo.games/1.3/Localization/) and [LOCALIZATION_MIGRATION.md](https://oxheart.moomoo.games/1.3/LOCALIZATION_MIGRATION/).

---

## Save system design (ADR-012)

Three features work together for production-grade persistence:

| Feature | Purpose |
|---------|---------|
| **`ISaveStore`** | Pluggable I/O — `LocalFileSaveStore` (disk) or `InMemorySaveStore` (tests) |
| **`IDomainMigration`** | Per-domain schema versioning — migrate JSON between versions on load |
| **Quarantine** | Corrupt files moved to `Saves/Quarantine/` instead of deleted |

### Rules

- Increment `PersistableData.SchemaVersion` when serialized fields change; register one `IDomainMigration` per version step
- Check `ISaveSystem.LastLoadReport` after load to surface quarantine events
- Don't ignore quarantined saves silently — offer the player a recovery path

See [DataPersistence.md](https://oxheart.moomoo.games/1.3/DataPersistence/).

---

## TypedPoolBag (ADR-013)

Genre-neutral shuffled pool with per-bucket cascade (loot tables, relic pools, event decks).

### Rules

- Register buckets in cascade priority order (preferred → fallback)
- Call `Shuffle(ref rng)` before the first `Draw`
- Serialize remaining items as stable IDs; rebuild on load
- Don't catch `PoolExhaustedException` silently — it signals a content bug

```csharp
var bag = new TypedPoolBag<Tier, RelicModel>()
    .AddBucket(Tier.High, rareRelics)
    .AddBucket(Tier.Mid, uncommonRelics)
    .AddBucket(Tier.Low, commonRelics)
    .Shuffle(ref rng);

var relic = bag.Draw(Tier.High);
```

**Files:** `Runtime/Scripts/Utility/TypedPoolBag.cs`

---

## Probabilistic rolls (ADR-014)

`AbstractOdds<TOutcome>` and `AntiPityOdds<T>` encapsulate weighted rolls with persistent pity state.

### Rules

- Inject a named `Rng` substream at construction
- Save and restore `CurrentValue` alongside RNG snapshot on load
- Don't share one odds instance across unrelated roll contexts

```csharp
var rarityOdds = new AntiPityOdds<Rarity>(rng,
    outcomes: new[] { (Rarity.Common, 60f), (Rarity.Rare, 3f) },
    pityTarget: Rarity.Rare,
    pityIncrement: 1f);

Rarity result = rarityOdds.Roll();
```

**Files:** `Runtime/Scripts/Utility/Odds/`

---

## Recommended game patterns (ADR-015 – ADR-018)

These are guidance for **your game code** — no engine API required.

### ADR-015: Fluent option builders

Use readonly structs with `With*` methods for service calls with many optional parameters. The engine's own option types — `PlayOptions`, `PlaylistPlayOptions`, and `ResourceLoadOptions` — use the closely related object-initializer style instead: copy a `Default` value (or `new`) and set only the fields you need, e.g. `new PlayOptions { loop = true, volume = 0.8f }`. Reach for the immutable `With*` variant shown below when your game-side options must not be mutated after construction.

```csharp
public readonly struct SpawnOptions
{
    public static SpawnOptions Default => new() { Level = 1 };
    public int Level { get; init; }
    public SpawnOptions WithLevel(int l) => this with { Level = l };
}

spawner.Spawn(template, SpawnOptions.Default.WithLevel(3));
```

### ADR-016: ExtraFields kitchen drawer

Mutable `AbstractModel` subclasses may use `Dictionary<string, object> ExtraFields` for one-off flags that appear fewer than three times. Graduate to a real field once a flag is accessed by more than one system.

```csharp
public void ApplyCharm() { AssertMutable(); ExtraFields["charmed"] = true; }
public bool IsCharmed => ExtraFields.TryGetValue("charmed", out var v) && v is true;
```

### ADR-017: Null-object for optional scope

When a scope is validly absent (no active run in the main menu), implement `NullFoo.Instance` that satisfies the interface with safe no-ops. Call sites use the interface unconditionally.

```csharp
public sealed class NullRunState : IRunState
{
    public static readonly NullRunState Instance = new();
    private NullRunState() { }
    public void AddGold(int amount) { }
    public int Gold => 0;
}
```

### ADR-018: Test escape-hatch naming

Engine test seams use the prefix `NeverEverCallThisOutsideOfTests_`. Never call these from game code.

Examples: `AbstractModel.NeverEverCallThisOutsideOfTests_SetIsMutable`, `SaveSystem.NeverEverCallThisOutsideOfTests_InjectSerializer`.

---

## ADR index

ADR-001 through ADR-018 are described in full above. ADR-019 onward document decisions in systems
whose own documentation page carries the practical guidance — the table below points you at the
system, and the linked page explains the behaviour you can rely on.

| ADR | Topic | Audience |
|-----|-------|----------|
| 001 | Defensive initialization | Engine internals |
| 002 | GetHashCode() cache invalidation | Engine internals |
| 003 | Distributed domain reload | Engine internals |
| 004 | Multi-tier audio handles | Engine internals |
| 005 | Fail-fast initialization | Engine internals |
| 006 | Sink-based logger | Engine + game logging |
| 007 | Service extensibility | **Game developers** |
| 008 | Deterministic RNG | **Game developers** |
| 009 | ModelDb content registry | **Game developers** |
| 010 | AbstractModel boundary | **Game developers** |
| 011 | LocString architecture | **Game developers** |
| 012 | Save schemas & quarantine | **Game developers** |
| 013 | TypedPoolBag | **Game developers** |
| 014 | AbstractOdds / AntiPityOdds | **Game developers** |
| 015 | Fluent option builders | **Game developers** |
| 016 | ExtraFields kitchen drawer | **Game developers** |
| 017 | Null-object pattern | **Game developers** |
| 018 | Test escape-hatch naming | Test authors |
| 019 | EventService copy-on-write dispatch | Engine internals |
| 020 | Debounced save-write scheduling (`RequestSave`) | **Game developers** |
| 021 | Localization lookup fast path | Engine internals |
| 022 | Legacy-key fallback for save deobfuscation | **Game developers** |
| 023 | Game Settings revert-confirm + prefs/display seams | **Game developers** |
| 024 | Scene Management: graceful, self-provided fade overlay | **Game developers** |

---

## Further reading

- [CHEATSHEET-How-To-Use.md](https://oxheart.moomoo.games/1.3/CHEATSHEET-How-To-Use/) — quick reference for every system
- [Service Dependencies](https://oxheart.moomoo.games/1.3/ServiceDependencies/) — optional attribute-based ordering
- [IL2CPP.md](https://oxheart.moomoo.games/1.3/IL2CPP/) — required before shipping IL2CPP builds
- [Events](https://oxheart.moomoo.games/1.3/Events/) — dispatch snapshots and pooling lifecycle (ADR-019)
- [Data Persistence](https://oxheart.moomoo.games/1.3/DataPersistence/) — `RequestSave` debouncing and legacy-key migration (ADR-020, ADR-022)
- [Localization](https://oxheart.moomoo.games/1.3/Localization/) — lookup fast path and preloading (ADR-021)
- [Game Settings](https://oxheart.moomoo.games/1.3/GameSettings/) — apply / revert-confirm semantics (ADR-023)
- [Scene Management](https://oxheart.moomoo.games/1.3/SceneManagement/) — fade overlay, progress mapping, single in-flight load (ADR-024)
