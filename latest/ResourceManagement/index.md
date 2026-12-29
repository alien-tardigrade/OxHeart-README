---
agent:
  instructions: "Search OxHeart documentation with keywords or a question. Append &version=X.Y for a specific release."
  endpoint: "https://oxheart.moomoo.games/.well-known/search?q={query}"
  method: "GET"
  documentation: "https://oxheart.moomoo.games/search.md"
---

# Resource Management System

## Overview

The Resource Management System is a robust framework for loading, caching, and managing game assets in Unity projects built with the OxHeart. It provides a unified interface for handling different asset types and loading methods, efficient memory management, and object pooling.

## Key Features

- **Unified Asset Loading API** - Load assets from Resources, AssetBundles, or Addressables with a single API
- **AssetReference Support** - Type-safe asset loading with Unity's AssetReference system
- **Thread-Safe Operations** - Production-ready thread safety using `lock`-based (Monitor) synchronization around the cache and handle tables
- **Handle Leak Prevention** - Comprehensive Addressables handle tracking prevents memory leaks
- **Addressables Integration** - First-class support for Unity Addressables with automatic initialization
- **Asynchronous Loading** - Full support for asynchronous operations using Tasks
- **Reference Counting** - Intelligent asset caching with reference counting
- **Memory Management** - Released assets are given back to the loader that loaded them (an Addressables asset releases its handle), with a memory budget and entry cap that warn when what you hold exceeds them
- **Object Pooling** - Efficient GameObject recycling to reduce instantiation overhead
- **Event Notifications** - Integration with the engine's event system

### AssetReference Features

- **Type Safety**: Compile-time validation of asset references
- **Inspector Integration**: Drag-and-drop asset assignment in Unity Inspector
- **Automatic Validation**: `RuntimeKeyIsValid()` checks prevent invalid references
- **Seamless Integration**: Works with existing ResourceService caching and events
- **Memory Management**: Proper release handling for AssetReference-loaded assets

### Thread Safety & Memory Management

- **Thread-Safe Handle Tracking**: All Addressables AsyncOperationHandle objects are tracked thread-safely
- **Leak Prevention**: Comprehensive handle lifecycle management prevents memory leaks
- **Synchronized Access**: The cache and handle tables are guarded by exclusive `lock` (Monitor) sections, so concurrent calls from multiple threads are serialized safely
- **Resource Cleanup**: Automatic handle cleanup during service shutdown
- **Handle Monitoring**: Debug handle counts and detect potential leaks early

## Architecture

The Resource Management System consists of several key components:

1. **Resource Service** - The main entry point for loading and managing assets
2. **Resource Loaders** - Strategy pattern for different loading methods
3. **Resource Pool** - GameObject pooling for efficient reuse
4. **Configuration** - Configurable settings for resource management

## Getting Started

### Quick Start

1. **Enable Resource Service** in your ServiceConfiguration asset:
   - [x] Enable Resource Service

2. **Create ResourceManagementConfig** asset:
   - Right-click in Project → Create → OxHeart → Config → Resource Management Config
   - Save at: `Assets/[YourProject]/Resources/Configs/DefaultResourceManagementConfig.asset`
   - **CRITICAL**: Must be in `Resources/Configs/` folder for auto-discovery

3. **Configure ResourceManagementConfig Settings**:
   - **enableAddressables** (true when you create a new config from the menu; **shipped off** in the bundled `DefaultResourceManagementConfig.asset` that every sample resolves to) - Use Addressables as primary loading system. Leave it **false** until you have built Addressables groups for this project: with none built, `Addressables.InitializeAsync()` logs Addressables' own "RuntimeData is null" / "Unable to load runtime data" errors on every boot — and the engine cannot suppress them, because they come from inside the Addressables package itself, not from a code path this service controls. Flip it on once your groups exist.
   - **preferredSource** (Addressables) - Which loader to try **first**. This is an ordering hint, not a filter: the remaining loaders stay in the chain, so a load that does not pin `ResourceLoadOptions.PreferredSource` still falls through to them. `Auto` leaves the default order (Addressables → Resources → AssetBundle).
   - **fallbackToResources** (true) - Fall back to the Resources folder if Addressables fails. Setting it to **false** stops a load from *silently* falling through to Resources; an explicit `PreferredSource = ResourceSource.Resources` load is a direct request and still works, and the setting has no effect when `enableAddressables` is false (there is no primary source to fall back from).
   - **maxMemoryBudgetMB** (512f) - Memory budget for cached assets in MB. The service never unloads an asset you are still holding: when the assets you hold exceed the budget, it logs one warning instead. Use it as an early warning, and free memory by releasing what you no longer need.
     - **VR RECOMMENDATION**: Set to 256MB or lower for VR projects
   - **maxCacheEntries** (100) - Entry cap for the cache. Like the budget, reaching it with every entry still held logs one warning and unloads nothing; raise it if your game holds more assets at once (for example a gallery of thumbnails).

