---
agent:
  instructions: "Search OxHeart documentation with keywords or a question. Append &version=X.Y for a specific release."
  endpoint: "https://oxheart.moomoo.games/.well-known/search?q={query}"
  method: "GET"
  documentation: "https://oxheart.moomoo.games/search.md"
---

# Notification System

## Overview

The Notification Service provides a centralized and flexible system for managing and dispatching in-game notifications. It allows various game systems to send notifications and other systems to subscribe and react to them based on category or specific ID. This framework is designed to be robust, easy to use, and integrated with the OxHeart's core services like the Event Manager.

It supports different notification priorities, categories, custom data payloads, and automatic dismissal, making it suitable for a wide range of use cases from simple system messages to complex gameplay alerts.

## Quick Start

1. Enable **Enable Notification Service** in your `ServiceConfiguration` asset. `ImprovedGameInitializer` registers the service automatically when the toggle is on. Auto-dismiss timing runs on the Time Service (enabled by default), so there is nothing else to wire up.
2. Send a notification from any MonoBehaviour via the extension method:

```csharp
using OxHeart.Core.Notifications.Extensions;
using OxHeart.Core.Notifications.Service;

this.SendNotification("Level Up!", "You reached level 5!",
    NotificationCategory.Gameplay, NotificationPriority.High);
```

3. React by subscribing to a category or ID — see the Usage Examples below.

## Core Components

### `INotificationService` (`Interfaces/INotificationService.cs`)
The main interface defining the contract for the notification system. It outlines methods for sending, subscribing, managing, and configuring notifications.

### `NotificationService` (`Service/NotificationService.cs`)
The concrete implementation of `INotificationService`. It handles the logic for:
- Storing subscribers (by category and ID).
- Managing active notifications.
- Maintaining a history of notifications.
- Dispatching notifications to subscribers.
- Integrating with `IEventManager` to broadcast global notification events.
- Handling notification categories and their enabled states.
- Scheduling auto-dismissal of notifications.

### `INotification` (`Interfaces/INotification.cs`)
Interface representing a single notification. It defines properties like `Id`, `Title`, `Message`, `Priority`, `Category`, `Data`, `Timestamp`, `Duration`, and `IsPersistent`.

### `Notification` (`Data/Notification.cs`)
The default concrete implementation of `INotification`. It provides constructors for creating new notifications and manages their data. Custom notification types should typically inherit from this class or implement `INotification`.

### `NotificationCategory` (`Providers/NotificationCategory.cs`)
An enum defining different categories for notifications (e.g., `UI`, `System`, `Gameplay`, `Level`, `Combat`, `Achievement`, `Error`). This allows for broad-stroke subscription and filtering.

### `NotificationPriority` (`Providers/NotificationPriority.cs`)
An enum defining the priority levels for notifications (e.g., `Low`, `Normal`, `High`, `Critical`). This can be used by UI systems to display notifications differently.

### `NotificationEvents` (`Events/NotificationEvents.cs`)
A static class defining global game events related to notifications, which are broadcast via the `IEventManager`:
- `NotificationSent`: Fired when a notification is successfully sent.
- `NotificationDismissed`: Fired when a notification is manually dismissed.
- `NotificationExpired`: Fired when a notification's duration ends and it's auto-dismissed.

### `NotificationExtensions` (`Extensions/NotificationExtensions.cs`)
Provides convenient extension methods for `MonoBehaviour`s to easily send and subscribe/unsubscribe to notifications without needing to directly fetch the `INotificationService` instance every time.

### `NotificationHelper` (`Service/NotificationService.cs`)
An internal `MonoBehaviour` singleton that `NotificationService` creates on-demand **only as a fallback** — to run the auto-dismiss coroutine when no `ITimeService` is available. Under the default configuration (Time Service enabled) it is never created, and it is `internal`, so game code neither creates nor references it. It self-applies `DontDestroyOnLoad` and is destroyed on service shutdown.

## Key Features

- **Flexible Sending:** Send notifications by providing full `INotification` objects or by specifying individual parameters (title, message, category, etc.).
- **Targeted Subscriptions:**
    - Subscribe to all notifications of a specific `NotificationCategory`.
    - Subscribe to notifications with a specific `Id` (useful for unique, identifiable events).
