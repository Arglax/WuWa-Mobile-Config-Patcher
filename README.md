# WuWa Config Patcher

A light-weight (11 MB) Android application to improve streamlining of the quality of life in applying mobile configuration for Wuthering Waves.

[![Download WuWa Config Patcher](https://img.shields.io/badge/Download-WuWa%20Config%20Patcher%20v2.1.3-brightgreen?style=plastic&logo=android)](https://github.com/Arglax/WuWa-Mobile-Config-Patcher/releases)  

Config Patcher Video Walkthrough : [YoutubeLink](https://youtu.be/-__77wGs5hU?si=zGrH1JYuB77k2uqZ)

## ðŸ“š Documentation & Releases

- **Documentation Website:** [https://arglax.github.io/WuWa-Mobile-Config-Patcher/](https://arglax.github.io/WuWa-Mobile-Config-Patcher/)
- **Latest Releases & Downloads:** [https://github.com/Arglax/WuWa-Mobile-Config-Patcher/releases](https://github.com/Arglax/WuWa-Mobile-Config-Patcher/releases)

>[!NOTE]
> 1. Report all bugs in-app, through Discord, or through an issue submission here.  
> 2. Config-related reports will not be entertained here. Only app/patcher-related issues.  
> 3. **v2.1.3 (versionCode 114):** A maintenance release adding Chinese (CN) client support (`com.kurogame.mingchao` and `com.kurogame.mingchao.bilibili`) with a Game Client selector in Settings, fixing the 10 MB+ large log confirmation dialog, adding a "Decrypt full log" option, and hardening tail-slice and Root log decryption.

---

<details>
<summary><strong>âœ¨ Key Features (v2.1.3)</strong> (click to expand)</summary>

<br>

| Feature | Description |
|---|---|
| **Chinese (CN) Client Support & Client Picker** | Full support for Official CN (`com.kurogame.mingchao`) and Bilibili CN (`com.kurogame.mingchao.bilibili`) alongside Global and regional builds, with a Game Client selector in Settings (Auto-detect or manual selection). |
| **Game Resizer** | Sets the resolution the game renders at, with a slider or one tap buttons for 360p, 480p, 720p and more, or any custom height your screen can reach. Uses Android's per-app game setting, so your phone's display and every other app are untouched. Needs Android 13+. |
| **Config Selector** | Reads your GPU, chipset and memory, scores the device out of 100, and ranks only the presets worth running on it. The list of configs is read from this repository, so new community configs appear without an app update. |
| **Flagged CVars & Garbage Collection Guard** | Identifies risky or unsafe Unreal Engine CVars and guards memory with automated Garbage Collection management. |
| **DeviceProfiles Custom CVars Notice** | Provides explicit warnings and guidance when custom CVars are detected within `DeviceProfiles.ini`. |
| **Smart Version Upgrade Preference Reset** | Automatically resets out-of-date preferences gracefully when upgrading across major/minor app versions. |
| **Clean Apply** | Removes the .ini files the patcher previously wrote before applying a new preset, so leftovers from the last preset can't conflict with the new one. |
| **Full Landscape Layouts** | Side-rail navigation, two-column sections on wide screens, and a full-height editor, with rotation no longer restarting the app. |
| **Custom Theme Swatches & Builder** | Design, save, and switch between personalized UI color swatches and custom theme styles. |
| **Preset Comparison Tool** | Side-by-side comparison tool to audit differences between graphics presets before applying. |
| **Dynamic Theme Engine & Presets** | 5 customizable app theme presets (Gaming / Cyberpunk Dark, Vibrant Light, AMOLED Dark, High-Contrast Dark, Simplistic Slate) with live theme switching. |
| **Refactored ViewModel Architecture** | Completely decoupled state management architecture with MainViewModel controlling repository syncing and patch application with zero memory leaks. |
| **App Doctor (Self-Diagnose & Repair)** | Automated system diagnostic tool in Utilities > Common that audits elevated access, game installation, storage paths, repository health, and auto-fixes safe issues. |
| **Helpful Action Failure Popups** | Failures (such as lost Shizuku service, unselected files, or missing logs) provide actionable remediation steps rather than vague messages or silent skips. |
| **App-Wide Multi-Language Support** | Every screen, button, dialog, and tab is 100% translatable across 12 languages (English, ç®€ä½“ä¸­æ–‡, ç¹é«”ä¸­æ–‡, æ—¥æœ¬èªž, í•œêµ­ì–´, EspaÃ±ol, PortuguÃªs, Bahasa Indonesia, Tiáº¿ng Viá»‡t, Tagalog/Filipino, and Ø§Ù„Ø¹Ø±Ø¨ÙŠØ©). |
| **1-Click Patching** | Uses Shizuku, AXManager, or Root to write game configurations directly to protected game data folders with or without root access. |
| **Safe Revert (Triple Guard)** | Restore stock game files instantly using 3-step triple-guarded revert options to clear modified `.ini` configurations securely. |
| **Multi-Backend Log Decryptor** | 1-tap log decryption supporting direct file access, Shizuku, AXManager, and Root shell across all 9 game package variants (Global, Official CN, Bilibili CN, Bilibili, Kuro, TW, JP, KR), with a 10 MB+ "Decrypt full log" option and reliable tail-slice decryption. |
| **Advanced Multi-Select Patching** | Freely select specific combinations of `.ini` files to patch (`Engine.ini`, `DeviceProfiles.ini`, `Scalability.ini`, `GameUserSettings.ini`), or use the quick toggle to apply everything at once. |
| **Flexible Config Sources** | Load configurations from direct download URLs (`.zip`), local directories, custom online repositories, or your active game folder. |
| **Snappier Repository Syncing** | Repository updates and asset downloads share the app's network connection more efficiently for faster syncing. |
| **Built-in Config Editor** | Edit CVars directly on your device with Smart Mode (auto-fix empty sections & A-Z sorting), Raw Text Mode, One-Line Mode, and persistent Undo-Redo history. |
| **Config Analyzer** | Automatically analyze and verify which CVar parameters are applied, overridden, or deleted by the Unreal Engine runtime (filtering out metadata pointers). |
| **Vulkan 1.3+ Hardware Inspector** | 2-column hardware inspector providing live device snapshots, C# environment checks, and Vulkan 1.3+ compatibility validation. |
| **Storage & Diagnostics Toolkit** | Delete oversized or corrupted log files, export and share generated `.zip` patches, and view live device hardware snapshots. |
| **Official Documentation & AI Integration** | Direct web launch component in Settings and Support to open technical manuals and interactive AI help in your default web browser. |
| **Custom Metadata Reader** | Showcase and read styled author ownership tags, custom notes, and formatted changelogs in custom config packages. |

</details>

---

## ðŸ›  Prerequisites
>[!IMPORTANT]
> ### Minimum
> - **Android 11 (API 30)** or higher (**Android 13 / API 33** for the Game Resizer)
> - **Shizuku** installed and running (required for direct game folder access without root)
>  - Via wireless debugging (Android 11+) or a PC/ADB connection at least once for setup
> - **~50 MB free storage** for the app + your exported patch backups
> - **Wuthering Waves (Global or Regional Variants)** installed
> - Internet connection (for syncing configs from the repository)
> ## Recommended
> - **Android 13+ (API 33)** or higher - required by the Game Resizer, smoother Shizuku wireless debugging pairing, matches modern devices better
> - **Shizuku running persistently** (auto-start on boot via wireless debugging, where supported)
> - **Stable Wi-Fi** for repository sync and patch downloads

This app requires **[Shizuku](https://shizuku.rikka.app/) / [Shizuku_GitHub](https://github.com/RikkaApps/Shizuku/releases/tag/v13.6.0)** or Root access to function. Shizuku bypasses Android's scoped storage restrictions and grants the app permission to modify your game files.

1. Install Shizuku from the Google Play Store or the official website.
2. Enable Shizuku via **Wireless Debugging**, **PC-Terminal** (non-rooted devices), or **Root access**.
3. Ensure the Shizuku daemon is active before opening the Patcher.

---

<details>
<summary><strong>ðŸ“– Usage Guide</strong> (click to expand)</summary>

<br>

<details>
<summary><strong>Installation</strong></summary>

Since this app isn't from the Play Store, Android will flag it as unrecognized. This is expected.

1. Tap **Install anyway** when prompted.

   <img src="assets/img_appblock.jpg" width="280">

2. Play Protect will scan and confirm the app is clean and safe to use.

   <img src="assets/img_security_passed.jpg" width="280">

3. On first launch, the Setup Wizard will prompt you to grant Shizuku permissions - tap **Allow all the time**.

   <img src="assets/img_allowshizuku.jpg" width="280">

</details>

<details>
<summary><strong>Applying a Patch</strong></summary>

**If Shizuku is already running:**
1. Open WuWa Config Patcher.
2. Tap **Sync Files & Refresh** (or pull down to refresh) to fetch the latest configs.
3. Select your preferred graphics preset from **Engine Presets**.
4. Tap **1-Click Patch** - you'll get a confirmation once it's applied.

   <img src="assets/img_configpatch_success.jpg" width="280">

**If Shizuku isn't set up yet:**
1. Open the app and trigger the **Setup Wizard** from the main screen.
2. Follow the prompts to install and authorize Shizuku.
3. Once Shizuku shows as **Running** and permission is granted, **1-Click Patch** unlocks automatically.

**To undo a patch:**
Tap **Revert to Vanilla**, confirm the 3-step guard prompt, and you're back to stock settings. The game recreates its default files automatically on next launch.

<img src="assets/img_reverttoVanilla.jpg" width="280"> <img src="assets/img_configDeleted.jpg" width="280">

<details>
<summary>Selecting an Online Repository (Custom URL)</summary>

<br>

Switch the repository source to **Custom Online Repository** and paste in a direct **.zip download link**.

> ðŸ’¡ To get the link: find the config's download button on its host page, then **right-click (or long-press) â†’ Copy Link Address**. Paste that URL into the app and tap **Sync Files & Refresh**.

</details>

<details>
<summary>Selecting a Local Repository</summary>

<br>

Switch the repository source to **Local Repository** and select a folder containing your `.ini` files.

> âš ï¸ Android's scoped storage rules mean you must pick a **specific sub-folder** (e.g. a Downloads folder or a dedicated configs folder) - selecting the root of Internal Storage will be rejected by the system picker.

</details>

</details>

</details>

---

## Disclaimer
>[!IMPORTANT]
>This tool is for optimization purposes only. By using this app, you acknowledge that modifying game files is done at your own discretion. Always ensure you have a backup if you are unsure about the changes you are applying, especially if you have your own **customized** config - otherwise it will be lost. The application does not tamper with your data except to patch the config file, and all included tools run locally on your device. No data is transmitted to an external, online server.
>Also, I am not in any way affiliated with Kuro Games nor Epic Games.  

---

## ðŸ’» Technical Stack

- **Language:** Kotlin
- **UI Framework:** Jetpack Compose (Material 3)
- **Permissions:** Shizuku API / Root (libsu)
- **Architecture:** Repository-pattern driven, Coroutine-based concurrency

---

## ðŸ¤– AI Knowledge Base & Documentation Wiki

The documentation wiki located in `app/src/main/assets/docs/` serves as both an offline in-app manual and the hosted GitHub Pages documentation site.

- **`assets/ai-knowledge.json`**: The structured JSON data source containing knowledge topics, keywords, and reference links. Automatically updated via `.github/workflows/update-knowledge.yml` when GitHub issues with the `ai-learning` label are resolved.
- **`js/ai-knowledge.js`**: The client-side hybrid search engine script using BM25 ranking, stemming, and stop-word filtering to index `assets/ai-knowledge.json` for offline AI grounding and search matching.

---

## Credits
Appreciation Notice to the following individuals for their contributions in creating, testing, bug reporting or suggesting ideas for this project:  
1. **nagasemana5608 / Kudoupulse**  
2. **k4irzw67 / Kyo**  
3. **oxygen_011**  
4. **eggsee**  
5. **ezequieldevteam**  

### Discord Server Boosters:
- **cyanide21**
- **ofekitoo**

**Maintained by Arglax**