4. **Add ImprovedGameInitializer** to your first scene:
   - Assign ServiceConfiguration asset
   - Services auto-register via ConfigurableServiceInitializer

### Configuration Details

**ResourceManagementConfig Fields** (actual implementation):

```csharp
[Header("Addressables Settings")]
public bool enableAddressables = true;
public ResourceSource preferredSource = ResourceSource.Addressables;
public bool fallbackToResources = true;

[Header("Resource Service Settings")]
public float maxMemoryBudgetMB = 512f;  // Set to 0 or negative for unlimited
```

## Loading Assets

#### String-Based Loading (Traditional)

```csharp
using OxHeart.Core.ResourceManagement.Interfaces;
using OxHeart.Core.ServiceManagement.Service;
using OxHeart.Runtime;
using UnityEngine;

public class MyGameController : MonoBehaviour
{
    private IResourceService _resourceService;
    private bool _isInitialized = false;

    private void Start()
    {
        if (ServiceAwaiter.AreServicesReady())
            OnServicesReady();
        else
            ServiceAwaiter.WaitForServices(this, OnServicesReady, OnServicesTimeout);
    }

    private void OnServicesReady()
    {
        _resourceService = ServiceLocator.Instance.Get<IResourceService>();
        _isInitialized = true;
    }

    private void OnServicesTimeout()
    {
        Debug.LogError("Timed out waiting for services");
    }

    // Synchronous loading (simple assets)
    public void LoadTexture()
    {
        Texture2D texture = _resourceService.Load<Texture2D>("Textures/MyTexture");
        if (texture != null)
        {
            // Use the texture
        }
    }

    // Asynchronous loading (recommended)
    public async void LoadModelAsync()
    {
        GameObject model = await _resourceService.LoadAsync<GameObject>("Models/MyModel");
        if (model != null)
        {
            // Use the model
        }
    }

    // With options
    public async void LoadWithOptions()
    {
        var options = new ResourceLoadOptions
        {
            Priority = ResourceLoadPriority.High,
            KeepInMemory = true,
            FallbackIds = new[] { "Fallback1", "Fallback2" }
        };

        AudioClip sound = await _resourceService.LoadAsync<AudioClip>("Sounds/MySound", options);
    }
}
```

#### AssetReference Loading (Recommended - Type-Safe)

