---
agent:
  instructions: "Search OxHeart documentation with keywords or a question. Append &version=X.Y for a specific release."
  endpoint: "https://oxheart.moomoo.games/.well-known/search?q={query}"
  method: "GET"
  documentation: "https://oxheart.moomoo.games/search.md"
---

# Game State Manager Service

## Overview

The Game State Manager Service provides a robust state machine implementation for managing game states such as Main Menu, Gameplay, Paused, etc. It handles state transitions, lifecycle events, and integrates with the OxHeart's event system to notify the rest of the game about state changes.

## Quick Start

Enable the service via the **Enable Game State Manager** toggle in your `ServiceConfiguration` asset (on by default; off in the minimal profile). Then define states, register them, and transition:

```csharp
// Game-specific state IDs are cast from GameStateType at 100+ (0-2 are reserved by the engine).
public class GameplayState : BaseGameState
{
    public override GameStateType StateType => (GameStateType)100;
    public override void Enter() { /* start gameplay */ }
    public override void Exit()  { /* tear down */ }
}

// Resolve the service, register the state, and transition to it.
var gameState = ServiceLocator.Instance.Get<IGameStateManagerService>();
gameState.RegisterState(new GameplayState());
gameState.ChangeState((GameStateType)100);
```

## Features

- **State Registration**: Register custom game states that define behavior on enter/exit
- **State Transitions**: Smooth transitions between different game states
- **Event Broadcasting**: Notifies the game about state changes through both EventService and Unity Events
- **MonoBehaviour Integration**: Updates active states through Unity's lifecycle methods
- **Re-entrant safety**: Queues transitions requested during `Enter()`/`Exit()` instead of recursing
- **Manual registration**: You register game-specific states at bootstrap — the engine does not ship MainMenu/Gameplay/Paused

## Architecture

The Game State Manager Service follows these architectural patterns:

- **Service Locator Pattern**: Accessed through `ServiceLocator.Instance.Get<IGameStateManagerService>()`
- **State Pattern**: Each game state encapsulates its own behavior
- **Observer Pattern**: Broadcasts state changes through the EventService
- **MonoBehaviour**: Runs as a component for Unity lifecycle integration (Update/FixedUpdate)
- **Event Pooling**: Uses object pooling for event instances to reduce garbage collection

## Defining Game States (Engine vs Game)

The engine `GameStateType` enum reserves **0–99** for engine use only:

| Value | Name | Purpose |
|-------|------|---------|
| `0` | `None` | Uninitialized / no active state |
| `1` | `Bootstrap` | Engine and core services starting |
| `2` | `Loading` | Scene or asset transition in progress |

**Do not add MainMenu, Gameplay, Paused, etc. to the engine enum.** Define game states in your project starting at **100+**:

```csharp
using OxHeart.Core.GameState.Enums;

public static class MyGameStateType
{
    public const GameStateType MainMenu = (GameStateType)100;
    public const GameStateType Gameplay = (GameStateType)101;
    public const GameStateType Paused   = (GameStateType)102;
    public const GameStateType GameOver = (GameStateType)103;
    public const GameStateType LevelSelect = (GameStateType)104;
}
```

See `Samples/GameState/SampleGameStateType.cs` and the sample state classes (`MainMenuState`, `GameplayState`, `PausedState`) for a complete working pattern.

**Bootstrap checklist:**

1. Define `MyGameStateType` constants (100+)
2. Implement states inheriting `BaseGameState`
3. Call `RegisterState()` for each before calling `ChangeState()`
4. Optionally start in `MainMenu` from your game initializer's `OnServicesReady`

## Usage

### Accessing the Service

```csharp
using OxHeart.Core.GameState.Interfaces;
using OxHeart.Core.ServiceManagement.Service;
using OxHeart.Runtime;

// Recommended: Use ServiceAwaiter to ensure service is ready
void Start()
{
    ServiceAwaiter.WaitForServices(this, OnServicesReady, OnTimeout);
}

private void OnServicesReady()
{
    var gameStateManager = ServiceLocator.Instance.Get<IGameStateManagerService>();
    // Register your states before changing state (see below)
}

private void OnTimeout()
{
    Debug.LogError("Failed to initialize services");
}

// Alternative: Direct access (only if you're sure services are initialized)
var gameStateManager = ServiceLocator.Instance.Get<IGameStateManagerService>();
```

### Registering Custom States

```csharp
using OxHeart.Core.GameState.Enums;
using OxHeart.Core.GameState.States;

public class LevelSelectState : BaseGameState
{
    public override GameStateType StateType => MyGameStateType.LevelSelect;

    public override void Enter() { /* Show level selection UI */ }
    public override void Exit()  { /* Hide level selection UI */ }
    public override void Update() { /* Handle level selection input */ }
}

// Register during bootstrap (before any ChangeState call)
gameStateManager.RegisterState(new MainMenuState());
gameStateManager.RegisterState(new GameplayState());
gameStateManager.RegisterState(new PausedState());
gameStateManager.RegisterState(new LevelSelectState());
```

### State Transitions