- **Active Notification Management:**
    - Retrieve a list of currently active (non-dismissed, non-expired) notifications.
    - Clear active notifications, optionally filtered by category.
    - Manually dismiss a specific notification by its ID.
- **Notification History:**
    - Maintains a configurable history of recently sent notifications.
    - Retrieve a portion of the history.
- **Category Management:**
    - Enable or disable entire notification categories at runtime. Notifications sent to a disabled category will be ignored.
- **Auto-Dismissal:**
    - Notifications with a `Duration > 0` and `IsPersistent = false` are automatically dismissed after their duration — except `Critical`-priority notifications, which never auto-dismiss. Auto-dismiss is driven by the `ITimeService` scheduler; the internal `NotificationHelper` coroutine is used only as a fallback when no Time Service is registered.
- **Custom Data Payloads:** Attach arbitrary data to notifications using a `Dictionary<string, object>`.
- **Event System Integration:** Global events (`NotificationSent`, `NotificationDismissed`, `NotificationExpired`) are broadcast, allowing any system to listen and react without direct subscription to the `NotificationService`.
- **Thread Safety Considerations:** Uses `ConcurrentDictionary` for subscriber and active notification collections, providing a degree of thread safety for dictionary operations. List modifications within these dictionaries are not inherently thread-safe if accessed from multiple threads simultaneously (primarily a concern if extending the system for multi-threaded send/subscribe).
- **Ease of Use:** Extension methods simplify common operations for `MonoBehaviour` scripts.

## Setup and Registration

To use the `NotificationService`, it needs to be instantiated and registered with your `ServiceLocator` (or equivalent dependency injection system). You do not create or place a `NotificationHelper` — the service manages auto-dismiss itself (via the Time Service, or an internally-created fallback helper when no Time Service is present).

**Example Registration (in your bootstrapper, or via `ImprovedGameInitializer`):**

**Note**: With `ImprovedGameInitializer`, the `NotificationService` is automatically registered when enabled in `ServiceConfiguration`. Auto-dismiss runs on the Time Service (enabled by default), so no `NotificationHelper` is created. You typically don't need to manually register the service.

```
// In ServiceConfiguration ScriptableObject
Enable Notification Service: [x]
```

For custom initialization or manual setup:

```csharp
using OxHeart.Core.Events.Interfaces;
using OxHeart.Core.Notifications.Interfaces;
using OxHeart.Core.Notifications.Service;
using OxHeart.Core.ServiceManagement.Service;
using UnityEngine;

public class CustomNotificationSetup : MonoBehaviour
{
    protected void RegisterNotificationSystem()
    {
        // Ensure IEventManager is already registered
        var eventManager = ServiceLocator.Instance.Get<IEventManager>();
        if (eventManager == null)
        {
            Debug.LogError("IEventManager not found. NotificationService requires it.");
            return;
        }

        // Create and register notification service
        var notificationService = new NotificationService(eventManager);
        ServiceLocator.Instance.Register<INotificationService>(notificationService);
        notificationService.Initialize();

        // Auto-dismiss is handled by the service itself: it uses the ITimeService scheduler when one
        // is registered, and otherwise creates its own internal fallback helper on demand. You do not
        // create or persist a NotificationHelper (it is internal to the engine).

        Debug.Log("NotificationService registered.");
    }
}
```
**Note:** The service persists across scene loads through the `ServiceLocator`. If a fallback helper is ever created (no Time Service registered), it self-applies `DontDestroyOnLoad` and is cleaned up on service shutdown — there is nothing for you to manage.

## Usage Examples

### Sending Notifications

**From a MonoBehaviour (using extension methods):**

```csharp
using OxHeart.Core.Notifications.Extensions;
using OxHeart.Core.Notifications.Service;
using UnityEngine;
using System.Collections.Generic;

public class GameplayManager : MonoBehaviour
{
    public void PlayerLeveledUp(int newLevel)
    {
        // Simple notification
        this.SendNotification("Level Up!", $"You reached level {newLevel}!", NotificationCategory.Gameplay, NotificationPriority.High);
    }

    public void QuestCompleted(string questName)
    {
        // Notification with custom data and duration
        var data = new Dictionary<string, object> { { "questId", questName }, { "rewardGold", 100 } };
        this.SendNotification(
            title: "Quest Complete",
            message: $"You completed: {questName}",
            category: NotificationCategory.Gameplay,
            priority: NotificationPriority.Normal,
            duration: 5f, // Auto-dismiss after 5 seconds
            data: data
        );
    }

    public void SendCustomNotificationObject()
    {
        // Using a pre-defined custom notification type (see Creating Custom Notification Types below)
        // var customNotification = new MyCustomNotification(...);
        // this.SendNotification(customNotification);
    }
}
```

