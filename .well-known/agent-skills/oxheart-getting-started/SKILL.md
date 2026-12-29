---
name: oxheart-getting-started
description: Install OxHeart in a Unity 6 project, configure the first scene and verify that the selected services start.
---

# Get started with OxHeart

Use the [version list](https://oxheart.moomoo.games/latest/) to select the installed release before following the links below. For older releases, replace `latest` in each guide URL with the matching minor version.

## How do I install OxHeart in a Unity project?

Check the Unity version, the installed OxHeart release and the project's existing package references. Keep the existing installation method when upgrading. For a fresh Asset Store import, check Addressables, Newtonsoft JSON and Unity UI in Package Manager first. Select versions compatible with the editor and the [OxHeart quickstart](https://oxheart.moomoo.games/latest/01_QUICKSTART/).

Import the purchased package with its samples. To separate import issues from scene setup, open the supplied Resource Loading sample, enter Play mode and try loading the thumbnail and opening its detail view. The sample already has an initializer.

## How do I configure my first scene?

1. Open the game's entry scene. Check for an existing `ImprovedGameInitializer` and project-owned configuration assets.
2. In **Tools → OxHeart → Setup Wizard**, enable the services the scene needs. For a first audio test, include audio and confirm an enabled AudioListener is present.
3. Keep generated assets in the game's Resources tree, typically `Assets/Resources/Configs/`. Review existing assets before accepting any overwrite.
4. Reuse the initializer or create one with the wizard. Check that its `ServiceConfiguration` and `ResourcePathConfig` references point to the intended assets. Save the scene and run the wizard's validation.

Start from the entry scene and wait for service readiness before resolving dependencies. Confirm that the selected service performs one observable action, such as playing a test clip. Report which scene, config assets and service you checked. If Play mode was unavailable, distinguish configuration checks from runtime verification.

[Setup Wizard guide](https://oxheart.moomoo.games/latest/SetupWizard/)