```csharp
// Change by type (must be registered first)
gameStateManager.ChangeState(MyGameStateType.Gameplay);

// Or transition using a state instance
var gameplayState = gameStateManager.GetState<GameplayState>(MyGameStateType.Gameplay);
gameStateManager.ChangeState(gameplayState);
```

### Listening for State Changes

#### Using the EventService (recommended: MonoBehaviour + `IEventListener`)

```csharp
using OxHeart.Core.Events.GameEvents;
using OxHeart.Core.Events.Interfaces;
using OxHeart.Core.Events.Providers;
using OxHeart.Core.GameState.Events;
using OxHeart.Core.GameState.Enums;
using UnityEngine;

public class GameUI : MonoBehaviour, IEventListener<GameStateEvents.AfterStateChangeEvent>
{
    void OnEnable()  => this.EventStartListening<GameStateEvents.AfterStateChangeEvent>();
    void OnDisable() => this.EventStopListening<GameStateEvents.AfterStateChangeEvent>();

    public void OnGameEvent(GameStateEvents.AfterStateChangeEvent evt)
    {
        Debug.Log($"Game state changed from {evt.PreviousStateType} to {evt.NewCurrentStateType}");

        if (evt.NewCurrentStateType == MyGameStateType.MainMenu)
            ShowMainMenuUI();
        else if (evt.NewCurrentStateType == MyGameStateType.Gameplay)
            ShowGameplayHUD();
        else if (evt.NewCurrentStateType == MyGameStateType.Paused)
            ShowPauseMenu();
    }

    private void ShowMainMenuUI() { /* Implementation */ }
    private void ShowGameplayHUD() { /* Implementation */ }
    private void ShowPauseMenu() { /* Implementation */ }
}
```

Plain classes can use `IEventManager.AddListener` / `RemoveListener` with the same `IEventListener<T>` pattern, or `GameEvent.Subscribe(this)` after services are ready.

### Event System Integration

The Game State Manager publishes events when changing states using an event pooling system to reduce garbage collection:

```csharp
// In GameStateManagerService - Current Implementation
public void ChangeState(IGameState newState)
{
    // Get pooled BeforeStateChangeEvent
    var beforeEvent = GameEvent.GetEvent<GameStateEvents.BeforeStateChangeEvent>();
    beforeEvent.Setup(_currentState, newState);
    _eventManager.TriggerEvent(beforeEvent);
    GameEvent.ReleaseEvent(beforeEvent); // Return to pool

    // Perform state transition...
    _currentState?.Exit();
    IGameState previousState = _currentState;
    _currentState = newState;
    _currentState.Enter();

    // Get pooled AfterStateChangeEvent
    var afterEvent = GameEvent.GetEvent<GameStateEvents.AfterStateChangeEvent>();
    afterEvent.Setup(previousState, _currentState);
    _eventManager.TriggerEvent(afterEvent);
    GameEvent.ReleaseEvent(afterEvent); // Return to pool
}
```

**Note**: The event pooling system reuses event objects to minimize garbage collection during frequent state changes. Events are automatically returned to the pool after being triggered.

This integration means you can create systems that respond to state changes without direct dependencies on the GameStateManagerService

#### Using Unity Events

```csharp
// Subscribe to state change events
gameStateManager.OnBeforeStateChangeUnityEvent += OnBeforeStateChange;
gameStateManager.OnAfterStateChangeUnityEvent += OnAfterStateChange;

// Event handlers
private void OnBeforeStateChange(IGameState oldState, IGameState newState)
{
    Debug.Log($"About to change from {oldState?.StateType} to {newState.StateType}");
}

private void OnAfterStateChange(IGameState newState)
{
    Debug.Log($"Now in state: {newState.StateType}");
}
```

### Checking Current State

```csharp
// Get current state
IGameState currentState = gameStateManager.CurrentState;
GameStateType stateType = gameStateManager.CurrentStateType;

// Check if in specific state
if (gameStateManager.IsInState(MyGameStateType.Paused))
{
    // Handle paused state specific logic
}
```

## Common Use Cases

### Pause System