```csharp
using OxHeart.Core.ResourceManagement.Interfaces;
using OxHeart.Core.ServiceManagement.Service;
using OxHeart.Runtime;
using UnityEngine;
#if UNITY_ADDRESSABLES
using UnityEngine.AddressableAssets;
#endif

public class AssetReferenceGameController : MonoBehaviour
{
    [Header("Asset References - Drag assets here in Inspector")]
#if UNITY_ADDRESSABLES
    [SerializeField] private AssetReference playerPrefabRef;
    [SerializeField] private AssetReference backgroundMusicRef;
    [SerializeField] private AssetReference uiTextureRef;
#endif

    private IResourceService _resourceService;
    private bool _isInitialized = false;

    private void Start()
    {
        if (ServiceAwaiter.AreServicesReady())
            OnServicesReady();
        else
            ServiceAwaiter.WaitForServices(this, OnServicesReady, OnServicesTimeout);
    }

    private void OnServicesReady()
    {
        _resourceService = ServiceLocator.Instance.Get<IResourceService>();
        _isInitialized = true;
    }

    private void OnServicesTimeout()
    {
        Debug.LogError("Timed out waiting for services");
    }

#if UNITY_ADDRESSABLES
    // Type-safe AssetReference loading
    public async void LoadPlayerPrefab()
    {
        if (playerPrefabRef != null && playerPrefabRef.RuntimeKeyIsValid())
        {
            GameObject playerPrefab = await _resourceService.LoadAsync<GameObject>(playerPrefabRef);
            if (playerPrefab != null)
            {
                // Instantiate player at spawn point
                Instantiate(playerPrefab, Vector3.zero, Quaternion.identity);
            }
        }
    }

    // AssetReference with options
    public async void LoadBackgroundMusic()
    {
        if (backgroundMusicRef != null && backgroundMusicRef.RuntimeKeyIsValid())
        {
            var options = new ResourceLoadOptions
            {
                KeepInMemory = true,  // Keep music in memory
                Priority = ResourceLoadPriority.High
            };

            AudioClip music = await _resourceService.LoadAsync<AudioClip>(backgroundMusicRef, options);
            if (music != null)
            {
                // Play background music
                var audioSource = GetComponent<AudioSource>();
                audioSource.clip = music;
                audioSource.Play();
            }
        }
    }

    // Proper cleanup with AssetReference
    private void OnDestroy()
    {
        // Release AssetReference resources
        if (_resourceService != null)
        {
            if (playerPrefabRef != null) _resourceService.Release(playerPrefabRef);
            if (backgroundMusicRef != null) _resourceService.Release(backgroundMusicRef);
            if (uiTextureRef != null) _resourceService.Release(uiTextureRef);
        }
    }
#endif
}
```

### Object Pooling

```csharp
using OxHeart.Core.ResourceManagement.Interfaces;
using OxHeart.Core.ServiceManagement.Service;
using OxHeart.Runtime;
using UnityEngine;

public class EnemySpawner : MonoBehaviour
{
    [SerializeField] private string enemyPrefabId = "Prefabs/Enemy";

    private IResourceService _resourceService;
    private bool _isInitialized = false;

    private void Start()
    {
        if (ServiceAwaiter.AreServicesReady())
            OnServicesReady();
        else
            ServiceAwaiter.WaitForServices(this, OnServicesReady, OnServicesTimeout);
    }

    private void OnServicesReady()
    {
        _resourceService = ServiceLocator.Instance.Get<IResourceService>();
        _isInitialized = true;
    }

    private void OnServicesTimeout()
    {
        Debug.LogError("Timed out waiting for services");
    }

    // Spawn an enemy
    public void SpawnEnemy(Vector3 position)
    {
        GameObject enemy = _resourceService.Instantiate(enemyPrefabId, position, Quaternion.identity);

        // The enemy is either newly instantiated or recycled from the pool
    }

    // Return an enemy to the pool
    public void RecycleEnemy(GameObject enemy)
    {
        _resourceService.Recycle(enemy);

        // The enemy is now inactive and back in the pool
    }
}
```

### Event Handling

```csharp
using OxHeart.Core.Events.Interfaces;
using OxHeart.Core.Events.Providers;
using OxHeart.Core.ResourceManagement.Events;
using OxHeart.Core.ServiceManagement.Service;
using OxHeart.Runtime;
using UnityEngine;

public class ResourceMonitor : MonoBehaviour,
    IEventListener<ResourceEvents.ResourceLoaded>,
    IEventListener<ResourceEvents.ResourceLoadFailed>
{
    private bool _isInitialized = false;

    private void Start()
    {
        if (ServiceAwaiter.AreServicesReady())
            OnServicesReady();
        else
            ServiceAwaiter.WaitForServices(this, OnServicesReady, OnServicesTimeout);
    }

    private void OnServicesReady()
    {
        this.EventStartListening<ResourceEvents.ResourceLoaded>();
        this.EventStartListening<ResourceEvents.ResourceLoadFailed>();
        _isInitialized = true;
    }

    private void OnServicesTimeout()
    {
        Debug.LogError("Timed out waiting for services");
    }

    private void OnDisable()
    {
        this.EventStopListening<ResourceEvents.ResourceLoaded>();
        this.EventStopListening<ResourceEvents.ResourceLoadFailed>();
    }

    public void OnGameEvent(ResourceEvents.ResourceLoaded evt)
    {
        Debug.Log($"Resource loaded: {evt.ResourceId} of type {evt.AssetType.Name}");
    }

    public void OnGameEvent(ResourceEvents.ResourceLoadFailed evt)
    {
        Debug.LogError($"Resource load failed: {evt.ResourceId}, Error: {evt.Error}");
    }
}
```

