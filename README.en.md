<div align="center">
  <img src="RanguCore.png" width="112" alt="RanguCore">
  <h1>RanguCore</h1>

[Русский](README.md) · **English**

![Version](https://img.shields.io/badge/v1.6.0-6745D4) ![Windows x64](https://img.shields.io/badge/Windows-x64-1672C4) ![Rust](https://img.shields.io/badge/Rust-CE582D)

**[⬇ Download RanguCore 1.6.0 · Windows x64 (RAR)](https://github.com/SainTcxz/RanguCore/raw/refs/heads/main/RanguCore-1.6.0-Rust.rar)**

[What’s new in 1.6.0](CHANGELOG.txt) · [User guide](SMART-OPTIMIZER.txt) · [Report an issue](https://github.com/SainTcxz/RanguCore/issues) · [License](LICENSE.txt)

</div>

**RanguCore** helps you launch Roblox games, arrange windows across monitors, and manage CPU usage. Keep your active game on the main screen, for example, and tile the other windows on a second monitor with a shared CPU limit.

## What’s new in 1.6.0

**Smart Optimizer 2.0** divides CPU time among background windows based on account priority. It tracks RAM usage over time, shows dedicated and shared GPU memory usage, and can shrink background windows under heavy load.

**Overview** now shows the client version. Open **Settings → Notification center** to review past notifications and choose which ones to display. RanguCore also restores window positions more reliably after you minimize a window or switch displays.

## 🚀 Getting started

1. Extract the RAR to a separate folder and open `RanguCore.exe`. You don’t need Rust to run the app.
2. Sign in to Roblox in your browser.
3. Open **Games**, paste a game URL or enter its numeric Place ID, and click **Add**.
4. Select the same browser and click **Play** on the game card. If the browser asks to open Roblox, confirm.

**Upgrading to 1.6.0?** In **Settings**, search for “backup” and click **Back up**. Quit RanguCore from the system tray, extract the new version to a separate folder, and launch it. Settings are stored outside the app folder.

Before migrating your settings to the new format, RanguCore saves the original configuration. It keeps five rolling backups and can switch to read-only mode if loading fails. Recovery preserves a separate copy of the damaged file.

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
| Refresh system diagnostics | **Performance → Overview → Check PC** |
| Transfer colors, effects, and backgrounds | **Appearance → Export theme** or **Import theme** (`.rctheme`) |

## ⚡ Smart Optimizer 2.0

### Choose a profile

Start with **Auto** to let RanguCore select a profile based on your hardware and sustained load. Choose **Multi-account** to share a CPU budget across several windows, **Custom** to restore your manual settings, or **Off** to disable optimization.

These are starting values. CPU percentages refer to the entire processor. FPS values are suggestions. Switching profiles leaves the FPS limit in the Roblox settings file unchanged.

| Profile | Background CPU | Minimized CPU | Suggested FPS |
| --- | --- | --- | --- |
| Ultra Economy | 3% shared | 1% | 15 |
| Economy | 5% per window | 3% | 20 |
| Balanced | 15% per window | 8% | 30 |
| Multi-account | 30% shared | 5% | 30 |
| Performance | 35% per window | 15% | 60 |

### Measure the effect

1. Open **Performance → Overview**, wait for readings, click **Check PC**, and save a baseline.
2. Change one setting. Keep the same windows, game scene, and FPS. Wait for at least 10 new samples.
3. Compare CPU usage, available RAM, disk activity, and game responsiveness. Diagnostics shows charts and the reason for the last action. Game estimates appear once RanguCore has enough local samples.

### Adjust individual settings

- **CPU.** Set account priorities, a CPU reserve, and a minimum share per window. With a 10% minimum, five windows can use up to 50% of the CPU even with a smaller shared budget. Returning to a game lifts its background limit. Individual caps may still apply.
- **Smart RAM.** **Gentle** warns you when memory runs low. **Smart** can trim the working set of a client that has been idle for a long time. If the game stutters or disk activity rises afterward, disable forced trims.
- **GPU.** You can shrink background windows only when the GPU is overloaded. Desktop resolution stays the same. RanguCore skips minimized and full-screen windows. Compare GPU usage before and after resizing.
- **Background windows and launches.** EcoQoS checks account rules first, then game rules, then window state. You can pause queued launches under heavy load independently of the client count limit.

> **Need to lift limits quickly?** Click **Release all limits** or use the shortcut you assigned. Check that the windows returned to their original positions. Your profiles and layouts stay saved. Resume optimization when ready.

The [Smart Optimizer 2.0 guide](SMART-OPTIMIZER.txt) covers low-end PCs, examples, and Windows limitations. Scroll to **English** for the translated guide.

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

## 📄 License

© 2026 [SainTcxz](https://github.com/SainTcxz). You can use the app without approval. Before including RanguCore code or modified portions in your software, obtain the author’s explicit approval. [Full terms and contact details](LICENSE.txt).
