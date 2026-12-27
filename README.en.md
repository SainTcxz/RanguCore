<div align="center">
  <img src="RanguCore.png" width="112" alt="RanguCore">
  <h1>RanguCore</h1>

[Русский](README.md) · **English**

![Version](https://img.shields.io/badge/v1.5.1-6745D4) ![Windows x64](https://img.shields.io/badge/Windows-x64-1672C4) ![Rust](https://img.shields.io/badge/Rust-CE582D)

**[⬇ Download RanguCore 1.5.1 · Windows x64 (ZIP)](https://github.com/SainTcxz/RanguCore/raw/refs/heads/main/RanguCore-1.5.1-Rust.zip)**

[Release notes](#whats-new-in-151) · [Report an issue](https://github.com/SainTcxz/RanguCore/issues) · [License](LICENSE.txt)

</div>

**RanguCore** helps you launch Roblox games, arrange windows across monitors, and manage CPU usage. Keep your active game on the main screen, for example, and tile the other windows on a second monitor with a shared CPU limit.

## 🚀 Getting started

1. Extract the ZIP to a separate folder and open `RanguCore.exe`. You don’t need Rust to run the app.
2. Sign in to Roblox in your browser.
3. Open **Games**, paste a game URL or enter its numeric Place ID, and click **Add**.
4. Select the same browser and click **Play** on the game card. If the browser asks to open Roblox, confirm.

**Upgrading from 1.5.0?** In **Settings**, search for “backup” and click **Back up**. Quit RanguCore from the system tray, extract the new version to a separate folder, and launch it. Settings are stored outside the app folder.

## 🎮 How to use two accounts

1. Close all Roblox windows. In **Launcher**, enable **Multiple Roblox clients** before starting the first game.
2. Sign in to a different Roblox account in each of two browsers.
3. In **Games**, select the first browser and click **Play**. Wait until you’ve joined the game.
4. Select the second browser and launch again. Keep RanguCore open.

> **Why is the second launch blocked?** When multiple clients are disabled, RanguCore blocks a second launch to protect your current session. Switching browsers or choosing the Multi-account performance profile won’t enable multiple clients.

Running multiple clients depends on your Roblox version, increases system load, and may violate Roblox rules.

## 🖥️ Find a feature

| Task | Where to go |
| --- | --- |
| Check system usage and running clients | **Overview** |
| Review session history, group accounts, or add notes | **Accounts** |
| Find a server, view stats, or set game limits | **Games → Details**. Click the star on a card to save a favorite. |
| Arrange windows | **Windows** → choose a layout or **Manual** → check the preview → **Arrange** |
| Refresh system diagnostics | **Performance → System usage → Check PC** |
| Transfer colors, effects, and backgrounds | **Appearance → Export theme** or **Import theme** (`.rctheme`) |

## ⚡ Choose a performance profile

Start with **Auto**. RanguCore considers your hardware, the number of open windows, and current system load. It lowers limits under sustained load and gradually restores them as usage drops.

| Profile | Background CPU limit | Minimized |
| --- | --- | --- |
| Economy | 5% per window | 3% |
| Balanced | 15% per window | 8% |
| Performance | 35% per window | 15% |
| Multi-account | 30% shared across background windows | Up to 5% per window |

Under heavy load, **Multi-account** lowers the shared limit and may pause queued launches. When you return to a game, its background limit is lifted. Account and game limits still apply.

**Want to compare profiles?** Open **Compare Roblox usage**, click **Set baseline**, and switch profiles. Keep the same windows open for the next 10 samples.

<details>
<summary><b>How do I change the FPS limit?</b></summary>

The FPS value in a profile is a recommendation. Close Roblox completely, open **FPS limit**, enter a value from 1 to 360, and click **Save**. The value below the input comes from the Roblox settings file. Click **Remove limit** to clear it.

</details>

<details>
<summary><b>Where is my data stored and what does a backup include?</b></summary>

Press **Win + R** and enter `%LOCALAPPDATA%\RanguCoreRust`. The main settings file is `settings.json`.

- **Back up** saves your configuration, profiles, notes, and statistics. **Restore** replaces the current configuration. Backups may contain personal data.
- **Export settings** saves limits, layouts, and keyboard shortcuts to a `.rcsettings` file.
- Private server links are encrypted in `servers.dat` and excluded from backups.

</details>

## What's new in 1.5.1

- **New** — Multi-account performance mode, automatic tuning based on hardware and live usage, updated diagnostics, and bilingual documentation and license.
- **Improved** — Revised controls, icons, tooltips, and notifications. Session history has more space. Background tasks, animations, and image caching are more efficient.
- **Fixed** — Logo rendering, accidental restarts of active Roblox clients, and the selected FPS limit display. This release also improves stability.

## 📄 License

© 2026 [SainTcxz](https://github.com/SainTcxz). You can use the app without approval. Before including RanguCore code or modified portions in your software, obtain the author’s explicit approval. [Full terms and contact details](LICENSE.txt).
