---
agent:
  instructions: "Search OxHeart documentation with keywords or a question. Append &version=X.Y for a specific release."
  endpoint: "https://oxheart.moomoo.games/.well-known/search?q={query}"
  method: "GET"
  documentation: "https://oxheart.moomoo.games/search.md"
---

# OxHeart Localization System

## Overview

The OxHeart Localization System enables seamless multi-language support for your game with runtime language switching, localized assets, and formatting for numbers, dates, and currencies. It's built for performance with LRU caching and supports language fallback chains for missing translations.

## Core Features

- **Multi-Language Support**: Support for any Unity `SystemLanguage`
- **Runtime Language Switching**: Change language dynamically without restarting
- **CSV-Based Storage**: Easy-to-edit CSV files for translators
- **Language Fallback**: Serializable fallback chain for missing translations
- **Asset Localization**: Localized sprites, audio, and other Unity assets
- **Font Localization**: Per-language font switching for CJK, Arabic, Cyrillic, etc.
- **Plural Rules**: CLDR plural categories (zero/one/two/few/many/other) for 30+ languages
- **Case Transforms**: UpperCase, LowerCase, TitleCase, UpperFirst applied after lookup
- **RTL Support**: Automatic text direction, alignment flipping, and correct ordering of numbers and Latin text inside Hebrew (TextMeshPro). Arabic letter shaping is not included — see [RTL Language Support](#rtl-language-support)
- **Per-Language Memory**: Split CSV files, load/unload per language, auto-split on build
- **Localized Audio**: Component-based audio clip switching on language change
- **Text Formatting**: Culture-specific number, date, and currency formatting
- **Parameter Substitution**: Dynamic text with named parameters
- **LRU Caching**: Performance-optimized with configurable cache size
- **Event System Integration**: React to language changes across your game
- **ServiceAwaiter Compatible**: Safe initialization with other engine services

## Requirements

- OxHeart with ImprovedGameInitializer
- TextMeshPro (recommended for UI text)
- CSV localization file `StringTable.csv` in `Resources/Localization/Tables/`
- LocalizationConfig asset in `Resources/Configs/`

## Setup & Configuration

### 1. Create LocalizationConfig Asset

1. Right-click in Project: `Create > OxHeart > Localization > Config`
2. Name it `DefaultLocalizationConfig`
3. Place it in `Assets/[YourProject]/Resources/Configs/`

**IMPORTANT: Config MUST be in Resources folder**

Configure the asset:

```
Default Language: English
Use System Language: [x]
Supported Languages:
├── English
├── Spanish
├── French
├── German
└── Japanese

Localization Format: CSV
Localization Tables Path: "Localization/Tables"  (within Resources folder)

Language Fallbacks:
├── Spanish → English
├── French → English
├── German → English
└── Japanese → English

String Cache Size: 1000
Use Lazy Loading: [x]
Preload All Languages: (load on-demand for better performance)
```

### 2. Configure ImprovedGameInitializer

Ensure localization is enabled in `ServiceConfiguration`:

```csharp
Enable Localization Service: [x]
```

### 3. Create CSV Localization File

Create a CSV file at:
```
Assets/[YourProject]/Resources/Localization/Tables/StringTable.csv
```

**File Structure (editor):**
```
Resources/
└── Localization/
    └── Tables/
        └── StringTable.csv   # Monolithic file — source of truth
```

**At build time** (or via menu: Tools > OxHeart > Localization > Split CSV by Language), per-language files are generated automatically for better runtime memory:
```
Resources/
└── Localization/
    └── Tables/
        ├── StringTable.csv              # Source of truth (editor)
        ├── StringTable_English.csv      # Auto-generated (Key,Value)
        ├── StringTable_French.csv
        └── StringTable_German.csv
```

**CSV File Format** (`StringTable.csv`):

The CSV header must use **SystemLanguage enum names** exactly. All translations for all languages are in ONE file:

```csv
Key,English,Spanish,French,German,Japanese
UI_PLAY,Play,Jugar,Jouer,Spielen,プレイ
UI_QUIT,Quit,Salir,Quitter,Beenden,終了
UI_SETTINGS,Settings,Configuración,Paramètres,Einstellungen,設定
UI_BACK,Back,Atrás,Retour,Zurück,戻る
UI_CONTINUE,Continue,Continuar,Continuer,Fortsetzen,続ける
UI_NEW_GAME,New Game,Nuevo Juego,Nouvelle Partie,Neues Spiel,新しいゲーム
GAME_PAUSED,Game Paused,Juego Pausado,Jeu en Pause,Spiel Pausiert,一時停止
GAME_OVER,Game Over,Juego Terminado,Fin du Jeu,Spiel Vorbei,ゲームオーバー
PLAYER_HEALTH,Health,Salud,Santé,Gesundheit,体力
PLAYER_SCORE,Score: {0},Puntuación: {0},Score: {0},Punktzahl: {0},スコア: {0}
ITEM_SWORD_NAME,Iron Sword,Espada de Hierro,Épée de Fer,Eisenschwert,鉄の剣
ITEM_SWORD_DESC,A sturdy blade for beginners,Una hoja resistente para principiantes,Une lame robuste pour débutants,Eine robuste Klinge für Anfänger,初心者向けの丈夫な刃
DIALOG_WELCOME,Welcome {name}!,¡Bienvenido {name}!,Bienvenue {name}!,Willkommen {name}!,ようこそ {name}！
TUTORIAL_MOVE,Use WASD to move,Usa WASD para moverte,Utilisez WASD pour vous déplacer,Verwende WASD zum Bewegen,WASDで移動
ACHIEVEMENT_UNLOCK,Achievement Unlocked: {achievement},Logro Desbloqueado: {achievement},Succès Débloqué: {achievement},Erfolg Freigeschaltet: {achievement},実績解除: {achievement}
```

**Important CSV Rules:**
1. **Header row** must contain "Key" followed by SystemLanguage enum names (e.g., "English", "Spanish", "French")
2. **One row per key** with all language translations
3. Use `{parameterName}` or `{0}` for parameter substitution
4. Use double quotes if your text contains commas: `"Hello, world!"`

## Getting Started

### Accessing the Localization Service

```csharp
using OxHeart.Core.Localization.Interfaces;
using OxHeart.Core.ServiceManagement.Service;
using OxHeart.Runtime;
using UnityEngine;

public class LocalizedUI : MonoBehaviour
{
    private ILocalizationService _localization;

    void Start()
    {
        ServiceAwaiter.WaitForServices(this, OnServicesReady, OnTimeout);
    }

    private void OnServicesReady()
    {
        _localization = ServiceLocator.Instance.Get<ILocalizationService>();

        if (_localization == null)
        {
            Debug.LogError("Localization Service not found!");
            return;
        }

        // Subscribe to language change events
        _localization.OnLanguageChanged += OnLanguageChanged;

        // Update UI with current language
        UpdateUIText();
    }

    private void OnTimeout()
    {
        Debug.LogError("Services initialization timeout");
    }

    private void OnLanguageChanged(SystemLanguage newLanguage)
    {
        Debug.Log($"Language changed to: {newLanguage}");
        UpdateUIText();
    }

    private void UpdateUIText()
    {
        // Localized text will be shown in examples below
    }

    void OnDestroy()
    {
        if (_localization != null)
        {
            _localization.OnLanguageChanged -= OnLanguageChanged;
        }
    }
}
```

## Basic Usage

> **Canonical API:** Build a `LocString` (table + key) and call `_localization.Format(loc)` (add `using OxHeart.Core.Localization.LocString;`). The string-key `GetText` / `GetTextFormatted` calls are `[Obsolete]` — still functional (warning-only), but new code should use `LocString`. See [Localization Migration](https://oxheart.moomoo.games/1.3/LOCALIZATION_MIGRATION/).

### Simple Text Localization

```csharp
public class MenuUI : MonoBehaviour
{
    private ILocalizationService _localization;

    [SerializeField] private TextMeshProUGUI playButtonText;
    [SerializeField] private TextMeshProUGUI quitButtonText;
    [SerializeField] private TextMeshProUGUI settingsButtonText;

    void Start()
    {
        _localization = ServiceLocator.Instance.Get<ILocalizationService>();
        UpdateButtonText();
    }

    private void UpdateButtonText()
    {
        // Canonical pattern: build a LocString (table + key) and Format it.
        // Requires: using OxHeart.Core.Localization.LocString;
        playButtonText.text = _localization.Format(new LocString(LocTable.UI, "UI_PLAY"));
        quitButtonText.text = _localization.Format(new LocString(LocTable.UI, "UI_QUIT"));
        settingsButtonText.text = _localization.Format(new LocString(LocTable.UI, "UI_SETTINGS"));
    }
}
```

### Text with Parameters

```csharp
public class PlayerUI : MonoBehaviour
{
    private ILocalizationService _localization;

    [SerializeField] private TextMeshProUGUI scoreText;
    [SerializeField] private TextMeshProUGUI welcomeText;

    void Start()
    {
        _localization = ServiceLocator.Instance.Get<ILocalizationService>();
    }

    // Method 1: Using string.Format style
    public void UpdateScore(int score)
    {
        // CSV: PLAYER_SCORE,Score: {score}
        scoreText.text = _localization.Format(new LocString(LocTable.UI, "PLAYER_SCORE", new DynamicVar("score", score)));
    }

    // Method 2: Using named parameters (Dictionary)
    public void ShowWelcome(string playerName)
    {
        // CSV: DIALOG_WELCOME,Welcome {name}!
        var parameters = new Dictionary<string, string>
        {
            { "name", playerName }
        };

        welcomeText.text = _localization.GetText("DIALOG_WELCOME", parameters);
    }

    // Complex example with multiple parameters
    public void ShowAchievement(string achievementName, int points)
    {
        // CSV: ACHIEVEMENT_DETAILS,You unlocked {achievement} and earned {points} points!
        var parameters = new Dictionary<string, string>
        {
            { "achievement", achievementName },
            { "points", points.ToString() }
        };

        string message = _localization.GetText("ACHIEVEMENT_DETAILS", parameters);
        Debug.Log(message);
    }
}
```

## Changing Languages

### Language Selection Menu

```csharp
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.UI;
using TMPro;

public class LanguageSelector : MonoBehaviour
{
    private ILocalizationService _localization;

    [SerializeField] private TMP_Dropdown languageDropdown;

    void Start()
    {
        _localization = ServiceLocator.Instance.Get<ILocalizationService>();

        // Populate dropdown with available languages
        PopulateLanguageDropdown();

        // Set current selection
        SetCurrentLanguageInDropdown();

        // Listen for dropdown changes
        languageDropdown.onValueChanged.AddListener(OnLanguageDropdownChanged);
    }

    private void PopulateLanguageDropdown()
    {
        languageDropdown.ClearOptions();

        var availableLanguages = _localization.AvailableLanguages;
        List<string> languageNames = new List<string>();

        foreach (var language in availableLanguages)
        {
            languageNames.Add(GetLanguageDisplayName(language));
        }

        languageDropdown.AddOptions(languageNames);
    }

    private void SetCurrentLanguageInDropdown()
    {
        var currentLanguage = _localization.CurrentLanguage;
        var availableLanguages = _localization.AvailableLanguages;

        for (int i = 0; i < availableLanguages.Count; i++)
        {
            if (availableLanguages[i] == currentLanguage)
            {
                languageDropdown.value = i;
                break;
            }
        }
    }

    private void OnLanguageDropdownChanged(int index)
    {
        var availableLanguages = _localization.AvailableLanguages;

        if (index >= 0 && index < availableLanguages.Count)
        {
            SystemLanguage selectedLanguage = availableLanguages[index];
            _localization.SetLanguage(selectedLanguage);

            Debug.Log($"Language changed to: {selectedLanguage}");
        }
    }

    private string GetLanguageDisplayName(SystemLanguage language)
    {
        // Return user-friendly names
        switch (language)
        {
            case SystemLanguage.English: return "English";
            case SystemLanguage.Spanish: return "Español";
            case SystemLanguage.French: return "Français";
            case SystemLanguage.German: return "Deutsch";
            case SystemLanguage.Japanese: return "日本語";
            case SystemLanguage.ChineseSimplified: return "简体中文";
            case SystemLanguage.ChineseTraditional: return "繁體中文";
            case SystemLanguage.Korean: return "한국어";
            case SystemLanguage.Portuguese: return "Português";
            case SystemLanguage.Russian: return "Русский";
            default: return language.ToString();
        }
    }
}
```

### Programmatic Language Change

```csharp
public class LanguageManager : MonoBehaviour
{
    private ILocalizationService _localization;

    void Start()
    {
        _localization = ServiceLocator.Instance.Get<ILocalizationService>();
    }

    public void SetEnglish()
    {
        _localization.SetLanguage(SystemLanguage.English);
    }

    public void SetSpanish()
    {
        _localization.SetLanguage(SystemLanguage.Spanish);
    }

    public void SetFrench()
    {
        _localization.SetLanguage(SystemLanguage.French);
    }

    public void GetCurrentLanguage()
    {
        SystemLanguage current = _localization.CurrentLanguage;
        Debug.Log($"Current language: {current}");
    }

    public void ListAvailableLanguages()
    {
        var languages = _localization.AvailableLanguages;
        Debug.Log($"Available languages: {string.Join(", ", languages)}");
    }
}
```

### Preloading a Language (Async)

`SetLanguage` loads and parses the target language's string tables synchronously, so switching to
a language for the first time can cause a brief hitch that scales with table size. To avoid that
hitch at the moment of the switch, pre-load the language ahead of time — for example while a
loading screen or settings panel is visible — with `PreloadLanguageAsync`:

```csharp
// Warm the language before you need it (e.g. on a loading screen).
await _localization.PreloadLanguageAsync(SystemLanguage.Japanese);

// ...later, the actual switch is now hitch-free because the tables are already resident.
_localization.SetLanguage(SystemLanguage.Japanese);
```

If you want to switch immediately but still avoid the load hitch, `SetLanguageAsync` does both in
one call — it pre-loads the target off-frame and then performs the switch:

```csharp
// Pre-loads the tables, then switches (raising OnLanguageChanged) — no main-thread hitch.
await _localization.SetLanguageAsync(SystemLanguage.Japanese);
```

`SetLanguageAsync` is equivalent in outcome to `SetLanguage` (same `OnLanguageChanged` event, same
fallback to the default language for an unsupported language) — it just loads without blocking.

Notes:
- Preloading does **not** change the current language and raises no `OnLanguageChanged` event — it
  only warms the tables. Await it before calling `SetLanguage` to guarantee the switch is instant.
- It is safe to call for an already-loaded language (no-op) and to call concurrently for the same
  language (the in-flight load is shared).
- The engine's providers spread the table I/O across frames via `Resources.LoadAsync`. One caveat:
  the per-table CSV scan uses `Resources.LoadAll`, which has no async variant, so that portion is
  not spread — for fully off-frame loading, host your tables through Addressables.
- `PreloadLanguageAsync` is additive. A custom `ILocalizationService` that does not implement it
  gets a no-op default, and a custom `IStringProvider` that does not implement `LoadLanguageAsync`
  falls back to the synchronous `LoadLanguage`.

## Localizing UI Components

### Auto-Updating Text Component

Create a component that automatically updates when language changes:

```csharp
using OxHeart.Core.Localization.Interfaces;
using OxHeart.Core.ServiceManagement.Service;
using UnityEngine;
using TMPro;

[RequireComponent(typeof(TextMeshProUGUI))]
public class LocalizedText : MonoBehaviour
{
    private ILocalizationService _localization;
    private TextMeshProUGUI _textComponent;

    [SerializeField] private string localizationKey;
    [SerializeField] private bool updateOnLanguageChange = true;

    void Awake()
    {
        _textComponent = GetComponent<TextMeshProUGUI>();
    }

    void Start()
    {
        _localization = ServiceLocator.Instance.Get<ILocalizationService>();

        if (_localization != null)
        {
            if (updateOnLanguageChange)
            {
                _localization.OnLanguageChanged += OnLanguageChanged;
            }

            UpdateText();
        }
    }

    private void OnLanguageChanged(SystemLanguage newLanguage)
    {
        UpdateText();
    }

    private void UpdateText()
    {
        if (_localization != null && !string.IsNullOrEmpty(localizationKey))
        {
            _textComponent.text = _localization.GetText(localizationKey);
        }
    }

    public void SetKey(string key)
    {
        localizationKey = key;
        UpdateText();
    }

    void OnDestroy()
    {
        if (_localization != null)
        {
            _localization.OnLanguageChanged -= OnLanguageChanged;
        }
    }
}
```

### Dynamic UI Updates

```csharp
public class DynamicUIManager : MonoBehaviour
{
    private ILocalizationService _localization;

    [SerializeField] private TextMeshProUGUI[] allUIText;

    void Start()
    {
        _localization = ServiceLocator.Instance.Get<ILocalizationService>();
        _localization.OnLanguageChanged += OnLanguageChanged;

        UpdateAllUI();
    }

    private void OnLanguageChanged(SystemLanguage newLanguage)
    {
        UpdateAllUI();
    }

    private void UpdateAllUI()
    {
        // Find all LocalizedText components in scene
        var localizedComponents = FindObjectsByType<LocalizedText>(FindObjectsSortMode.None);

        foreach (var component in localizedComponents)
        {
            // Components will auto-update if they're subscribed
        }

        // Manually update other UI elements
        UpdateMenus();
        UpdateDialogs();
        UpdateTooltips();
    }

    private void UpdateMenus() { /* Update menu text */ }
    private void UpdateDialogs() { /* Update dialog text */ }
    private void UpdateTooltips() { /* Update tooltip text */ }

    void OnDestroy()
    {
        if (_localization != null)
        {
            _localization.OnLanguageChanged -= OnLanguageChanged;
        }
    }
}
```

## Font Localization

When switching to a language whose characters don't exist in the current font (e.g., Korean, Japanese, Arabic), you need per-language font switching.

### Setup

1. **Create a LocalizedFontConfig asset**: Right-click > `Create > OxHeart > Localization > Font Config`
2. Set a **default TMP font** (used for languages without a specific entry)
3. Add per-language entries with the appropriate font, optional fallbacks, and size scale
4. Assign the asset to your `LocalizationConfig`'s **Font Config** field

### LocalizedFontConfig Fields

```
Default Font: NotoSans-Regular (TMP)        ← used when no language-specific entry
Default Legacy Font: Arial                   ← for legacy UI.Text components

Language Fonts:
├── Korean
│   ├── TMP Font: NotoSansKR-Regular
│   ├── Fallbacks: [NotoSansCJK]
│   ├── Legacy Font: (none)
│   └── Size Scale: 1.2                     ← multiplied with designer-set font size
├── Japanese
│   ├── TMP Font: NotoSansJP-Regular
│   ├── Fallbacks: [NotoSansJP-Kanji-Ext]   ← extra glyph sources while Japanese is active
│   └── Size Scale: 1.1
└── Arabic
    ├── TMP Font: NotoSansArabic-Regular
    └── Size Scale: 1.0
```

### Fallback Fonts

The **Fallbacks** list on a language entry is appended to that entry's TMP font's own fallback
list while the language is active, and removed again when you switch language or the service
shuts down. Fonts already in the TMP font's fallback list are left alone. Use it when one font
asset can't hold every glyph the language needs — for example a Japanese font built from a
common-kanji subset, with a second asset carrying the rest. If an entry has no TMP font of its
own, the fallbacks attach to the **Default Font**.

### Japanese and Chinese Fonts

Japanese and Chinese share character codes but draw many of them differently (Han
unification), so give each its own entry and font — a Chinese font renders Japanese text with
visibly wrong glyph shapes, and vice versa. A full Japanese character set is far larger than a
static TMP atlas holds comfortably; use a **Dynamic** TMP font asset, or a static subset plus
**Fallbacks** for the remainder.

Line breaking for Japanese is done by TextMeshPro, not by this system: TMP breaks between
Japanese characters and applies the "can't start / can't end a line" rules from the **Line
Breaking Rules** in your TMP Settings asset. Vertical text and furigana are not supported.

### Automatic Font Switching

`LocalizedText` components automatically apply the correct font on language change when `Update Font` is enabled (default). No additional code needed.

### Standalone Font Applier

For dynamic text that builds strings in code (chat, logs, debug), use `LocalizedFontApplier`:

```csharp
// Add to any GameObject with Text or TMP_Text
// The component auto-switches font on language change without text localization
[AddComponentMenu("OxHeart/Localization/Localized Font Applier")]
```

While a right-to-left language is active it also applies the same direction handling as
`LocalizedText` (see [RTL Language Support](#rtl-language-support)), so the strings you set
from code display correctly too. In a project that never activates a right-to-left language it
does not touch alignment or direction at all.

### Programmatic Access

```csharp
TMP_FontAsset font = _localization.GetFontForCurrentLanguage();
Font legacyFont = _localization.GetLegacyFontForCurrentLanguage();
float sizeScale = _localization.GetFontSizeScale();  // 1.0 if none configured
LocalizedFontConfig config = _localization.FontConfig; // null if not configured
```

---

## Plural Rules

Languages have different plural forms. English has 2 (one/other), Hebrew has 3 (one/two/other), Arabic has 6, Japanese has 1. The system uses CLDR/ICU plural categories.

### CSV Format

Use bracket suffixes for plural variants:

```csv
Key,English,French,Polish,Hebrew
ITEM_COUNT[one],{count} item,{count} objet,{count} przedmiot,פריט אחד
ITEM_COUNT[two],,,,שני פריטים
ITEM_COUNT[few],,,{count} przedmioty,
ITEM_COUNT[many],,,{count} przedmiotów,
ITEM_COUNT[other],{count} items,{count} objets,{count} przedmiotów,{count} פריטים
```

### Usage

```csharp
// Resolves the plural category for the current language and looks up KEY[category]
// (order below), then substitutes {count}
string text = _localization.GetPluralText("ITEM_COUNT", itemCount);

// Extension method
string text = "ITEM_COUNT".LocalizePlural(5);  // → "5 items" (English)
```

### Supported Categories

| Category | Languages that use it |
|----------|----------------------|
| `zero`   | Arabic |
| `one`    | English, French, German, Spanish, etc. |
| `two`    | Arabic, Hebrew, Slovenian |
| `few`    | Polish, Russian, Czech, Arabic |
| `many`   | Polish, Russian, Arabic |
| `other`  | All languages (required fallback) |

### Lookup order

For a count, the category's own row is tried first, then progressively more general rows —
**in the current language before any fallback language**:

1. current language `KEY[category]`
2. current language `KEY[other]`
3. current language bare `KEY`
4. then the language fallback chain (and finally the default language), applying the same three
   steps in each language

An empty cell counts as missing. So a Hebrew table without `[two]` rows (or with an empty `[two]`
cell) shows Hebrew `[other]` for a count of 2 — never the English `[two]` text. These probes are
silent: only a key that is missing from every language logs the usual "no translation found"
warning. Add `[two]` rows for the dual forms (יומיים, שעתיים); the Localization Health scanner
reports a missing or empty Hebrew `[two]` cell as LOC020 **Info** when the Hebrew `[other]`
cell, or failing that the bare `KEY`'s Hebrew cell, has a translation. When none of them does, it
reports a **Warning**.

Each language in the chain applies **its own** plural rules: with Japanese active and a key that
exists only in English, count 1 uses English's `[one]` and count 2 its `[other]` — Japanese's
single "other" category is not forced onto the English text. The raw template is cached per key
and per combination of categories the chain assigns to the count (a handful of entries per key,
never one per count); the count is substituted on each call.

---

## Case Transforms

Apply case transforms after text lookup without creating duplicate keys:

```
Inspector:
├── Localization Key: "UI_PLAY"
├── Text Transform: UpperCase          ← None, UpperCase, LowerCase, UpperFirst, TitleCase
```

Uses `CultureInfo` for correct casing (handles Turkish İ/i).

---

## RTL Language Support

Arabic and Hebrew are automatically detected as right-to-left (`SystemLanguage.Arabic`,
`SystemLanguage.Hebrew`). While one is active:

- **TMP text** (`LocalizedText`, `LocalizedFontApplier`): `isRightToLeftText = true`, alignment
  flipped (Left↔Right), and right-to-left reordering attached via `RtlText` so numbers, Latin
  words and brackets display in the right order (see below).
- **Layout groups**: the `LocalizedLayoutGroup` component flips
  `HorizontalLayoutGroup.reverseArrangement` and child alignment.
- **Legacy `UI.Text`**: alignment flipped only. Legacy Text has no right-to-left layout, so
  Hebrew renders backwards in it. `LocalizedText` and `LocalizedFontApplier` log one warning per
  component the first time a right-to-left language is applied to one — use TextMeshPro for
  right-to-left languages.

```csharp
bool isRTL = _localization.IsCurrentLanguageRTL;
```

For layout containers, add the `LocalizedLayoutGroup` component:
```
[AddComponentMenu("OxHeart/Localization/Localized Layout Group")]
// Requires: HorizontalLayoutGroup or VerticalLayoutGroup on same GameObject
// Auto-flips child order and alignment for RTL languages
```

### Numbers and Latin Text Inside Hebrew

TMP's right-to-left mode lays characters out leftwards in the order they are stored. That is
right for Hebrew letters and wrong for everything that reads left to right: on its own, TMP
shows `רמה 12` with the number as `21`, and `OxHeart` backwards. `RtlText` fixes this the way
the Unicode Bidirectional Algorithm (UAX #9) does, in two halves:

1. **Before layout** an `RtlTextPreprocessor` resolves each paragraph's embedding levels, mirrors
   brackets, and removes isolate control characters. It never reorders anything.
2. **After layout** a handler on `TMP_Text.OnPreRenderText` reorders each *laid-out line* (rule
   L2), so a left-to-right phrase that wraps onto several lines still reads in order. It moves
   each glyph's quad inside the vertex buffers (materials and sprites) and updates `characterInfo`
   to match, so link hit-testing and vertex-animation scripts see the drawn positions.

| Text in your table | Displays as expected |
|---|---|
| `רמה 12` | number reads `12` |
| `גרסה 1.2.3`, `השעה 12:30`, `50%`, `$5` | each stays one number |
| `טמפרטורה -5` | the sign stays in front of the number: `-5` |
| `שחק ב-OxHeart עכשיו` | `OxHeart` reads left to right |
| `ברוכים הבאים ל Game Over` (wrapped) | `Game` before `Over`, across lines |
| `שלום (OxHeart)` | brackets mirrored to enclose the word |
| `<b>`, `<color>`, `<sprite>` tags | kept on the same characters |

The component's `text` property still holds your original string. Text that needs no
reordering (pure Hebrew) passes through untouched, with no allocation, and the per-line pass
allocates nothing once warmed up.

`LocalizedText` and `LocalizedFontApplier` attach it automatically. For other TMP text, attach
it yourself:

```csharp
using OxHeart.Core.Localization.Bidi;

label.isRightToLeftText = true;
label.alignment = TextAlignmentOptions.TopRight;   // flip alignment yourself
RtlText.Attach(label);                              // both halves; safe to call repeatedly

// leaving the right-to-left language:
RtlText.Detach(label);                              // unsubscribes; nothing is leaked
label.isRightToLeftText = false;
```

**Formatted `SetText` is supported.** `label.SetText("רמה {0}", 12)`, `SetText(StringBuilder)` and
`SetCharArray` skip TMP's preprocessor. `RtlText` checks, on every layout, that its levels belong
to the text that was actually laid out; when they do not, it resolves the levels from the laid-out
characters themselves (no allocation once warm, apart from the one string TMP builds when `text` is read after a formatted `SetText`). Digits, Latin text and signs are reordered the
same way; the one difference is that **brackets are not mirrored** on that path, because the
glyphs are already chosen. If a HUD line needs mirrored brackets, assign it through `text`.
`RtlText` knows a layout came through the preprocessor by comparing `TMP_Text.text` with the
string it processed, so a label that showed an isolated pair and then receives
`SetText("שחקן Max{0}", 12)` is laid out from the new characters, not from the old levels.
Reading `text` after a formatted `SetText` makes TMP build one string per update. Do **not** pass
isolate controls (U+2066–U+2069) to these paths: TMP can only strip them in text that goes through
the preprocessor, and otherwise draws them as glyphs (a box in most fonts). Assign any string that
contains isolate controls — for example one returned by `Format` with `rtlIsolateInsertedValues`
on — through **`label.text`** on a TMP label that has `RtlText` attached, never through `SetText`
or `SetCharArray`.

`RtlText.Attach` sets neither direction nor alignment — that stays yours. It returns `false` and
attaches **nothing** (neither half) when the component already has a `textPreprocessor` of your
own (another bidi or shaping library — the post-layout half is meaningless without the levels the
first half produces), and for text inside a `TMP_InputField`. `RtlText.Attach(label, false)`
turns the sign rule off for that component. The handler does nothing while `isRightToLeftText`
is off.

A bare `new RtlTextPreprocessor()` assigned to `textPreprocessor` is no longer enough: it only
resolves levels, and nothing reorders until `RtlText` hooks the layout.

### Inserted Values (Names, Numbers)

A value inserted into a translated sentence — `{name}`, `{count}`, a `string.Format` argument —
has no idea which direction it belongs to. A Latin player name followed by a number inside a
Hebrew sentence can merge into one left-to-right run, so the number lands on the wrong side of
the name. The fix is to wrap each inserted value in an invisible first-strong isolate
(U+2068 … U+2069) so it keeps its own direction; `RtlText` removes those characters before TMP
lays the text out.

- **`LocalizedText` does this automatically** for its own labels while a right-to-left language
  is active and `RtlText` is attached to the label — no setting needed.
- **Strings returned to your code** (`Format(LocString)`, `GetText` with parameters,
  `GetTextFormatted`, `GetPluralText`) are wrapped only if you turn on
  `LocalizationConfig.rtlIsolateInsertedValues` (default **off**). Turn it on when you put those
  strings into TMP text that has `RtlText` attached (for example via `LocalizedFontApplier`), and
  assign them through `label.text`:

  ```csharp
  // rtlIsolateInsertedValues enabled, RtlText attached to `label` (LocalizedFontApplier does this)
  label.text = localization.Format(locString);   // not label.SetText(...) / SetCharArray(...)
  ```

  Leave it off if the strings go anywhere else — plain TMP text, legacy `UI.Text`, logs, saves or
  string comparisons — because the isolate characters are real characters and some fonts draw
  them as boxes.

Left-to-right languages are never wrapped, and their zero-allocation lookup paths are unchanged.

If you format Hebrew strings yourself and want the same effect, wrap the value in U+2068 and
U+2069 before inserting it — again only for `label.text` on a TMP label that has `RtlText`
attached.

### Configuration

Two fields on `LocalizationConfig`, both only affecting right-to-left languages:

| Field | Default | Effect |
|---|---|---|
| `rtlSignAttachesToNumber` | on | A `+`/`-` directly before a digit, at the start of the text or after a space, is part of the number: `-5` displays as `-5`, not `5-`. Off gives the standard algorithm's result (`5-`). |
| `rtlIsolateInsertedValues` | off | Also wrap inserted values in strings returned to your code (above). `LocalizedText` labels are wrapped either way. |

**Migration:** none for projects that never used a right-to-left language. If you worked around
`5-` by putting an LRM (U+200E) before the sign, keep it or remove it — both display correctly.

### Limits

- **Angle brackets and markup.** Only TMP's own tags are markup: `<b>`, `<color=…>`, `<sprite=…>`,
  `<#rrggbb>` and the rest of TMP's tag list. `<PLAYER>` is visible text and is ordered like any
  Latin word (TMP draws unknown tags as text, so does the preprocessor). With the component's
  `richText` turned off, *every* tag-shaped string is text; `RtlText` follows `richText` live,
  including when you toggle it later. A literal `<` directly after Hebrew text and before more
  Latin text can still draw mirrored, as in any bidi implementation, because angle brackets are
  not paired brackets in the Unicode algorithm.
- **Decorations that start or end inside a reordered run.** Underline, strikethrough and
  `<mark>` quads are not moved. A decoration that covers a whole run, a whole line, or a stretch
  of Hebrew is correct (its extent does not change when the run is reversed); one that begins or
  ends in the middle of a Latin word or number inside Hebrew text is drawn where TMP laid it out,
  not over the reordered letters.
- **Justified alignment.** Justification spacing is added before reordering; text reordered
  inside a justified line can show slightly uneven gaps.
- **Ellipsis and overflow modes that insert characters** (`Ellipsis`, `Truncate` with extra
  glyphs) are laid out by TMP from text that is not in your string; those inserted characters take
  the paragraph level.
- **The first character of a line** takes its advance width from the glyph's metrics (every
  other character's is measured), so a custom character spacing (`<cspace>`) on the very first
  glyph of a reordered line can leave a tiny gap.
- **Explicit direction controls**: LRM/RLM (U+200E/U+200F) and the isolates LRI/RLI/FSI/PDI
  (U+2066–U+2069) are honoured; embeddings and overrides (U+202A–U+202E) are not.
- **Arabic**: letter order is handled the same way, but Arabic letters are not joined into their
  connected forms. Arabic needs a separate shaping step (a shaping library, or pre-shaped text
  in your tables).
- **Other right-to-left languages** (Persian, Urdu) are not in Unity's `SystemLanguage` and so
  are not detected.
- **Legacy `UI.Text`** cannot lay out right-to-left text at all (see above).

---

## Per-Language Memory Management

By default, the system loads from a single monolithic `StringTable.csv`. For shipping games with many languages, you can split into per-language files.

### Splitting CSV

**Menu**: `Tools > OxHeart > Localization > Split CSV by Language`

This creates per-language files alongside your CSV:
```
Resources/Localization/Tables/
├── StringTable.csv              ← monolithic (source of truth in editor)
├── StringTable_English.csv      ← Key,Value only
├── StringTable_French.csv
├── StringTable_German.csv
└── StringTable_Japanese.csv
```

### Automatic Build Splitting

The `LanguageSplitBuildPreprocessor` runs automatically before every build, ensuring per-language files are up to date.

### Runtime Behavior

1. `CSVStringProvider.LoadLanguage()` tries per-language file first (`StringTable_English.csv`)
2. Falls back to monolithic CSV if per-language file doesn't exist
3. On language switch, the previous non-default language is unloaded from memory
4. Default language is always kept loaded as fallback

---

## Localized Audio

### Component-Based

Add `LocalizedAudio` to a GameObject with an `AudioSource`:

```
Inspector:
├── Localization Key: "VO_INTRO_NARRATOR"
├── Auto Update: [x]                    ← reload clip on language change
├── Auto Play: [x]                      ← play clip after loading
```

Assets should be at:
```
Resources/Localization/Tables/Assets/
├── English/VO_INTRO_NARRATOR
├── French/VO_INTRO_NARRATOR
└── Japanese/VO_INTRO_NARRATOR
```

### Extension Method

```csharp
audioSource.SetLocalizedAudio("VO_INTRO_NARRATOR");
```

---

## Advanced Features

### Localized Assets

Localize sprites, audio clips, and other Unity assets:

```csharp
public class LocalizedAssetExample : MonoBehaviour
{
    private ILocalizationService _localization;

    [SerializeField] private Image characterPortrait;
    [SerializeField] private AudioSource voiceAudio;

    void Start()
    {
        _localization = ServiceLocator.Instance.Get<ILocalizationService>();
        _localization.OnLanguageChanged += OnLanguageChanged;

        LoadLocalizedAssets();
    }

    private void OnLanguageChanged(SystemLanguage newLanguage)
    {
        LoadLocalizedAssets();
    }

    private void LoadLocalizedAssets()
    {
        // Load localized sprite
        // Place assets under: Resources/Localization/Tables/Assets/<Language>/<KEY>
        // Folders use the SystemLanguage enum name (English, Spanish, ...), NOT ISO codes,
        // e.g. Resources/Localization/Tables/Assets/English/CHARACTER_PORTRAIT
        Sprite localizedSprite = _localization.GetLocalizedAsset<Sprite>("CHARACTER_PORTRAIT");
        if (localizedSprite != null)
        {
            characterPortrait.sprite = localizedSprite;
        }

        // Load localized audio
        AudioClip localizedAudio = _localization.GetLocalizedAsset<AudioClip>("VOICE_GREETING");
        if (localizedAudio != null)
        {
            voiceAudio.clip = localizedAudio;
        }
    }

    void OnDestroy()
    {
        if (_localization != null)
        {
            _localization.OnLanguageChanged -= OnLanguageChanged;
        }
    }
}
```

### Number, Date, and Currency Formatting

```csharp
using System;

public class FormattingExamples : MonoBehaviour
{
    private ILocalizationService _localization;

    void Start()
    {
        _localization = ServiceLocator.Instance.Get<ILocalizationService>();
        ShowFormattingExamples();
    }

    private void ShowFormattingExamples()
    {
        // Number formatting (culture-specific)
        double number = 1234567.89;
        string formattedNumber = _localization.FormatNumber(number);
        // English: "1,234,567.89"
        // German: "1.234.567,89"
        Debug.Log($"Number: {formattedNumber}");

        // Number with custom format
        string percentage = _localization.FormatNumber(0.85, "P"); // 85%
        string currency = _localization.FormatNumber(99.99, "C");  // $99.99
        Debug.Log($"Percentage: {percentage}, Currency: {currency}");

        // Date formatting
        DateTime now = DateTime.Now;
        string formattedDate = _localization.FormatDateTime(now);
        // English: "12/25/2024"
        // German: "25.12.2024"
        Debug.Log($"Date: {formattedDate}");

        // Date with custom format
        string longDate = _localization.FormatDateTime(now, "D");
        // English: "Wednesday, December 25, 2024"
        Debug.Log($"Long Date: {longDate}");

        // Currency formatting
        decimal amount = 49.99m;
        string formattedCurrency = _localization.FormatCurrency(amount);
        // English (USD): "$49.99"
        // Euro: "49,99 €"
        Debug.Log($"Currency: {formattedCurrency}");

        // Currency with specific code
        string euros = _localization.FormatCurrency(amount, "EUR");
        Debug.Log($"Euros: {euros}");
    }
}
```

### Complex Localization Example

```csharp
public class ItemDescriptionDisplay : MonoBehaviour
{
    private ILocalizationService _localization;

    [SerializeField] private TextMeshProUGUI itemNameText;
    [SerializeField] private TextMeshProUGUI itemDescText;
    [SerializeField] private TextMeshProUGUI itemStatsText;
    [SerializeField] private Image itemIcon;

    public void DisplayItem(string itemId, int damage, float price)
    {
        _localization = ServiceLocator.Instance.Get<ILocalizationService>();

        // Get localized item name
        string itemName = _localization.GetText($"ITEM_{itemId}_NAME");
        itemNameText.text = itemName;

        // Get localized description with parameters
        var descParams = new Dictionary<string, string>
        {
            { "damage", damage.ToString() }
        };
        string itemDesc = _localization.GetText($"ITEM_{itemId}_DESC", descParams);
        itemDescText.text = itemDesc;

        // Format stats with localized numbers and currency
        string damageFormatted = _localization.FormatNumber(damage);
        string priceFormatted = _localization.FormatCurrency((decimal)price);

        itemStatsText.text = _localization.GetTextFormatted(
            "ITEM_STATS_FORMAT",
            damageFormatted,
            priceFormatted
        );

        // Load localized icon
        Sprite icon = _localization.GetLocalizedAsset<Sprite>($"ITEM_{itemId}_ICON");
        if (icon != null)
        {
            itemIcon.sprite = icon;
        }
    }
}
```

## Language Fallback System

The localization system automatically handles missing translations:

```
User selects: Japanese
└─> Key not found in Japanese column of StringTable.csv
    └─> Check fallback language: English column
        └─> Key found! Return English translation
        └─> Key not found! Return "#KEY_NAME#"
```

**How it works:**
1. System looks up the key in the selected language's column
2. If not found, checks the configured fallback language column
3. If still not found, uses default language (English)
4. If nowhere, returns `#KEY_NAME#` to indicate missing translation

**Example Configuration:**

```csharp
// In LocalizationConfig
languageFallbacks:
- Japanese → English
- Korean → English
- Spanish (Mexico) → Spanish → English
- French (Canada) → French → English
```

## Event System Integration

React to language changes across your game:

```csharp
using OxHeart.Core.Events.Interfaces;
using OxHeart.Core.Events.Providers;
using OxHeart.Core.Localization.Events;
using UnityEngine;

public class GlobalLanguageListener : MonoBehaviour,
    IEventListener<LocalizationEvents.LanguageChangedEvent>
{
    void OnEnable()  => this.EventStartListening<LocalizationEvents.LanguageChangedEvent>();
    void OnDisable() => this.EventStopListening<LocalizationEvents.LanguageChangedEvent>();

    public void OnGameEvent(LocalizationEvents.LanguageChangedEvent evt)
    {
        Debug.Log($"Language changed via event system: {evt.NewLanguage}");

        UpdateAudioLanguage(evt.NewLanguage);
        UpdateUILanguage(evt.NewLanguage);
        ReloadGameContent(evt.NewLanguage);
    }

    private void UpdateAudioLanguage(SystemLanguage language) { /* ... */ }
    private void UpdateUILanguage(SystemLanguage language) { /* ... */ }
    private void ReloadGameContent(SystemLanguage language) { /* ... */ }
}
```

## Best Practices

### 1. Organize Your Keys Hierarchically

```csv
# UI Keys
UI_MAIN_PLAY,Play
UI_MAIN_QUIT,Quit
UI_SETTINGS_AUDIO,Audio Settings
UI_SETTINGS_VIDEO,Video Settings

# Game Keys
GAME_PAUSED,Game Paused
GAME_OVER,Game Over
GAME_VICTORY,Victory!

# Item Keys
ITEM_WEAPON_SWORD,Sword
ITEM_WEAPON_AXE,Axe
ITEM_ARMOR_HELMET,Helmet

# Dialog Keys
DIALOG_NPC_GREETING,Hello, traveler!
DIALOG_NPC_QUEST,I have a quest for you
```

### 2. Use ServiceAwaiter

```csharp
// GOOD
void Start()
{
    ServiceAwaiter.WaitForServices(this, OnServicesReady, OnTimeout);
}

// BAD
void Start()
{
    _localization = ServiceLocator.Instance.Get<ILocalizationService>(); // May be null
}
```

### 3. Always Unsubscribe from Events

```csharp
void OnDestroy()
{
    if (_localization != null)
    {
        _localization.OnLanguageChanged -= OnLanguageChanged;
    }
}
```

### 4. Handle Missing Translations Gracefully

```csharp
string text = _localization.GetText("SOME_KEY");

if (text.StartsWith("#") && text.EndsWith("#"))
{
    // Translation missing, use fallback
    text = "Default Text";
    Debug.LogWarning($"Translation missing for key: {text}");
}
```

### 5. Test With Pseudo-Localization

Create a test language with extra characters to catch UI overflow:

```csv
# test.csv - Pseudo-localization for UI testing
UI_PLAY,[!!! Plâÿ !!!]
UI_QUIT,[!!! Qüît !!!]
UI_SETTINGS,[!!! Sëttîñgs !!!]
```

## Performance Tips

- **LRU Caching**: The service caches 1000 recently used strings automatically
- **Language Preloading**: Languages are loaded on-demand and cached
- **Avoid Frequent GetText Calls**: Cache frequently used strings
- **Use Events**: Subscribe to language changes instead of polling

```csharp
// BAD - Calls GetText every frame
void Update()
{
    scoreText.text = _localization.GetText("UI_SCORE");
}

// GOOD - Updates only when language changes
void Start()
{
    _localization.OnLanguageChanged += UpdateScoreText;
    UpdateScoreText(_localization.CurrentLanguage);
}

void UpdateScoreText(SystemLanguage lang)
{
    scoreText.text = _localization.GetText("UI_SCORE");
}
```

## Troubleshooting

### Translations Not Loading

**Problem**: GetText returns `#KEY_NAME#`

**Solutions**:
1. Verify `StringTable.csv` exists at `Resources/Localization/Tables/StringTable.csv`
2. Check CSV header uses **exact** SystemLanguage enum names (e.g., "English", "Spanish", not "en", "es")
3. Ensure first column is named "Key"
4. Verify LocalizationConfig exists at `Resources/Configs/DefaultLocalizationConfig.asset`
5. Check LocalizationConfig's "Localization Tables Path" is set to "Localization/Tables"
6. Check console for CSV parsing errors
7. Ensure the language you're using is listed in Supported Languages in LocalizationConfig

### Language Not Changing

**Problem**: SetLanguage() doesn't update UI

**Solutions**:
1. Subscribe to `OnLanguageChanged` event
2. Ensure UI components update in the event handler
3. Check if language is in Supported Languages list
4. Verify ServiceLocator has LocalizationService registered

### System Language Not Detected

**Problem**: Game always uses default language

**Solutions**:
1. Enable "Use System Language" in LocalizationConfig
2. Add system language to Supported Languages list
3. Verify Application.systemLanguage is supported

### Asset Localization Not Working

**Problem**: GetLocalizedAsset returns null

**Solutions**:
1. Place assets under the configured localization tables path, using **SystemLanguage** folder names:
   ```
   Resources/Localization/Tables/Assets/
   ├── English/
   │   └── character_portrait.png
   ├── Spanish/
   │   └── character_portrait.png
   └── French/
       └── character_portrait.png
   ```
2. Use exact same filename across all language folders
3. Ensure asset type matches generic type parameter

## Summary

The Localization System provides comprehensive multi-language support:

- CSV-based workflow with auto-split per-language files for builds
- Runtime language switching with automatic memory management
- Per-language font switching (TMP + legacy) for CJK, Arabic, Cyrillic
- CLDR plural rules for 30+ languages
- Case transforms (upper, lower, title, upper-first)
- RTL support: direction, alignment flipping, and number/Latin ordering inside Hebrew (TMP)
- Localized assets: sprites, audio clips, and other Unity objects
- Culture-specific number, date, and currency formatting
- Serializable fallback chains
- LRU caching with cache-clear on language switch
- Component-based: `LocalizedText`, `LocalizedImage`, `LocalizedAudio`, `LocalizedFontApplier`, `LocalizedLayoutGroup`
- Event-driven updates via `OnLanguageChanged` and EventManager integration

### Component Reference

| Component | Purpose |
|-----------|---------|
| `LocalizedText` | Text + font + RTL on TMP/Text |
| `LocalizedImage` | Sprite on Image/SpriteRenderer |
| `LocalizedAudio` | AudioClip on AudioSource |
| `LocalizedFontApplier` | Font + RTL direction for text set in code (no text lookup) |
| `LocalizedLayoutGroup` | Layout direction for RTL |

For implementation examples, see:
- `Samples/Localization/LocalizationExample.cs`
- Sample config in `Samples/Localization/Resources/Configs/LocalizationSampleConfig.asset`
