---
name: oxheart-troubleshooting
description: Diagnose OxHeart startup timeouts, missing Unity services and configuration errors by tracing the first failure and comparing working scenes.
---

# Diagnose OxHeart startup problems

Use the [version list](https://oxheart.moomoo.games/latest/) to select the installed release before following the links below. For older releases, replace `latest` in each guide URL with the matching minor version.

## Why does initialization time out?

Record the Unity and OxHeart versions, the entry scene and the earliest relevant Console error with its stack trace. Reproduce from a fresh Play session. An earlier compile error, missing asset or startup exception can cause several later lookup failures.

1. Check the entry scene for the expected `ImprovedGameInitializer`. Inspect its references to `ServiceConfiguration` and `ResourcePathConfig`.
2. Run **Tools → OxHeart → Setup Wizard** validation against the project's actual config folder. Check the asset names, Resources paths and enabled services before generating replacements.
3. Check when the failing code runs. For startup that depends on services, use the installed release's readiness callback, such as `ServiceAwaiter.WaitForServices(this, OnReady, OnTimeout)`. Log the failure in the timeout path. Increasing a delay can conceal a missing dependency.
4. Replay the same path and check the first error again. If it moved, trace the new failure separately.

## Why is one service missing after startup?

Compare the interface and registration key requested by the consumer with the configured implementation. Use `TryGet<T>` or `IsRegistered<T>` for optional dependencies. For required services, surface the missing dependency with its name and the active scene.

If the service works in a sample, compare the sample's bootstrap and config assignments to the failing scene. If a scene works in isolation, repeat the transition from the game's normal entry point to check for duplicate initialization or stale references.

Report the first failing step, the smallest change that fixed it and the result of rerunning the original scene sequence.

[Service locator guide](https://oxheart.moomoo.games/latest/ServiceLocator/) · [Wizard validation](https://oxheart.moomoo.games/latest/SetupWizard/)