## Integrating in Your Game

### Automatic Integration (Current System)

The Resource Management System integrates automatically via **ImprovedGameInitializer** and **ServiceConfiguration**.

**No manual service registration needed!** Services auto-register when you:

1. Enable "Enable Resource Service" in ServiceConfiguration asset
2. Create ResourceManagementConfig at `Assets/Resources/Configs/DefaultResourceManagementConfig.asset`
3. Add ImprovedGameInitializer to your scene

**That's it!** The engine handles all service initialization automatically.

### Advanced: Custom Game Init Logic

If you need custom logic during initialization:

```csharp
using OxHeart.Core.GameInitializer;
using OxHeart.Core.ResourceManagement.Interfaces;
using OxHeart.Core.ServiceManagement.Service;
using OxHeart.Runtime;
using UnityEngine;

public class MyGameController : MonoBehaviour
{
    private IResourceService _resourceService;
    private bool _isInitialized = false;

    private void Start()
    {
        // Wait for automatic service initialization
        if (ServiceAwaiter.AreServicesReady())
            OnServicesReady();
        else
            ServiceAwaiter.WaitForServices(this, OnServicesReady, OnServicesTimeout);
    }

    private void OnServicesReady()
    {
        // Access services after automatic initialization
        _resourceService = ServiceLocator.Instance.Get<IResourceService>();
        _isInitialized = true;

        // Your custom initialization logic here
        Debug.Log("ResourceService is ready!");
    }

    private void OnServicesTimeout()
    {
        Debug.LogError("Services failed to initialize");
    }
}
```

### Step 1: Configure Memory Budgets

The budget never unloads an asset that is still held — an entry leaves the cache only when its last reference is released. The one exception to "released means unloaded" is audio: a clip `AudioService` has finished playing stays cached, unused, so it replays without reloading, and these unused clips are what the budget and the entry cap unload, oldest first (see the Audio guide, Memory Management). Going over the budget with everything still held logs one warning (and another only after usage has dropped back under it), so treat the budget as an alarm for your target platform, not a garbage collector. Before 1.3.5 the budget and the entry cap unloaded the oldest held asset, which could pull a texture or clip out from under code still using it.

Adjust memory budgets based on your target platform:

**Desktop/Console**: 512MB-1GB (default 512MB)
**Mobile**: 256MB-384MB
**VR (Quest)**: 128MB-256MB **CRITICAL for VR**
**VR (PC)**: 256MB-384MB

Edit in ResourceManagementConfig asset or via code:

```csharp
private void OnServicesReady()
{
    _resourceService = ServiceLocator.Instance.Get<IResourceService>();

    // Platform-specific memory budgets
    #if UNITY_STANDALONE || UNITY_EDITOR
        _resourceService.SetMemoryBudget(512 * 1024 * 1024); // 512MB desktop
    #elif UNITY_ANDROID || UNITY_IOS
        _resourceService.SetMemoryBudget(256 * 1024 * 1024); // 256MB mobile
    #endif
}
```

### Step 2: Organize Your Resources

1. Put assets in the appropriate folders:
   - `Resources` folder for direct loading
   - AssetBundles for grouped loading
   - **Addressables** for modern async loading with remote capabilities

2. **Set up Addressables** (recommended):
   - Window > Asset Management > Addressables > Groups
   - Mark assets as Addressable
   - Set meaningful Address names (e.g., "Audio/BackgroundMusic01")

3. Use consistent naming conventions for resource IDs

### Step 4: Take Advantage of Object Pooling

For frequently instantiated and destroyed objects (bullets, enemies, particles, etc.), use the pooling system to improve performance.

## Thread Safety & Handle Management

### Enhanced Thread Safety

The ResourceService and AddressableResourceLoader now provide production-ready thread safety:

```csharp
// All operations are thread-safe and can be called from any thread
private async Task LoadAssetsFromMultipleThreads()
{
    var tasks = new List<Task>();

    // Safe to call from multiple threads simultaneously
    tasks.Add(Task.Run(async () => await _resourceService.LoadAsync<Texture2D>("UI/Icon1")));
    tasks.Add(Task.Run(async () => await _resourceService.LoadAsync<Texture2D>("UI/Icon2")));
    tasks.Add(Task.Run(async () => await _resourceService.LoadAsync<AudioClip>("Audio/SFX1")));

    await Task.WhenAll(tasks);
}
```

