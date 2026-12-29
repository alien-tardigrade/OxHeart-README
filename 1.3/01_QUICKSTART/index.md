---
agent:
  instructions: "Search OxHeart documentation with keywords or a question. Append &version=X.Y for a specific release."
  endpoint: "https://oxheart.moomoo.games/.well-known/search?q={query}"
  method: "GET"
  documentation: "https://oxheart.moomoo.games/search.md"
---

# Quickstart — OxHeart in 5 Minutes

Try two scenes, then play a sound from a script in your own game.

## Step 1 — Import OxHeart

1. In **Window → Package Manager**, install Addressables and Newtonsoft JSON. Check that
   Unity UI (uGUI) is installed. See [Prerequisites](https://oxheart.moomoo.games/1.3/GettingStarted/#2-prerequisites) for versions.
2. Import the OxHeart `.unitypackage` from the Asset Store, including `Assets/OxHeart/Samples/`.
3. Wait for Unity to finish compiling.

The package includes 15 scenes in 14 folders. See `Assets/OxHeart/Samples/README.md`
for the full list. The scenes are already wired, so save the Setup Wizard for your own scene.

## Step 2 — Share an image between views

Open `Assets/OxHeart/Samples/ResourceManagement/Scenes/ResourceLoading.unity` and press **Play**.
The bundled image works without configuring Addressables groups.

1. Choose **Load thumbnail**, then **Open detail**. Both views use the same texture.
   **Demo references** reaches two while **Loaded assets** increases by only one.
2. Choose **Close thumbnail**. The detail view still owns a reference and stays visible.
3. Choose **Close detail**. **Demo references** returns to zero. Check **Est. memory**
   and try loading the image again.

## Step 3 — Watch a sound finish

Exit Play mode, open `Assets/OxHeart/Samples/BasicAudio/Scenes/AudioPlayback.unity` and press **Play**.

1. Click **Play SFX** and wait for the click to end. **Active sounds** returns to zero.
   **Cached clips** stays at one. Play it again to reuse the clip.
2. Click **Play Music**. Once the music fades in, try **Volume** and **Mute**.
3. Click **Stop All**. Playback stops and only the reusable click remains cached.

## Step 4 — Set up your own scene

1. Exit Play mode and create a scene with a camera and an enabled `AudioListener`.
2. Open **Tools → OxHeart → Setup Wizard** and choose **Default (All)** to include audio.
3. Keep the output path `Assets/Resources/Configs/` and click **Create Config Assets**.
   This keeps your settings outside `Assets/OxHeart/`, where package updates could overwrite them.
4. In **Scene Setup**, click **Create Initializer in Scene**. The wizard adds
   `ImprovedGameInitializer` and assigns your service and resource path configs. Save the scene.

## Step 5 — Play the click from your code

Create `Assets/Scripts/MyController.cs`. Wait for initialization before calling the audio service.

```csharp
using OxHeart.Core.Audio.Extensions;
using OxHeart.Runtime;
using UnityEngine;
using AudioExtensions = OxHeart.Core.Audio.Extensions.AudioExtensions;

public class MyController : MonoBehaviour
{
    void Start()
    {
        ServiceAwaiter.WaitForServices(this, OnReady, OnTimeout);
    }

    void OnReady()
    {
        this.PlaySound("Demo_Click", AudioExtensions.UITrack);
    }

    void OnTimeout()
    {
        Debug.LogError("Engine services failed to initialize within timeout.");
    }
}
```

Attach `MyController` to an empty GameObject and press **Play**. You should hear the
click once. The ID `Demo_Click` points to `Samples/BasicAudio/Resources/Demo_Click.wav`.
If you remove the samples, replace it with one of your own clip IDs.

## What's Next?

| Goal | Read |
|---|---|
| Full setup walkthrough (manual config, every service) | [`GettingStarted.md`](https://oxheart.moomoo.games/1.3/GettingStarted/) |
| Load and release images | [Resource Management](https://oxheart.moomoo.games/1.3/ResourceManagement/) |
| Play clips, adjust tracks and fade sounds | [Audio](https://oxheart.moomoo.games/1.3/Audio/) |
| Understand the service locator pattern | [`ServiceLocator.md`](https://oxheart.moomoo.games/1.3/ServiceLocator/) |
| Add your own services to the engine | [`02-SERVICES-CHECKLIST.md`](https://oxheart.moomoo.games/1.3/02-SERVICES-CHECKLIST/) |
| Set up persistent saves | [`DataPersistence.md`](https://oxheart.moomoo.games/1.3/DataPersistence/) |
| Add multi-language text | [`Localization.md`](https://oxheart.moomoo.games/1.3/Localization/) and [`LOCALIZATION_MIGRATION.md`](https://oxheart.moomoo.games/1.3/LOCALIZATION_MIGRATION/) |
| Cheat-sheet for every system | [`CHEATSHEET-How-To-Use.md`](https://oxheart.moomoo.games/1.3/CHEATSHEET-How-To-Use/) |
| Architectural decisions and rationale | [`Architecture.md`](https://oxheart.moomoo.games/1.3/Architecture/) |

---

## Troubleshooting

| Symptom | What to check |
|---|---|
| Missing scenes or media | Confirm the `.unitypackage` import included the scenes and `Resources/` folders under `Assets/OxHeart/Samples/`. |
| Service initialization times out | Check the first Console error and the configuration assigned to `ImprovedGameInitializer`. |
| No sound | Check **Mute**, **Volume**, the Game view’s audio toggle and the scene’s `AudioListener`. In your own scene, enable the resource and audio services in `ServiceConfiguration`. |
| Demo buttons do nothing | Check the `EventSystem` input module matches the project’s active input backend. |

For more help, see [Troubleshooting](https://oxheart.moomoo.games/1.3/Troubleshooting/).
