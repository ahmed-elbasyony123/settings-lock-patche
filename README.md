# 🔒 Ahmed's Morphe Patches

Standalone third-party add-on patch bundle adding **Settings lock / Parental control** (in-app PIN keypad and countdown delay up to 7 days) alongside the official Morphe Patches source.

> **Important:** Keep the official **Morphe Patches** source enabled in Morphe Manager (`Settings` patch is required) and add this repository as an extra source to enable **`Settings lock`**.

## ❓ Features

- **Lock modes:** Protect **Full settings** on entry or only **Selected settings / sub-menus** via a searchable hierarchical picker.
- **Unlock methods:** In-app 4–16 digit numeric PIN keypad (salted SHA-256 + auto-unlock on match), cooldown delay (`5s` up to `7 days` with presets and custom duration), or both (`PIN and countdown delay`).
- **Tamper-resistant long delays:** Timers longer than 2 minutes persist across app restarts using `SystemClock.currentNetworkTimeClock()` (Android 13+) with `elapsedRealtime()` + `BOOT_COUNT` monotonic fallback.
- **Bypass protection:** Guards preference clicks, nested sub-menus, settings search (including switches and navigation), deep-linked screens, Import/Export/Backup sanitization, and auto-relocks on exit.

### How to use this add-on patch

Click the button below, or manually add this repository URL to Morphe Manager alongside official Morphe Patches: `https://github.com/ahmed-elbasyony123/ahmed-morphe-patches`

<a href="https://morphe.software/add-source?github=ahmed-elbasyony123/ahmed-morphe-patches">
  <img src=".github/assets/add-to-morphe.svg" alt="Add to Morphe" height="48">
</a>

## 🩹 Patches list

<!-- PATCHES_START -->

#### A list of compatible apps and patches will automatically be updated here by the release workflow.

<!-- PATCHES_END -->

### 🛠️ Building locally

- Run `./gradlew buildAndroid`
- The built patches `.mpp` file is found in `patches/build/libs/patches-*.mpp`
- Patch using [Morphe Desktop](https://github.com/MorpheApp/morphe-desktop) or Morphe Manager alongside the official `Morphe Patches` bundle (`Settings` patch required).

## 📜 License

Ahmed's Morphe Patches is an independent add-on for use with Morphe and is licensed under the [GNU General Public License v3.0](LICENSE) with the additional GPL Section 7 terms in [NOTICE](NOTICE).
