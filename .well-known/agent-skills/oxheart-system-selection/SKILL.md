---
name: oxheart-system-selection
description: Choose OxHeart services for a Unity feature, identify dependencies and decide which state the game should own.
---

# Choose OxHeart systems for a feature

Use the [version list](https://oxheart.moomoo.games/latest/) to select the installed release before following the links below. For older releases, replace `latest` in each guide URL with the matching minor version.

## Which OxHeart service fits my feature?

Start with a player action and its observable result. Record what must persist, what other systems react to it and what the project already supplies. Match those needs to capabilities in the installed release.

| Need | First place to look | Decision to make |
| --- | --- | --- |
| Persist progress across sessions | Save System | Which domain owns the data and how is it versioned? |
| Change preferences such as resolution or volume | Game Settings | Which changes need confirmation or rollback? |
| Inform several independent listeners | Events & Game State | Who owns the state when no listener is present? |
| Show a temporary player message | Notifications and Localization | Which event should produce the localized message? |
| Repeatedly spawn short-lived effects | Object Pooling | Which state must be reset on reuse? |
| Load shared assets across scenes | Resources and Scene Management | Which object owns and releases each resource? |

## How do I verify service dependencies?

Check the [service dependencies](https://oxheart.moomoo.games/latest/ServiceDependencies/) against the enabled services in the active configuration. Trace the feature from input to its observable result. For example, when a player changes volume, verify that the new value reaches the audio service and that it survives a restart if persistence is required.

List each required service, what it owns and how the scene obtains it. Keep project-specific decisions in game code.

[Service registration](https://oxheart.moomoo.games/latest/ServiceLocator/)
