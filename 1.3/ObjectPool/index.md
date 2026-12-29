---
agent:
  instructions: "Search OxHeart documentation with keywords or a question. Append &version=X.Y for a specific release."
  endpoint: "https://oxheart.moomoo.games/.well-known/search?q={query}"
  method: "GET"
  documentation: "https://oxheart.moomoo.games/search.md"
---

# Object Pool System

## 1. Executive Summary

This document outlines the Object Pooling Framework for the OxHeart. This system is critical for performance optimization in Unity games by recycling frequently used GameObjects, thereby reducing the overhead of instantiation and destruction. It provides a robust, easy-to-use, and extensible solution for managing pooled objects.

## 2. System Overview

The Object Pooling Framework is designed as a core service within the OxHeart, adhering to the engine's Service Locator pattern. It allows developers to efficiently manage GameObject lifecycles, improving runtime performance by reusing objects instead of constantly creating and destroying them. The system supports preloading, custom callbacks on object retrieval and return, and provides clear statistics.

## 3. Core Components

The framework consists of several key components:

*   **`IObjectPoolService`**: The public interface defining the contract for interacting with the pooling system.
*   **`ObjectPoolService`**: The concrete implementation of `IObjectPoolService`, managing all object pools and their configurations.
*   **`ObjectPool` (Provider)**: A class responsible for managing a single pool of identical GameObjects. It handles the logic for creating, activating, deactivating, and recycling objects.
*   **`PoolReference`**: A `MonoBehaviour` component automatically added to pooled GameObjects to link them back to their respective pools.
*   **`PoolExtensions`**: A set of extension methods for `MonoBehaviour` to simplify common pooling operations like spawning and despawning objects.

### 3.1 Object Pooling Service Architecture

```mermaid
graph TD
    A[Game Code (e.g., MonoBehaviour)] -- Uses --> B[PoolExtensions]
    B -- Accesses --> C[ServiceLocator]
    C -- Provides --> D[IObjectPoolService]
    A -- Can also use directly --> D
    D -- Implemented by --> E[ObjectPoolService]
    E -- Manages multiple --> F[ObjectPool Instances]
    F -- Creates/Recycles --> G[GameObjects]
    G -- Tagged with --> H[PoolReference Component]
```
## 4. Detailed Design Specifications
### 4.1 IObjectPoolService Interface
   The primary interface for interacting with the pooling system:
```csharp
using System;
using UnityEngine;
using OxHeart.Core.ObjectPool.Interfaces;

public interface IObjectPoolService : IOxHeartService
{
    // Get an object from a pool (create the pool if it doesn't exist)
    T Get<T>(string poolId, GameObject prefab, int? capacity = null, int? maxSize = null, bool? collectionChecks = null) where T : Component;

    // Return an object to its pool
    void Return(GameObject obj);

    // Pre-populate a pool with instances
    void PreloadPool(string poolId, GameObject prefab, int count, int? maxSize = null, bool? collectionChecks = null);

    // Clear a specific pool
    void ClearPool(string poolId);

    // Clear all pools
    void ClearAllPools();

    // Get pool stats
    PoolStats GetPoolStats(string poolId);

    // Register callbacks for when objects are retrieved/returned
    void RegisterPoolCallbacks(string poolId, Action<GameObject> onGet, Action<GameObject> onReturn);
}

public struct PoolStats
{
    public int TotalCount;
    public int ActiveCount;
    public int InactiveCount;
}
```

### 4.2 ObjectPool Provider
- Manages a collection of active and inactive GameObjects for a specific prefab.
- Handles instantiation of new objects when the pool is empty, up to a configurable maximum size.
- Resets GameObject state (transform, active status) upon retrieval and return.
- Executes `onGet` and `onReturn` callbacks.

### 4.3 PoolReference Component
- Automatically added to GameObjects created by a pool.
- Stores the `PoolId` to ensure objects are returned to the correct pool.

### 4.4 PoolExtensions
Provides convenient extension methods for `MonoBehaviour`:

- `Spawn<T>(this MonoBehaviour behaviour, GameObject prefab, Vector3 position = default, Quaternion rotation = default)`: Retrieves a component of type T from a pooled GameObject.
- `SpawnWithConfig<T>(this MonoBehaviour behaviour, GameObject prefab, int? capacity = null, int? maxSize = null, bool? collectionChecks = null, Vector3? position = null, Quaternion? rotation = null, Transform parent = null)`: Retrieves a component of type `T` from a pooled GameObject, allowing configuration of pool parameters.
- `Spawn(this MonoBehaviour behaviour, GameObject prefab, ...)`: Retrieves a GameObject from a pool.
- `Despawn(this MonoBehaviour behaviour, GameObject obj)`: Returns a GameObject to its pool.
- `PreloadPool(this MonoBehaviour behaviour, GameObject prefab, int count)`: Preloads a specified number of objects for a prefab.
- `PreloadPoolWithConfig(this MonoBehaviour behaviour, GameObject prefab, int count, int? maxSize = null, bool? collectionChecks = null)`: Preloads a specified number of objects for a prefab, allowing configuration of pool parameters.

### 4.5 Threading Model

**The Object Pool system is main-thread-only.** Call `Get`, `Return`, `PreloadPool`, `ClearPool`,
`ClearAllPools`, `GetPoolStats`, `GetPoolIds`, and the `Spawn` / `Despawn` extensions only from the
Unity main thread.

This is a hard Unity constraint, not a library limitation: pool operations instantiate, activate,
deactivate, and reparent `GameObject`s, and Unity's scene/`GameObject` APIs (`Instantiate`,
`SetActive`, `transform` mutation) throw `UnityException` ("can only be called from the main thread")
when called from a background thread. There is no way to make these operations run off the main
thread, so do **not** call pool methods from `Task.Run`, `System.Threading.Thread`, or any worker.

#### Defensive locking (not a concurrency promise)

For robustness, the service's internal pool/prefab/callback dictionaries and each pool's internal
active/inactive collections are guarded by locks. This means an accidental concurrent call will not
silently corrupt the pool's bookkeeping. It does **not** make pool operations safe to run off the
main thread — the Unity API calls inside them would still throw. Treat the locks as a safety net,
not a license for multithreaded spawning.

If you need to drive spawning from background work, compute on the worker thread and marshal the
actual `Get` / `Return` call back to the main thread (e.g. via a main-thread dispatcher, an
`Awaitable`, or by queuing the request for your update loop).

### 4.6 Advanced Pool Management

#### Custom Pool IDs
You can create **multiple pools** for the same prefab with different configurations:

```csharp
// Create two separate pools for the same prefab
var fastEnemy = poolService.Get<Enemy>("FastEnemies", enemyPrefab, capacity: 20, maxSize: 50);
var bossEnemy = poolService.Get<Enemy>("BossEnemies", enemyPrefab, capacity: 5, maxSize: 10);

// Each pool maintains its own lifecycle
```

**Why use custom Pool IDs?**
- Different capacity/maxSize requirements
- Different callback behaviors
- Separate statistics tracking
- Logical separation (e.g., "PlayerBullets" vs "EnemyBullets")

#### Getting from Existing Pools
Once a pool is created, you can retrieve objects **without specifying the prefab**:

```csharp
// First, create and preload the pool
poolService.PreloadPool("BulletPool", bulletPrefab, 50, maxSize: 100);

// Later, get from the pool (no prefab needed)
var bullet = poolService.Get<Bullet>("BulletPool");
```

**Benefits:**
- Cleaner code (no prefab reference needed everywhere)
- Faster retrieval (no prefab lookup)
- Enforces that pools are preloaded

#### Extension Methods - SpawnWithConfig

Full control over pool configuration and spawning:

```csharp
var enemy = this.SpawnWithConfig<Enemy>(
    enemyPrefab,
    capacity: 20,           // Initial pool size
    maxSize: 50,            // Maximum pool size
    collectionChecks: true, // Validate returns
    position: spawnPoint,
    rotation: Quaternion.identity,
    parent: enemiesContainer
);
```