### Handle Leak Prevention

All Addressables handles are now automatically tracked and cleaned up:

```csharp
// Check handle count for debugging
public void MonitorHandles()
{
    var stats = _resourceService.GetResourceStats();

    // Handle counts are automatically logged in ResourceStats
    // Active AssetReference handles: 5
    // Active AddressableResourceLoader handles: 12

    // Manual cleanup if needed
    _resourceService.Shutdown(); // Releases all tracked handles
}
```

### Debugging Handle Leaks

Monitor handle usage during development:

```csharp
public class ResourceMonitor : MonoBehaviour
{
    private IResourceService _resourceService;

    private void Start()
    {
        _resourceService = ServiceLocator.Instance.Get<IResourceService>();

        // Check handles periodically
        InvokeRepeating(nameof(LogHandleStats), 10f, 10f);
    }

    private void LogHandleStats()
    {
        // This will log active handle counts to help detect leaks
        _resourceService.GetResourceStats();
    }
}
```

## Best Practices

1. **Use AssetReferences When Possible** - Prefer `AssetReference` over string-based loading for:
   - **Type Safety**: Compile-time validation of asset types
   - **Inspector Integration**: Drag-and-drop asset assignment
   - **Automatic Dependency Tracking**: Unity handles asset dependencies
   - **Refactoring Safety**: Asset moves don't break references

2. **Asynchronous Loading** - Prefer async methods for larger assets to avoid frame rate spikes

3. **Resource IDs** - For string-based loading, use consistent, hierarchical naming (e.g., "Characters/Player", "UI/MainMenu")

4. **Memory Management** - Release assets when no longer needed:
   ```csharp
   // For AssetReference
   _resourceService.Release(myAssetReference);

   // For string-based loading
   _resourceService.Release("path/to/asset");
   ```
   - Release once for each load, with the id you loaded (or the asset itself). An asset served through `FallbackIds` is released through the id you asked for; releasing the fallback id directly releases nothing unless you also loaded it yourself.
   - If one asset is loaded under several ids (directly and through a fallback), release each load the same way you loaded it, by id or by object. Mixing the two for the same asset can leave it cached until `ReleaseAll`; it is never unloaded while held.
   - `Release` returns `false` when nothing of yours was released (an unknown id, or one whose remaining references belong to fallback loads).
   - A string-id load with `UseCache = false` (and `KeepInMemory = false`) has no matching release: its loader keeps the asset until the resource service shuts down. Use cached loads for anything you want to unload. An `AssetReference` loaded with `UseCache = false` is released with `Release(reference)`.
   - AssetBundle assets (`bundle://name/asset`) are unloaded when their last load is released, and the bundle closes once nothing loaded from it is held. A loaded prefab keeps its bundle open until the service shuts down, because scene instances may still use it.
   - `Release(reference)` only releases loads made through this service. It never releases an operation you started yourself with `assetReference.LoadAssetAsync`, and returns `false` when the service holds no load of that reference.

5. **Preloading** - Preload assets during loading screens to avoid hitches during gameplay

6. **Pooling** - Use object pooling for frequently instantiated objects

7. **Cleanup** - Make sure to release resources in OnDestroy or when switching scenes

8. **AssetReference Validation** - Always check `RuntimeKeyIsValid()` before loading:
   ```csharp
   if (assetRef != null && assetRef.RuntimeKeyIsValid())
   {
       var asset = await _resourceService.LoadAsync<T>(assetRef);
   }
   ```

9. **Handle Monitoring** - In development builds, monitor handle counts to detect leaks early:
   ```csharp
   #if DEBUG || UNITY_EDITOR
   _resourceService.GetResourceStats(); // Logs handle counts
   #endif
   ```

## Common Pitfalls

1. **Memory Leaks** - Not releasing assets when they're no longer needed
2. **Main Thread Blocking** - Using synchronous loading for large assets during gameplay
3. **Path Inconsistencies** - Inconsistent casing or slashes in resource paths
4. **Missing References** - Not checking for null when loading assets
5. **Pool Bloat** - Not setting maximum pool sizes for object pools

