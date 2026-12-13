# Gboard Tweaks

Standalone [Morphe](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2FMorpheApp%2Fmorphe-patcher) patch bundle for **Gboard** (`com.google.android.inputmethod.latin`), designed to work completely standalone on stock Gboard or alongside [GboardWu](https://github.com/jasonwu1994/Gboard-patches) without forking the upstream repository.

Inspired by classic jailbreak keyboard tweaks, **Gboard Tweaks** adds **SwipeSelection** (continuous cursor and selection gestures), **KeyShortcut** (standalone A–Z editing + 0–9 private snippets), and **Favemoji** (pinned favorite emojis), with an auto-included native **Tweaks** settings screen inside Gboard Settings.

## Installation (Morphe Manager)

1. Add this repository's bundle URL as a patch source in Morphe Manager:

```
https://raw.githubusercontent.com/leverageinventions/GboardTweaks/main/patches-bundle.json


```

2. Select **Gboard** (`18.5.4` or `18.8.3`) and enable the patches you want from **Gboard Tweaks**. All three patches work completely standalone (if you also use **GboardWu**, leave GboardWu's **Long-Press Editing Shortcuts** disabled when using **KeyShortcut**).

3. Patch and install Gboard as usual.

## Included Patches

> **Note:** The native **Tweaks** settings page (`CustomSettingsPatch`) is automatically included whenever **KeyShortcut** or **Favemoji** is selected, and only shows settings for the patches you installed (plus JSON file backup/restore).

### 1. SwipeSelection

Modeled on the classic iOS keyboard tweak **SwipeSelection**, this patch hooks `SoftKeyboardView.dispatchTouchEvent` to provide continuous cursor movement and grapheme-accurate text selection across the Gboard typing surface (letter keys, Spacebar, Shift, Delete, and the Emoji panel, including tap-to-space on emoji category headers and empty grid slots).

### 2. KeyShortcut

Named in homage to the classic iOS keyboard tweak, **KeyShortcut** provides a standalone long-press editing suite across all **26 Latin letter keys (A–Z)** (including customizable Gemini AI actions), dynamic **0–9 number key snippets (`★₀`–`★₉`)** on the `?123` keyboard, and optional **Hide Undo/Redo suggestions**, configured via **Gboard Settings → Tweaks**.

### 3. Favemoji

Pins your favorite emojis in Gboard's Recent Emojis tab in exact order, renames **Recent Emoji** to **Favorite Emoji** when active, supports custom emoji grid column counts, and optionally keeps **Emoji Kitchen** collapsed at the top of the emoji panel, configured via **Gboard Settings → Tweaks**.

## Repository Structure

```
.
├── .github/workflows/build-and-release.yml
├── extensions/extension/
│   ├── build.gradle.kts
│   └── src/main/
│       ├── AndroidManifest.xml
│       └── java/com/leverageinventions/gboardtweaks/extension/
│           ├── CustomSettingsActivity.java
│           ├── CustomSettingsHelper.java
│           ├── FavemojiHelper.java
│           ├── GeminiHelper.java
│           ├── KeyShortcutHelper.java
│           ├── KeyShortcutRuntime.java
│           └── SwipeSelectionHelper.java
├── gradle/libs.versions.toml
├── patches/
│   ├── build.gradle.kts
│   └── src/main/kotlin/com/leverageinventions/gboardtweaks/
│       ├── CustomSettingsPatch.kt
│       ├── FavemojiPatch.kt
│       ├── KeyShortcutPatch.kt
│       └── SwipeSelectionPatch.kt
├── gradle.properties
├── patches-bundle.json
└── settings.gradle.kts


```

## Building & Automated Releases

This project builds with **JDK 21**, **Gradle 9.3.1**, and the `app.morphe.patches` Gradle plugin (`2.1.2` / `morphe-patcher` `2.6.0`).

Every push to `main` triggers `.github/workflows/build-and-release.yml`, which automatically:

1. Bumps the patch version in `gradle.properties`.

2. Compiles the Morphe extension (`.mpe`) and patch bundle (`.mpp`).

3. Generates commit-based release notes and publishes a GitHub Release.

4. Updates `patches-bundle.json` on `main` so Morphe Manager picks up the new version automatically.

## Credits

* Built to run standalone or alongside [GboardWu](https://github.com/jasonwu1994/Gboard-patches) by `jasonwu1994`.

* Powered by [Morphe Patcher](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2FMorpheApp%2Fmorphe-patcher).

* Inspired by classic iOS keyboard tweaks **SwipeSelection** and **KeyShortcut**.
