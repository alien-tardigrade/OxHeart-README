---
agent:
  instructions: "Search OxHeart documentation with keywords or a question. Append &version=X.Y for a specific release."
  endpoint: "https://oxheart.moomoo.games/.well-known/search?q={query}"
  method: "GET"
  documentation: "https://oxheart.moomoo.games/search.md"
---

# OxHeart Documentation

**Version `1.1.2`** — see the [Changelog](https://oxheart.moomoo.games/1.1/CHANGELOG/) for what changed.

Welcome to the complete documentation for OxHeart - a comprehensive, modular Unity game engine framework.

## Quick Links

- **[Getting Started](https://oxheart.moomoo.games/1.1/GettingStarted/)** - Setup and first steps
- **[CHEATSHEET](https://oxheart.moomoo.games/1.1/CHEATSHEET-How-To-Use/)** - Quick reference for all systems
- **[Troubleshooting](https://oxheart.moomoo.games/1.1/Troubleshooting/)** - Common issues and solutions
- **[IL2CPP & Code Stripping](https://oxheart.moomoo.games/1.1/IL2CPP/)** - Required reading before shipping IL2CPP builds
- **[Architecture Guide](https://oxheart.moomoo.games/1.1/Architecture/)** - Design patterns and ADRs for extending OxHeart (ADR-001 – ADR-018)

---

## Documentation Index

### Getting Started

- **[Quickstart (5 minutes)](https://oxheart.moomoo.games/1.1/01_QUICKSTART/)** - Install → Setup Wizard → first sound playing
- **[Getting Started Guide](https://oxheart.moomoo.games/1.1/GettingStarted/)** - Complete setup walkthrough from installation to every service
- **[Setup Wizard](https://oxheart.moomoo.games/1.1/SetupWizard/)** - The guided five-step window that creates configs, wires a scene initializer, and validates setup
- **[Services Checklist](https://oxheart.moomoo.games/1.1/02-SERVICES-CHECKLIST/)** - Recommended service toggles per game type (RPG, Roguelite, Puzzle)
- **[CHEATSHEET - How To Use](https://oxheart.moomoo.games/1.1/CHEATSHEET-How-To-Use/)** - Quick reference for all OxHeart components
- **[Editor Menu Reference](https://oxheart.moomoo.games/1.1/MenuReference/)** - Every `Tools > OxHeart` command explained
- **[Third-Party Notices](https://oxheart.moomoo.games/1.1/ThirdPartyNotices/)** - Editor generator for consolidated OSS attribution notices
- **[Troubleshooting](https://oxheart.moomoo.games/1.1/Troubleshooting/)** - Common problems and solutions

### Core Systems

#### Service Management
- **[Service Locator](https://oxheart.moomoo.games/1.1/ServiceLocator/)** - Service registration and dependency injection
- **[Game Initializer](https://oxheart.moomoo.games/1.1/ImprovedGameInitializer/)** - Engine initialization and lifecycle
- **[Service Dependencies](https://oxheart.moomoo.games/1.1/ServiceDependencies/)** - Service dependency graph
- **[Config](https://oxheart.moomoo.games/1.1/Config/)** - Configuration system overview

#### Events
- **[Events](https://oxheart.moomoo.games/1.1/Events/)** - Type-safe event system with pooling
  - Event creation and triggering
  - Event listeners
  - Custom events
  - Performance optimization

### Game Services

#### Audio
- **[Audio System](https://oxheart.moomoo.games/1.1/Audio/)** - Complete audio playback and management
  - Audio tracks and mixer integration
  - 2D and 3D spatial audio
  - Audio pooling
  - Fade in/out effects
  - Volume control
- **[Audio Helpers](https://oxheart.moomoo.games/1.1/AudioHelpers/)** — Optional drop-in components (`SimpleAudioPlayer` and friends)

#### Input
- **[Input](https://oxheart.moomoo.games/1.1/Input/)** — Unity Input System in game code (no `IInputService`; engine wrapper removed before 1.0)

#### Data Persistence
- **[Data Persistence](https://oxheart.moomoo.games/1.1/DataPersistence/)** — save/load, auto-save, quick-save, compression, obfuscation, encryption

#### Localization
- **[Localization](https://oxheart.moomoo.games/1.1/Localization/)** - Multi-language support
  - Language switching
  - CSV/JSON translation tables
  - Dynamic text updates
  - Pluralization

#### Resource Management
- **[Resource Management](https://oxheart.moomoo.games/1.1/ResourceManagement/)** — asset loading, Addressables, memory budget, async patterns

### Utility Services

- **[Object Pool](https://oxheart.moomoo.games/1.1/ObjectPool/)** - GameObject pooling system
- **[Time Management](https://oxheart.moomoo.games/1.1/TimeManagement/)** - Time control and scheduling
- **[Notifications](https://oxheart.moomoo.games/1.1/Notifications/)** - In-game notification system
- **[Game State](https://oxheart.moomoo.games/1.1/GameState/)** - Game state machine

### Helper Utilities

- **[Helper Utilities](https://oxheart.moomoo.games/1.1/HelperUtilities/)** - Complete utilities reference
  - Audio helper components
  - ShuffleBag and TypedPoolBag
  - ServiceAwaiter and cached waits
  - ModelDb, singleton bases, logger helpers

### Advanced Topics

- **[Architecture Guide](https://oxheart.moomoo.games/1.1/Architecture/)** - Design patterns and ADRs for extending OxHeart (ADR-001 – ADR-018)
- **RNG Service** — see `Runtime/Scripts/Core/Rng/IRngService.cs` and `Samples/Rng/` (interactive scene).

### Reference

- **API Reference** — XML doc comments on interfaces under `Runtime/Scripts/Core/*/Interfaces/`; open in IDE or generate with your preferred DocFX / `dotnet` tooling.

---

## Sample Projects

OxHeart includes comprehensive sample projects demonstrating each system:

### Core Samples
- **Audio Sample** - Audio playback, tracks, mixing, pooling
- **Event Sample** - Event creation, listening, triggering
- **Object Pooling Sample** - Pooling GameObjects and components
- **Resource Management Sample** - Asset loading with Addressables/Resources

### Game System Samples
- **Data Persistence Sample** - Save/load, auto-save, quick save
- **Game State Sample** - MainMenu / Gameplay / Paused state machine
- **Localization Sample** - Multi-language, CSV table setup, LocString
- **Notifications Sample** - In-game notifications with priorities
- **Deterministic RNG Sample** - Named streams, weighted rolls, pity counter, seed replay
- **Music / Now Playing code samples** - `10_MusicPlaylistSample.cs`, `11_NowPlayingSample.cs` under `Samples/Scripts/`

**Import Samples:** Package Manager → OxHeart → Samples tab → Import (adds assets/scripts; optional)

**Bundled demo scenes:** Seven `.unity` files ship under `Samples/…/Scenes/` — open directly after Setup Wizard.

**Regenerate scenes (optional):** Tools → OxHeart → Create Sample Scenes

---

## System Requirements

### Required
- **Unity 6000.0 or newer**
- **Unity Addressables** 2.9.1+ (com.unity.addressables)
- **Newtonsoft JSON** 3.2.1+ (com.unity.nuget.newtonsoft-json)
- **uGUI** 2.0.0+ (com.unity.ugui)

Unity's built-in **Audio** and **Physics** modules (`com.unity.modules.audio`,
`com.unity.modules.physics`) are declared dependencies too; both are present in a normal
Unity 6 project. An Asset Store `.unitypackage` import does **not** resolve dependencies
automatically — install Addressables and Newtonsoft JSON through Package Manager *before*
importing OxHeart.

### Optional
- **Unity Input System Package** (game code only — see [Input.md](https://oxheart.moomoo.games/1.1/Input/))
- **Unity Audio Mixer** (for advanced audio bus routing)
- **TextMeshPro** (for sample UI labels)

### Tested Unity Versions

| Unity version          | Status               |
|------------------------|----------------------|
| 6000.0 (LTS — minimum) | Tested               |
| 6000.1                 | Tested               |
| 6000.4                 | Tested               |
| 6000.5                 | Tested               |
| 6000.6 (Unity 6.6)     | Verification pending |

OxHeart is built against the Unity 6000.0 API and routes its scene lookups through an internal cross-version shim, so it compiles cleanly on later Unity 6 minors with no `FindObjectsByType` / `FindObjectsSortMode` deprecation warnings on 6000.5+. Unity 6.6 makes **Fast Enter Play Mode** (entering Play with no domain reload) the default; the engine is designed to reset its static state on every Play-enter so it starts clean either way — see [Fast Enter Play Mode](https://oxheart.moomoo.games/1.1/EnterPlayMode/). Full Unity 6.6 test-suite verification is pending.

---

## Platform Support

| Platform | Status |
|----------|--------|
| Windows / macOS / Linux (Mono & IL2CPP) | Supported |
| iOS / Android (IL2CPP) | Supported — read [IL2CPP & Code Stripping](https://oxheart.moomoo.games/1.1/IL2CPP/) first |
| WebGL | **Not supported** |

WebGL has no managed threads. The async save/load paths (`SaveSystem`), async
obfuscation, and the background file log sink rely on `Task.Run`, which cannot execute
on WebGL. WebGL support is under consideration for a future release.

---

## Architecture Overview

OxHeart is built on solid architectural principles:

### Service Locator Pattern
- Decoupled service architecture
- Easy testing with mock services
- Explicit dependencies
- Thread-safe service access

### ScriptableObject Configuration
- Designer-friendly
- Version control friendly
- Runtime/Editor separation
- Data-driven design

### Component-Based Design
- Composition over inheritance
- Reusable components
- Flexible architecture

### Event-Driven Architecture
- Loosely coupled systems
- Type-safe events
- Event pooling for performance
- Easy to extend

**Read more:** [Architecture Guide (ADR-001 – ADR-018)](https://oxheart.moomoo.games/1.1/Architecture/)

---

## Key Features

### Core Services
**Event Manager** — Type-safe, pooled event bus
**Audio Service** — Tracks, pooling, fades, spatial audio
**Music Playlist Service** — Gapless crossfade, shuffle, per-track gain
**Save System** — Async persistence with encryption, compression, migration & quarantine
**Resource Service** — Addressables-first asset loading with Resources fallback
**Object Pool Service** — GameObject pooling with prewarming
**Time Service** — Channels, time-scale, scheduler, timers
**Localization Service** — CSV tables, LocString, dynamic variables, CI validator
**Notification Service** — In-game notifications with priorities and categories
**Game State Manager** — Extensible state machine
**Auto Save / Quick Save** — Configurable intervals and rotating slots
**Serialization / Compression / Encryption** — Pluggable JSON + GZip + AES pipeline
**RNG Service** — Deterministic named streams (SplitMix64) with snapshot save/load

### Helper Utilities
Audio helper components (playback and preloading)
ShuffleBag and TypedPoolBag
ServiceAwaiter and cached coroutine waits
ModelDb for canonical model lookup
Singleton bases, Counter, LRUCache, logger helpers, and color extensions

---

## Quick Start Example

```csharp
using OxHeart.Core.ServiceManagement.Service;
using OxHeart.Core.Audio.Interfaces;
using OxHeart.Core.DataPersistence.Interfaces;
using OxHeart.Runtime;
using UnityEngine;

public class MyGame : MonoBehaviour
{
    private IAudioService _audioService;
    private ISaveSystem _saveSystem;
    private bool _initialized = false;

    void Start()
    {
        // Wait for OxHeart services to initialize
        if (ServiceAwaiter.AreServicesReady())
            OnServicesReady();
        else
            ServiceAwaiter.WaitForServices(this, OnServicesReady, OnTimeout);
    }

    private void OnServicesReady()
    {
        // Get service references
        _audioService = ServiceLocator.Instance.Get<IAudioService>();
        _saveSystem = ServiceLocator.Instance.Get<ISaveSystem>();

        _initialized = true;

        // Use services
        _audioService.PlaySound("Audio/MainTheme");

        // Load saved game if exists
        if (_saveSystem.HasSaveFile("autosave"))
        {
            _saveSystem.LoadGame("autosave");
        }
    }

    private void OnTimeout()
    {
        Debug.LogError("Services failed to initialize!");
    }
}
```

---

## Best Practices

### 1. Always Wait for Services
```csharp
// Good
ServiceAwaiter.WaitForServices(this, OnReady, OnTimeout);

// Bad
var service = ServiceLocator.Instance.Get<IMyService>();  // May not be ready!
```

### 2. Use Appropriate Data Structures
- **Lists** - Dynamic collections
- **Arrays** - Fixed-size, fast access
- **ShuffleBag** - Weighted random without repeats
- **TypedPoolBag** - Bucketed no-replacement draws
- **ModelDb** - Canonical model lookup by `ModelId`

### 3. Enable Object Pooling
```csharp
// Good - Use pooling for frequently spawned objects
GameObject enemy = this.Spawn(enemyPrefab, position, rotation);

// Clean up
this.Despawn(enemy);
```

### 4. Subscribe/Unsubscribe Events Properly
```csharp
void OnEnable() => this.EventStartListening<MyEvent>();
void OnDisable() => this.EventStopListening<MyEvent>();
```

### 5. Use Configuration Assets
```csharp
// Good - ScriptableObject configuration
[SerializeField] private AudioConfig audioConfig;

// Avoid - Hardcoded values
private float volume = 0.8f;
```

---

## Performance Tips

1. **Enable Object Pooling** for frequently spawned objects
2. **Use Addressables** for large assets
3. **Cache Service References** instead of repeated Get<T>() calls
4. **Enable Compression** for save files
5. **Disable Debug Logging** in production builds
6. **Preload Audio** for instant playback
7. **Use Events** instead of Update checks where possible

---

## Version History

See **[CHANGELOG.md](https://oxheart.moomoo.games/1.1/CHANGELOG/)** for detailed version history.

**Current package version:** `1.1.2` — see the [Changelog](https://oxheart.moomoo.games/1.1/CHANGELOG/).

---

## Support and Resources

### Documentation
- Full documentation in `Documentation~` folder
- Sample projects in `Samples` folder
- API reference throughout docs

### Getting Help
1. Check **[Troubleshooting Guide](https://oxheart.moomoo.games/1.1/Troubleshooting/)**
2. Review **[CHEATSHEET](https://oxheart.moomoo.games/1.1/CHEATSHEET-How-To-Use/)**
3. Examine relevant sample project
4. Check console for error messages

---

## Contributing

When extending OxHeart:

1. **Follow Existing Patterns** - Use Service Locator, ScriptableObject configs
2. **Add Documentation** - Document your custom systems
3. **Include Samples** - Provide usage examples
4. **Write Tests** - Add unit tests for core functionality
5. **Update CHEATSHEET** - Add quick reference for new features

---

## License

OxHeart is distributed through the Unity Asset Store and is governed by the
[Unity Asset Store End User License Agreement](https://unity.com/legal/as-terms). The package
ships no licence file of its own — the standard EULA is the agreement between you and Unity.

Third-party attribution for the Unity dependencies and the CC0 sample assets is in
`Third Party Notices.md` at the package root.

---

## Credits

OxHeart Framework - A comprehensive Unity game development framework

---

## Next Steps

Ready to start? Head over to the **[Getting Started Guide](https://oxheart.moomoo.games/1.1/GettingStarted/)** to set up your first OxHeart project!
