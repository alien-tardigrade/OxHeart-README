---
agent:
  instructions: "Search OxHeart documentation with keywords or a question. Append &version=X.Y for a specific release."
  endpoint: "https://oxheart.moomoo.games/.well-known/search?q={query}"
  method: "GET"
  documentation: "https://oxheart.moomoo.games/search.md"
---

# Input (Unity Input System)

OxHeart **does not** provide an `IInputService` or input wrapper. The engine-level
Input Service was removed before 1.0 — see [CHANGELOG.md](https://oxheart.moomoo.games/1.3/CHANGELOG/) (it hard-coded game-specific action maps and UI
handlers). Use Unity's **Input System package** directly in your game assemblies.

---

## Install

1. **Window → Package Manager** → install **Input System** (`com.unity.inputsystem`).
2. When prompted, choose how the project handles UI/input (Input System package settings).

OxHeart does **not** declare `com.unity.inputsystem` in `package.json` — it is an
optional game dependency.

---

## Starter Asset (Optional)

The package ships a reference `.inputactions` file you can duplicate or extend:

```
Assets/OxHeart/Runtime/Resources/Input/DefaultInputSystem_Actions.inputactions
```

Load it at runtime or assign it to a `PlayerInput` component in your scenes. Define your
own action maps and bindings for your game; do not rely on engine code to enable maps.

---

## Recommended Pattern

```csharp
using UnityEngine;
using UnityEngine.InputSystem;

public class PlayerController : MonoBehaviour
{
    [SerializeField] private InputActionAsset actions;
    private InputAction _move;
    private InputAction _jump;

    void OnEnable()
    {
        var player = actions.FindActionMap("Player", throwIfNotFound: true);
        _move = player.FindAction("Move", throwIfNotFound: true);
        _jump = player.FindAction("Jump", throwIfNotFound: true);
        _jump.performed += OnJump;
        player.Enable();
    }

    void OnDisable()
    {
        _jump.performed -= OnJump;
        actions.Disable();
    }

    void Update()
    {
        Vector2 move = _move.ReadValue<Vector2>();
        // apply movement
    }

    void OnJump(InputAction.CallbackContext ctx) { /* jump */ }
}
```

Use `ServiceAwaiter` for **engine** services (`IAudioService`, `ISaveSystem`, etc.).
Input actions are independent of `ServiceLocator`.

---

## Demo Scenes and UI

Bundled sample scenes (`Samples/`) use **uGUI buttons** and Unity's **EventSystem** for
clicks. They do **not** require the Input System package to run the audio, save, pool, or
localization demos.

If your project uses the new Input System for UI, ensure each scene's `EventSystem` has
the matching **Input Module** (e.g. `InputSystemUIInputModule` vs `StandaloneInputModule`).

---

## Further Reading

- [Unity Input System manual](https://docs.unity3d.com/Packages/com.unity.inputsystem@latest)
- [CHANGELOG — Input Service removed](https://oxheart.moomoo.games/1.3/CHANGELOG/) (search for "Input Service")