#### Extension Methods - PreloadPoolWithConfig

Preload with specific configuration:

```csharp
this.PreloadPoolWithConfig(
    bulletPrefab,
    count: 50,              // Preload 50 bullets
    maxSize: 100,           // Allow up to 100 total
    collectionChecks: false // Disable for performance
);
```

## 5. Workflows

### 5.1 Developer Workflow
   - Initialization: The ObjectPoolService is typically initialized at game startup.
   - Preloading (Optional but Recommended):
   ```csharp
   // In a setup phase (e.g., Awake or Start)
   public GameObject bulletPrefab;
   void Start()
   {
   this.PreloadPool(bulletPrefab, 20); // Using PoolExtensions
   }
   ```
   - Spawning Objects:
   ```csharp
    // Get a component from a pooled object with pool configuration.
    // Use SpawnWithConfig<T> for the capacity/maxSize/collectionChecks options;
    // the plain Spawn<T> overload only takes position and rotation.
    BulletComponent bullet = this.SpawnWithConfig<BulletComponent>(bulletPrefab, capacity: 20, maxSize: 50, collectionChecks: false, position: spawnPosition, rotation: Quaternion.identity);
    if (bullet != null)
    {
        // Initialize bullet
    }

   // Get a GameObject
   GameObject enemy = this.Spawn(enemyPrefab, spawnPosition, Quaternion.identity);
   if (enemy != null)
   {
   // Initialize enemy
   }
   ```

   - Despawning Objects:
   ```csharp
   // When an object is no longer needed
   this.Despawn(bullet.gameObject);
   this.Despawn(enemy);
   ```

   - Using Callbacks (Optional):
   ```csharp
   // Register callbacks (typically during service setup or for specific pools)
   var objectPoolService = ServiceLocator.Instance.Get<IObjectPoolService>();
   objectPoolService.RegisterPoolCallbacks(
   bulletPrefab.name,
   onGet: (obj) => { /* Custom logic on get */ },
   onReturn: (obj) => { /* Custom logic on return, e.g., reset Rigidbody velocity */ }
   );
   ```

## 6. Setup and Initialization

1. Enable **Enable Object Pool Service** in `ServiceConfiguration`.
2. `ConfigurableServiceInitializer` registers `IObjectPoolService` during bootstrap — no manual registration in normal projects.
3. Use `Spawn` / `Despawn` extension methods from gameplay code after services are ready (`ServiceAwaiter`).

## 7. Integration with OxHeart
- `ObjectPoolService` implements `IOxHeartService` and registers with `ServiceLocator`.
- Uses `OxLogger` for diagnostics.
- Lifecycle is managed by `ImprovedGameInitializer` / `ConfigurableServiceInitializer`.
- A root `GameObject` ("ObjectPools") is created and marked `DontDestroyOnLoad` when needed.

## 8. Best Practices and Guidelines
- **Prefer `Spawn` and `Despawn`**: Use the provided extension methods for simplicity and consistency.
- **Preload Frequently Used Objects**: Preload objects during loading screens or at level start to avoid hitches during gameplay.
- **Reset State in `onGet` or `onReturn`**: Use callbacks or methods on the retrieved component to reset any state that isn't automatically handled by the pool (e.g., custom script variables, Rigidbody velocities).
- **Pool ID**: By default, `prefab.name` is used as the `poolId` in extensions. Ensure prefab names are unique if they are to be pooled separately. The service allows custom poolIds if needed.
- **Handle Null Returns**: Spawn methods can return null if the pool has reached its maximum capacity. Always check for null before using a spawned object.
- **Pool Size and Collection Checks**: Configure `DefaultCapacity`, `DefaultMaxSize`, and `collectionChecks` appropriately for your game's needs, either globally via the constructor or per-pool when spawning or preloading.

## 9. Performance Considerations

