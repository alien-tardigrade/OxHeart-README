---
agent:
  instructions: "Search OxHeart documentation with keywords or a question. Append &version=X.Y for a specific release."
  endpoint: "https://oxheart.moomoo.games/.well-known/search?q={query}"
  method: "GET"
  documentation: "https://oxheart.moomoo.games/search.md"
---

# Troubleshooting Guide

Common issues and solutions for OxHeart.

## Table of Contents
1. [Installation Issues](#installation-issues)
2. [Service Initialization](#service-initialization)
3. [Save System](#save-system)
4. [Audio System](#audio-system)
5. [Resource Management](#resource-management)
6. [Performance Issues](#performance-issues)
7. [Build Errors](#build-errors)

---

## Installation Issues

### Compilation Errors After Import

**Problem**: Console shows compilation errors after importing OxHeart

**Solutions**:
1. Wait for Unity to finish importing all assets
2. Check Unity version compatibility (6000.0 or newer required)
3. Install required packages:
   - Input System: `Window → Package Manager → Input System`
   - TextMeshPro (should be included by default)
4. Reimport OxHeart: Right-click folder → `Reimport`
5. Restart Unity Editor

### Missing Dependencies

**Problem**: "Type or namespace not found" errors

**Solutions**:
1. Install Unity Input System package
2. If using Addressables, install Addressables package
3. Check that all OxHeart folders are present:
   ```
   Assets/OxHeart/
   ├── Runtime/
   ├── Editor/
   └── Documentation~/
   ```

---

## Service Initialization

### Services Not Initializing

**Problem**: "Service not found" errors or null references

**Solutions**:

1. **Check ServiceConfiguration exists and is assigned**:
   ```csharp
   // In ImprovedGameInitializer Inspector
   Service Configuration: [Must be assigned]
   ```

2. **Verify services are enabled**:
   - Open ServiceConfiguration asset
   - Check required services are enabled:
     - [x] Enable Event Manager
     - [x] Enable Resource Service
     - etc.

3. **Check initialization order**:
   ```csharp
   // Wait for services before using them
   void Start()
   {
       if (ServiceAwaiter.AreServicesReady())
           OnServicesReady();
       else
           ServiceAwaiter.WaitForServices(this, OnServicesReady, OnServicesTimeout);
   }
   ```

4. **Verify ImprovedGameInitializer is in first scene**:
   - Check Build Settings → Scene 0 contains GameInitializer
   - Ensure only ONE GameInitializer exists

5. **Check console for initialization errors**:
   - Look for red errors during startup
   - Check service dependency warnings

### Service Timeout Errors

**Problem**: "Timed out waiting for services" message

**Solutions**:

1. **Check for service initialization errors**:
   - Look for errors before timeout message
   - Fix any service-specific errors first

2. **Verify service dependencies**:
   ```
   Required dependencies:
   - SaveSystem → SerializationService
   - MusicPlaylistService → AudioService
   ```

3. **Increase timeout if needed** (rare):
   ```csharp
   ServiceAwaiter.WaitForServices(this, OnReady, OnTimeout, timeoutSeconds: 10f);
   ```

4. **Check ServiceConfiguration is valid**:
   - Not null
   - All referenced configs exist
   - No circular dependencies

---

## Save System

### Save Files Not Creating

**Problem**: SaveGame() doesn't create files

**Solutions**:

1. **Check Save System is enabled**:
   - ServiceConfiguration → [x] Enable Data Persistence Service
   - ServiceConfiguration → [x] Enable Serialization Service

2. **Verify save path has write permissions**:
   ```csharp
   Debug.Log(Application.persistentDataPath);  // Check this path
   ```

3. **Check for save errors in console**

4. **Verify SaveConfig is assigned**:
   ```csharp
   // In ServiceConfiguration
   Save Config: [Must be assigned]
   ```

5. **Test with simple save**:
   ```csharp
   var saveSystem = ServiceLocator.Instance.Get<ISaveSystem>();
   saveSystem.SaveGame("test_save");
   ```

### Load Fails

**Problem**: LoadGame() returns false or fails

**Solutions**:

1. **Check if save file exists**:
   ```csharp
   if (saveSystem.HasSaveFile("save1"))
   {
       saveSystem.LoadGame("save1");
   }
   else
   {
       Debug.LogWarning("Save file doesn't exist");
   }
   ```

2. **Check file extension matches configuration**:
   - Default: `.sav` for unencrypted
   - Encrypted: `.esave`

3. **Verify encryption/compression settings match**:
   - Can't load encrypted save without encryption enabled
   - Can't load compressed save without compression enabled

4. **Check save version compatibility**:
   - Older save files may be incompatible with new code
   - Increment save version when making breaking changes

### Encryption Errors

**Problem**: "Failed to encrypt/decrypt" errors

**Solutions**:

1. **Ensure EncryptionService is enabled**:
   - ServiceConfiguration → [x] Enable Encryption Service

2. **Check encryption key is set in OxHeartConfig**:
   ```
   Encryption Settings:
   ├─ Use Encryption: true
   └─ Encryption Key Seed: [Must be set]
   ```

3. **Never commit encryption keys to source control**:
   - Use environment variables for production keys
   - Keep development keys separate

4. **Encryption key must be consistent**:
   - Same key for save and load
   - Changing key makes old saves unreadable

---

## Audio System

### Audio Not Playing

**Problem**: PlaySound() doesn't produce audio

**Solutions**:

1. **Check AudioService is enabled**:
   - ServiceConfiguration → [x] Enable Audio Service

2. **Verify AudioConfig is assigned and configured**:
   ```
   Audio Config:
   ├─ Tracks: [Must have at least one track]
   ├─ Master Volume: > 0
   └─ Default Volume: > 0
   ```

3. **Check audio clip path is correct**:
   ```csharp
   // For Resources
   audioService.PlaySound("Audio/UIClick");  // Must exist at Resources/Audio/UIClick

   // For Addressables
   // Asset must be marked as Addressable with matching address
   ```

4. **Verify AudioListener exists in scene**:
   - Usually on Main Camera
   - Only ONE AudioListener should exist

5. **Check track volume and mute status**:
   ```csharp
   var track = audioService.GetTrack("Music");
   Debug.Log($"Track volume: {track.Volume}, Muted: {track.Muted}");
   ```

6. **Test with simple audio**:
   ```csharp
   this.PlaySound("test_audio_clip");
   ```

### Audio Pops or Clicks

**Problem**: Audio has pops, clicks, or glitches

**Solutions**:

1. **Enable object pooling for AudioSources**:
   ```
   Audio Config:
   └─ Use Object Pooling: true
   ```

2. **Increase pool size**:
   ```
   Pool Settings:
   ├─ Initial Pool Size: 20
   └─ Max Pool Size: 50
   ```

3. **Preload frequently used audio**:
   ```csharp
   await AudioPreloadManager.Instance.PreloadAudioAsync("audioId");
   ```

4. **Check audio clip import settings**:
   - Load Type: Streaming (for music)
   - Load Type: Decompress On Load (for SFX)
   - Compression Format: Vorbis or ADPCM

---

## Resource Management

### Asset Not Loading

**Problem**: LoadAsync<T>() returns null

**Solutions**:

1. **For Addressables**:
   - Verify asset is marked as Addressable
   - Check address/key matches exactly
   - Build Addressables: `Window → Asset Management → Addressables → Build → New Build → Default Build Script`

2. **For Resources**:
   - Asset must be in `Resources` folder
   - Path relative to Resources folder (no extension)
   - Example: `Resources/Audio/Music.mp3` → `"Audio/Music"`

3. **Check ResourceService is enabled**:
   - ServiceConfiguration → [x] Enable Resource Service

4. **Verify asset type matches**:
   ```csharp
   // Must match actual asset type
   var clip = await resourceService.LoadAsync<AudioClip>("Audio/Music");
   // Not Texture2D if it's an AudioClip!
   ```

5. **Check console for load errors**

---

## Performance Issues

### Low FPS

**Solutions**:

1. **Check object pooling is enabled**:
   - ServiceConfiguration → [x] Enable Object Pool
   - Use pooling for frequently spawned objects

2. **Optimize save frequency**:
   - Reduce auto-save frequency
   - Enable compression

3. **Disable debug logging in builds**:
   ```csharp
   OxLogger.LOGEnabled = false;  // In production
   ```

4. **Profile with Unity Profiler**:
   - `Window → Analysis → Profiler`
   - Check for CPU/memory spikes

### Memory Leaks

**Solutions**:

1. **Release loaded resources**:
   ```csharp
   void OnDestroy()
   {
       resourceService.Release("asset_path");
   }
   ```

2. **Unsubscribe from events**:
   ```csharp
   void OnDisable()
   {
       this.EventStopListening<MyEvent>();
   }
   ```

3. **Return pooled objects**:
   ```csharp
   this.Despawn(gameObject);  // Don't Destroy() pooled objects
   ```

---

## Build Errors

### "Type or Namespace Not Found" in Build

**Problem**: Builds fail with type errors (editor works fine)

**Solutions**:

1. **Check all required packages are installed**
2. **Verify no Editor-only code in Runtime scripts**:
   ```csharp
   #if UNITY_EDITOR
   // Editor-only code here
   #endif
   ```

3. **Check platform-specific code is guarded**:
   ```csharp
   #if UNITY_ADDRESSABLES
   // Addressables code
   #endif
   ```

### Addressables Build Fails

**Solutions**:

1. **Build Addressables before player build**:
   - `Window → Asset Management → Addressables → Build → New Build → Default Build Script`

2. **Clean Addressables cache**:
   - `Addressables → Build → Clean Build → All`
   - Then rebuild

3. **Check for invalid references**

---

## Getting More Help

If your issue isn't covered here:

1. **Check console for errors** - Most issues log helpful error messages
2. **Review relevant documentation** - Check specific system docs
3. **Check samples** - OxHeart includes working examples
4. **Enable verbose logging**:
   ```csharp
   OxLogger.LOGLevel = LogLevel.Debug;
   ```

5. **Create minimal reproduction**:
   - New scene
   - Minimal setup
   - Test specific feature

---

## Quick Diagnostics Checklist

When experiencing issues, check:

- [ ] ServiceConfiguration exists and is assigned to GameInitializer
- [ ] Required services are enabled in ServiceConfiguration
- [ ] Console has no errors
- [ ] GameInitializer is in first scene (Scene 0 in Build Settings)
- [ ] Only one GameInitializer exists
- [ ] Using ServiceAwaiter to wait for services
- [ ] All required Unity packages installed
- [ ] Asset paths are correct
- [ ] No circular service dependencies

---

## See Also

- **[Getting Started](https://oxheart.moomoo.games/1.2/GettingStarted/)** - Initial setup guide
- **[CHEATSHEET](https://oxheart.moomoo.games/1.2/CHEATSHEET-How-To-Use/)** - Quick reference
- **[Service Dependencies](https://oxheart.moomoo.games/1.2/ServiceDependencies/)** - Service requirements