> **Note:** This example uses the legacy `Input` Manager (`Input.GetKeyDown`) for brevity. New projects should read the pause key via the Unity Input System — see [Input](https://oxheart.moomoo.games/1.2/Input/).

```csharp
using OxHeart.Core.GameState.Interfaces;
using OxHeart.Core.GameState.Enums;
using OxHeart.Core.ServiceManagement.Service;

public class PauseManager : MonoBehaviour
{
    private IGameStateManagerService _gameStateManager;

    void Start()
    {
        _gameStateManager = ServiceLocator.Instance.Get<IGameStateManagerService>();
    }

    void Update()
    {
        if (Input.GetKeyDown(KeyCode.Escape))
        {
            TogglePause();
        }
    }

    public void TogglePause()
    {
        if (_gameStateManager == null) return;

        if (_gameStateManager.IsInState(MyGameStateType.Gameplay))
        {
            _gameStateManager.ChangeState(MyGameStateType.Paused);
            Time.timeScale = 0f; // Freeze game time
        }
        else if (_gameStateManager.IsInState(MyGameStateType.Paused))
        {
            _gameStateManager.ChangeState(MyGameStateType.Gameplay);
            Time.timeScale = 1f; // Resume game time
        }
    }
}
```

### Game Over Handling

```csharp
using OxHeart.Core.GameState.Interfaces;
using OxHeart.Core.GameState.Enums;
using OxHeart.Core.ServiceManagement.Service;

public class PlayerHealth : MonoBehaviour
{
    private IGameStateManagerService _gameStateManager;

    void Start()
    {
        _gameStateManager = ServiceLocator.Instance.Get<IGameStateManagerService>();
    }

    public void HandlePlayerDeath()
    {
        if (_gameStateManager != null)
        {
            _gameStateManager.ChangeState(MyGameStateType.GameOver);
        }
    }
}
```

## Best Practices

1. **Define States Clearly**: Create specific states for distinct game phases
2. **Keep States Focused**: Each state should have a single responsibility
3. **Clean Up Resources**: Properly clean up resources in the `Exit()` method
4. **Scene Management**: Consider changing scenes within state Enter/Exit methods
5. **State Data**: Pass data between states using a shared context object if needed
6. **Avoid Cyclic Dependencies**: Don't have states directly reference each other

## When to Use a State Machine

A Game State Management system is crucial for organizing the flow and logic of almost any game beyond the very simplest. Here's why and when it comes into play:

1. Organizing Game Flow & Logic:

    - Use Case: Your game will have distinct phases: a main menu, active gameplay, a pause screen, a game over screen, settings menus, loading screens, etc.
    - Justification: A state machine clearly defines these phases. Each state encapsulates the specific logic, UI, input handling, and rules relevant only to that phase. This prevents your main game loop from becoming a massive, unmanageable series of if-else statements.
        - `MainMenuState`: Handles UI navigation, starting a new game, loading a saved game, opening settings. Input is for UI interaction.
        - `GameplayState`: Handles player input for character control, enemy AI, physics, scoring, win/loss conditions. Time is running.
        - `PausedState`: Freezes gameplay (often Time.timeScale = 0), shows a pause menu (Resume, Settings, Quit to Menu). Input is for menu interaction.
        - `LoadingState`: Shows a loading screen, loads/unloads scenes and assets, prepares the next state.

2. Decoupling Systems:

    - Use Case: Different systems in your game need to behave differently based on the current game phase. For example, the audio system plays menu music in `MainMenuState` and gameplay music/SFX in `GameplayState`. The input system processes UI clicks in menus but character actions in gameplay.
    - Justification: By listening to `AfterStateChangeEvent`, systems can react to state transitions without needing direct references to each other or to the `GameStateManager`. The `AudioManager` just needs to know "we entered Gameplay, so switch tracks," not why or how gameplay started. This reduces coupling and makes systems more modular and easier to maintain.

3. Managing Resources:

    - Use Case: You want to load heavy assets (like a large level or detailed characters) only when entering the gameplay state and unload them when returning to the main menu to save memory.
    - Justification: The `Enter()` method of a `GameplayState` can trigger asset loading, and its `Exit()` method can trigger unloading. A `LoadingState` can manage this process, showing progress to the player.

4. Controlling Game Rules and Behavior:

    - Use Case: Certain actions are only valid in specific states. Players can't move their character while in the `MainMenuState`. Enemies don't attack in `PausedState`.
    - Justification: Each state's `Update()` method implements the logic pertinent to that state. This naturally enforces game rules by only running the relevant code.

5. Simplifying Complex Transitions:

    - Use Case: Transitioning from gameplay to a game over screen might involve playing an animation, saving high scores, and then showing the game over UI with options.
    - Justification: This can be managed by a sequence of states (e.g., `Gameplay -> PreGameOverAnimation -> GameOver`) or by complex logic within the `Enter()` method of the `GameOverState`. The state machine provides a clear structure for these transitions.

6. Clear Entry and Exit Points:

    - Use Case: When pausing the game, you need to save the current `Time.timeScale`, display the pause menu, and potentially disable certain inputs. When unpausing, you need to restore `Time.timeScale`, hide the menu, and re-enable inputs.
    - Justification: The `Enter()` and `Exit()` methods of each state provide well-defined points to set up and tear down the conditions for that state, ensuring consistency and preventing logic from being scattered.

In essence, a Game State Manager acts as the central coordinator for the overall "mode" or "phase" your game is in, allowing other systems to query the current state or react to changes in a clean, organized manner. It's a foundational piece for building scalable and maintainable game logic.

## See Also

- [Events](https://oxheart.moomoo.games/1.2/Events/) — react to `AfterStateChangeEvent` across systems
- [Service Locator](https://oxheart.moomoo.games/1.2/ServiceLocator/) — how `IGameStateManagerService` is resolved
- [Input](https://oxheart.moomoo.games/1.2/Input/) — reading input per state with the Unity Input System
- [Getting Started](https://oxheart.moomoo.games/1.2/GettingStarted/)

## Sample

Import the **Game State Management** sample and open `GameStateFlow.unity`. `GameStateExample` registers the bundled `MainMenuState` / `GameplayState` / `PausedState` classes and drives transitions from on-screen buttons with a short transition log.