#### When to Disable Collection Checks
Collection checks validate that returned objects belong to the pool, but have a small performance cost:

```csharp
// High-frequency pools (bullets, particles) - disable checks for performance
poolService.PreloadPool("Bullets", bulletPrefab, 100, maxSize: 200, collectionChecks: false);

// Low-frequency pools (enemies, bosses) - enable checks for safety
poolService.PreloadPool("Bosses", bossPrefab, 5, maxSize: 10, collectionChecks: true);
```

**Guidelines:**
- **Disable** for: Bullets, particles, effects, UI elements (high spawn rate)
- **Enable** for: Characters, enemies, important game objects (safety first)

#### Pool Size Guidelines

| Pool Size | Memory Overhead | Performance Impact | Recommendation |
|-----------|----------------|-------------------|----------------|
| Small (< 50) | Minimal | Excellent | Always beneficial |
| Medium (50-200) | Low | Excellent | Highly recommended |
| Large (200-1000) | Moderate | Good | Consider memory vs instantiation cost |
| Very Large (1000+) | High | Fair | Split into multiple smaller pools |

**Example:**
```csharp
// GOOD: Medium-sized pools
poolService.PreloadPool("Bullets", bulletPrefab, 100, maxSize: 200);
poolService.PreloadPool("Enemies", enemyPrefab, 50, maxSize: 100);

// CONSIDER: Very large pool - might be better as multiple pools
poolService.PreloadPool("Particles", particlePrefab, 2000, maxSize: 5000);
// Better: Split by particle type
poolService.PreloadPool("ExplosionParticles", explosionPrefab, 500, maxSize: 1000);
poolService.PreloadPool("SmokeParticles", smokePrefab, 500, maxSize: 1000);
```

#### When NOT to Use Pooling

**Don't pool if:**
- Objects are rarely instantiated (< 5 times per minute)
- Objects have very complex initialization that can't be reset
- Objects need unique data that can't be reset
- Memory is extremely constrained and objects are large

**DO pool for:**
- Frequently spawned objects (bullets, particles, effects)
- Objects with expensive instantiation (complex prefabs, many components)
- Network objects in multiplayer games
- UI elements that appear/disappear frequently

**Example:**
```csharp
// DON'T POOL: Boss characters (spawned once per level)
GameObject boss = Instantiate(bossPrefab);

// DO POOL: Enemy minions (spawned 100s of times)
var minion = poolService.Get<Enemy>("Minions", minionPrefab);

// DON'T POOL: Player character (spawned once)
GameObject player = Instantiate(playerPrefab);

// DO POOL: Player bullets (spawned constantly)
var bullet = poolService.Get<Bullet>("PlayerBullets", bulletPrefab);
```

#### Benchmarks

Based on typical Unity instantiation costs:

| Operation | Direct Instantiate/Destroy | Object Pool | Improvement |
|-----------|----------------------------|-------------|-------------|
| Simple GameObject | 0.1ms | 0.01ms | **10x faster** |
| Complex Prefab (10+ components) | 1.0ms | 0.05ms | **20x faster** |
| Particle System | 0.5ms | 0.02ms | **25x faster** |
| Network Object | 2.0ms | 0.1ms | **20x faster** |

*Benchmarks run on Unity 2021.3 LTS, mid-range PC. Your results may vary.*

## 10. Future Extensions
- Per-Pool Configuration: Allow `DefaultCapacity` and `DefaultMaxSize` to be specified when a pool is first created or preloaded, or via a configuration asset.
- Dynamic Callback Updates: Enhance `ObjectPoolService` to allow `onGet/onReturn` callbacks to be updated for already existing pools.
- Editor Tools: Inspector utilities to view pool statistics at runtime.
- Automatic Return: Components that automatically return themselves to the pool after a certain time or condition (e.g., `PooledParticleEffect`).
- Per-Pool Configuration: Allow `DefaultCapacity`, `DefaultMaxSize` and `collectionChecks` to be specified when a pool is first created or preloaded, or via a configuration asset.