**Directly via the service instance:**

```csharp
var notificationService = ServiceLocator.Instance.Get<INotificationService>();
notificationService.Send("System Alert", "Maintenance soon.", NotificationCategory.System, NotificationPriority.Critical);
```

### Subscribing to Notifications

**From a MonoBehaviour (using extension methods):**

```csharp
using OxHeart.Core.Notifications.Extensions;
using OxHeart.Core.Notifications.Interfaces;
using OxHeart.Core.Notifications.Service;
using UnityEngine;

public class UIManager : MonoBehaviour
{
    void Start()
    {
        // Subscribe to all Gameplay notifications
        this.SubscribeToNotifications(NotificationCategory.Gameplay, HandleGameplayNotification);

        // Subscribe to a specific system notification by ID (if known)
        // var notificationService = ServiceLocator.Instance.Get<INotificationService>();
        // notificationService.Subscribe("SpecificSystemEventID", HandleSpecificNotification);
    }

    private void HandleGameplayNotification(INotification notification)
    {
        Debug.Log($"[UI] Gameplay Notification: {notification.Title} - {notification.Message}");
        // Update UI elements based on notification.Category, notification.Id, or notification.Data
        if (notification.Data.TryGetValue("rewardGold", out object goldValue))
        {
            Debug.Log($"Player received {goldValue} gold!");
        }
    }

    private void HandleSpecificNotification(INotification notification)
    {
        Debug.Log($"[UI] Specific Notification Received: {notification.Title}");
    }

    void OnDestroy()
    {
        // IMPORTANT: Always unsubscribe to prevent memory leaks and errors
        this.UnsubscribeFromNotifications(NotificationCategory.Gameplay, HandleGameplayNotification);
        // var notificationService = ServiceLocator.Instance.Get<INotificationService>();
        // notificationService?.Unsubscribe("SpecificSystemEventID", HandleSpecificNotification);
    }
}
```

### Listening to Global Notification Events

Any system can listen to the global notification events broadcast by the `IEventManager`.

```csharp
using OxHeart.Core.Events.Interfaces;
using OxHeart.Core.Events.Providers;
using OxHeart.Core.Notifications.Events;
using UnityEngine;

public class GlobalNotificationLogger : MonoBehaviour,
    IEventListener<NotificationEvents.NotificationSent>
{
    void OnEnable()  => this.EventStartListening<NotificationEvents.NotificationSent>();
    void OnDisable() => this.EventStopListening<NotificationEvents.NotificationSent>();

    public void OnGameEvent(NotificationEvents.NotificationSent gameEvent)
    {
        Debug.Log($"Global Event: Notification Sent - ID: {gameEvent.Notification.Id}, Title: {gameEvent.Notification.Title}");
    }
}
```

## Creating Custom Notification Types

You can create specialized notification classes by inheriting from `Notification` or implementing `INotification` directly. This is useful for strongly-typed data payloads.

**Example `PlayerDamageNotification.cs`:**

```csharp
// In a new file, e.g., PlayerDamageNotification.cs
using OxHeart.Core.Notifications.Data;
using OxHeart.Core.Notifications.Service;
using System.Collections.Generic;

public class PlayerDamageNotification : Notification
{
    public float DamageAmount { get; }
    public string DamageSource { get; }

    public PlayerDamageNotification(float damageAmount, string damageSource, bool criticalHit)
        : base(
            title: criticalHit ? "Critical Hit!" : "Damage Taken",
            message: $"You took {damageAmount} damage from {damageSource}.",
            category: NotificationCategory.Gameplay,
            priority: criticalHit ? NotificationPriority.High : NotificationPriority.Normal,
            duration: 2f // Show for 2 seconds
          )
    {
        DamageAmount = damageAmount;
        DamageSource = damageSource;

        // Add to custom data payload
        Data["damageAmount"] = damageAmount;
        Data["damageSource"] = damageSource;
        Data["isCritical"] = criticalHit;
    }
}
```