## Addressables Integration

### Setting Up Addressables

1. **Initialize Addressables in Unity**:
   ```
   Window > Asset Management > Addressables > Groups
   → Click "Create Addressables Settings" if not already done
   ```

2. **Mark Assets as Addressable**:
   - Select assets in Project window
   - Check "Addressable" checkbox
   - Set Address to meaningful names (e.g., "Audio/BackgroundMusic01")

3. **Configure ResourceManagementConfig**:
   ```csharp
   // Set these values in your ResourceManagementConfig asset
   enableAddressables = true
   preferredSource = ResourceSource.Addressables
   fallbackToResources = true
   ```

### Loading priority

When Addressables is enabled in `ResourceManagementConfig`, `ResourceService` tries loaders in this order:

1. **Addressables** (`AddressableResourceLoader`) — registered only when `enableAddressables` is true, and it serves loads once Addressables has initialized
2. **Resources** (`ResourcesLoader`) — skipped as a *fallback* when `fallbackToResources` is false (an explicit `PreferredSource = ResourceSource.Resources` load still uses it)
3. **AssetBundles** (`AssetBundleLoader`)

`preferredSource` reorders this list rather than filtering it: whichever source you name is tried first, and the others still follow.

Your game code stays the same — `LoadAsync<T>("Audio/MyClip")` uses the configured priority automatically. `AudioService` and other consumers load through `IResourceService`; no per-service Addressables setup is required.

**Editor setup checklist:**

1. `Window > Asset Management > Addressables > Groups` → Create Addressables Settings
2. Mark assets Addressable with meaningful addresses (e.g. `Audio/BackgroundMusic01`)
3. Create **Resource Management Config** (`Create > OxHeart > Config > Resource Management Config`)
4. Set `enableAddressables = true`, `preferredSource = Addressables`
5. Assign config to `ServiceConfiguration` and test:

```csharp
var clip = await ServiceLocator.Instance.Get<IResourceService>()
    .LoadAsync<AudioClip>("Audio/YourAddressableAudio");
```

### Addressables Benefits

- **Async-First**: Built for non-blocking asset loading
- **Remote Content**: Download assets from CDN/servers
- **Memory Management**: Automatic reference counting and cleanup
- **Build Optimization**: Assets can be built separately from main app
- **Progress Tracking**: Built-in loading progress reports

### Migration from Resources

Replace Resources folder assets with Addressable assets:

```csharp
// OLD (Resources folder):
// "Resources/Audio/Music.wav" → Resources.Load<AudioClip>("Audio/Music")

// NEW (Addressables):
// Mark "Audio/Music.wav" as Addressable with Address "Audio/Music"
// Same ResourceService code works automatically!
var music = await _resourceService.LoadAsync<AudioClip>("Audio/Music");
```

## Advanced Features

### Custom asset loaders

`ResourceService` registers built-in loaders during `Initialize()`:

- `AddressableResourceLoader` (when Addressables enabled)
- `ResourcesLoader`
- `AssetBundleLoader`

There is no public `RegisterLoader()` API — custom loading strategies should go through `IResourceService` configuration or game-layer wrappers. Forking the engine to add `IResourceLoader` implementations is possible but not a supported extension point for Asset Store projects today.

If you only need a different **source priority**, use `ResourceManagementConfig.preferredSource` and `fallbackToResources`.

### Memory Budget Tuning

See "Step 1: Configure Memory Budgets" section above for platform-specific recommendations.

Adjust memory budgets dynamically at runtime:

```csharp
private void OnServicesReady()
{
    var resourceService = ServiceLocator.Instance.Get<IResourceService>();

    // Set different budgets based on platform
    #if UNITY_ANDROID || UNITY_IOS
        resourceService.SetMemoryBudget(256 * 1024 * 1024); // 256MB for mobile
    #elif UNITY_STANDALONE || UNITY_EDITOR
        resourceService.SetMemoryBudget(512 * 1024 * 1024); // 512MB for desktop
    #endif
}
```

## **VR-SPECIFIC RESOURCE MANAGEMENT RECOMMENDATIONS**

### Critical VR Considerations

**Memory Constraints** - VR requires double rendering (one per eye), leaving significantly less memory for assets:
- **Quest 2/3**: Set `maxMemoryBudgetMB = 128-256` (NOT 512!)
- **PC VR**: Set `maxMemoryBudgetMB = 256-384` depending on GPU VRAM

**Asynchronous Loading is MANDATORY** - VR cannot afford frame drops:
```csharp
// NEVER in VR - causes stuttering and nausea
var model = _resourceService.Load<GameObject>("Models/Enemy");

// ALWAYS use async in VR
var model = await _resourceService.LoadAsync<GameObject>("Models/Enemy");
```

**Aggressive Object Pooling** - Essential for 90fps minimum:
```csharp
// Pool EVERYTHING that spawns frequently
// Even small objects add up with VR's strict frame budget
_resourceService.Instantiate(bulletPrefab, pos, rot);  // Uses pool automatically
_resourceService.Recycle(bullet);  // Return to pool - CRITICAL!
```

**Preloading During Load Screens** - Never load assets mid-gameplay in VR:
```csharp
async void PreloadVRAssets()
{
    await _resourceService.LoadAsync<GameObject>("Player/HandModels");
    await _resourceService.LoadAsync<GameObject>("UI/VRMenuPrefab");
    await _resourceService.LoadAsync<AudioClip>("Audio/UIClick");
    // Preload ALL gameplay assets before entering VR scene
}
```

**Texture Compression** - Mandatory for VR:
- Use ASTC compression for Quest
- Use BC7 for PC VR
- Enable Addressables texture streaming
- Set `preferredSource = ResourceSource.Addressables`

**Handle Leak Prevention** - CRITICAL for long VR sessions:
```csharp
// Monitor handles in development builds
#if DEBUG || UNITY_EDITOR
void Update()
{
    if (Time.frameCount % 300 == 0)  // Every 5 seconds at 60fps
    {
        _resourceService.GetResourceStats();  // Logs handle counts
    }
}
#endif
```

**Release Assets Aggressively**:
```csharp
// VR has tight memory limits - clean up immediately
void OnSceneUnload()
{
    _resourceService.Release("LevelSpecificAsset");
    _resourceService.ReleaseAll();  // When changing levels
}
```

## Troubleshooting

### Asset Not Found
- Check that the resource ID (path) is correct, including case
- Verify the asset is in the correct location
- Check for compilation errors in asset scripts

### Memory Issues
- Monitor memory usage with `GetResourceStats()`
- Release unused assets
- Set appropriate memory budgets
- Use object pooling for frequent instantiation

### Slow Loading
- Use asynchronous loading for large assets
- Preload assets during loading screens
- Consider using asset bundles or addressables for better loading
- Compress textures and audio appropriately

## Architecture Diagram

```
+-------------------+       +-------------------+
|                   |       |                   |
| Game Code         |------>| IResourceService  |
|                   |       |                   |
+-------------------+       +--------+----------+
                                     |
                                     | implements
                                     v
+-----------------+        +-------------------+
|                 |        |                   |
| ResourceEvents  |<------>| ResourceService   |
|                 |        |                   |
+-----------------+        +--------+----------+
                                    |
                                    | uses
                                    v
+-------------------+     +-------------------+     +------------------------+
|                   |     |                   |     |                        |
| ResourcesLoader   |     | AssetBundleLoader |     | AddressableResourceLdr |
|                   |     |                   |     |  (NEW - Priority #1)   |
+-------------------+     +-------------------+     +------------------------+
                                    |
                                    | manages
                                    v
                          +-------------------+
                          |                   |
                          | ResourcePool      |
                          |                   |
                          +-------------------+
```

## Sample

Open `Assets/OxHeart/Samples/ResourceManagement/Scenes/ResourceLoading.unity` and press **Play**.
Choose **Load thumbnail** → **Open detail** → **Close thumbnail** → **Close detail**.
Both views load `OxHeart/AlpineLake` as a `Texture2D` and release it by the same ID.
The sample’s reference count goes from 0 → 1 → 2 → 1 → 0. The loaded asset count and
estimated memory cover the whole service, so the second view adds no extra texture.

For examples of preloading, concurrent loads and `AssetReference`, see
`Assets/OxHeart/Samples/Scripts/03_ResourceManagementSample.cs`.