**Sending the custom notification:**
```csharp
// In some combat script
var damageNotification = new PlayerDamageNotification(25f, "Goblin Archer", false);
this.SendNotification(damageNotification); // Using MonoBehaviour extension
```

## Advanced Usage & Extensibility

The NotificationSystem sample (see `Samples/NotificationSystem/README.md`) provides examples of more advanced scenarios:
-   **UI Integration:** Displaying popups, updating health bars from your UI controllers.
-   **Gameplay System Integration:** Reacting to gameplay conditions, sending damage/power-up notifications.
-   **Level Flow Integration:** Broadcasting level-wide conditions.
-   **Performance-Optimized Notification Queue:** For scenarios with very high notification throughput.
-   **Configuration-Driven Service:** Extending `NotificationService` to be configured by a `ScriptableObject`.
-   **Animated UI Displays:** Creating more dynamic visual feedback for notifications.
-   **Editor Debug Tools:** For testing and inspecting notifications during development.

Refer to that document for detailed code examples of these advanced patterns.

## Best Practices

-   **Unsubscribe:** Always unsubscribe from notifications in `OnDestroy` (or when the listener is no longer needed) to prevent memory leaks and errors.
-   **Use Categories and Priorities:** Leverage categories and priorities to allow for flexible filtering and differentiated UI treatment.
-   **Specific IDs for Unique Events:** Use the ID-based subscription for notifications that are unique and require a very specific handler.
-   **Custom Data for Context:** Use the `Data` dictionary to pass along any relevant contextual information with your notifications.
-   **Global Events for Broad Impact:** Use the `IEventManager` integration if many unrelated systems need to be aware of notification lifecycle events without direct coupling.
-   **Keep Payloads Lean:** While flexible, avoid putting excessively large objects directly into the `Data` dictionary if performance is critical. Consider passing IDs or references instead.
-   **Leave Auto-Dismiss to the Service:** Keep the Time Service enabled and let the service drive auto-dismiss. You do not need to create, place, or persist any helper object — that is handled internally.

## Troubleshooting

**Notifications are never received**
- Confirm **Enable Notification Service** is on in `ServiceConfiguration`, and resolve via the interface: `ServiceLocator.Instance.Get<INotificationService>()`.
- The target `NotificationCategory` may be disabled at runtime — notifications sent to a disabled category are ignored.

**Auto-dismiss (duration) doesn't fire**
- Under the default configuration, auto-dismiss is driven by the `ITimeService` scheduler, so confirm **Enable Time Service** is on in `ServiceConfiguration` (it is by default).
- When no Time Service is registered, the service falls back to an internal coroutine helper, which requires the main thread — sending a notification from a background thread skips auto-dismiss with a warning.
- `Critical`-priority notifications never auto-dismiss by design; lower the priority (or dismiss manually) if you expect it to expire.

## Displaying notifications on screen (`NotificationPresenter`)

The service is headless — it manages notification state and raises events, but draws nothing.
`NotificationPresenter` (in the `OxHeart-Samples` assembly) is a drop-in default renderer: add it to any
GameObject in an initialized scene (with the Notification and Event services enabled) and sent notifications
appear as stacked, priority-coloured toasts. It builds its own uGUI canvas at runtime, so no prefab or scene
setup is required.

```csharp
// Anywhere after the engine is initialized:
gameObject.AddComponent<OxHeart.Samples.NotificationPresenter>();
```

The presenter is a pure view of the bus events: it adds a toast on `NotificationSent` and removes it on
`NotificationExpired` or `NotificationDismissed`. Because the service owns expiry — and never auto-dismisses
`Critical` or persistent notifications — the presenter runs no timers of its own, so those toasts stay until
dismissed. Tune how many show at once with `MaxVisibleToasts` (default 5; the oldest is dropped from the
display when exceeded). It's a starting point — copy and restyle it for a shipping game; the engine core has
no dependency on it.

## See Also

- [Events](https://oxheart.moomoo.games/1.2/Events/) — `NotificationSent` / `NotificationDismissed` / `NotificationExpired` events
- [Service Locator](https://oxheart.moomoo.games/1.2/ServiceLocator/) — resolving `INotificationService`
- [Getting Started](https://oxheart.moomoo.games/1.2/GettingStarted/)

This Notification Service provides a powerful and adaptable foundation for handling various types of in-game communication.
