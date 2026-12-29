<p align="center">
  <img src="assets/sidewinder.png" alt="UnSynapsed Sidewinder logo" width="96" height="96">
</p>
<h1 align="center">Better-UnSynapsed</h1>

**Better-UnSynapsed** is a fork of [remesis/UnSynapsed](https://github.com/remesis/UnSynapsed) — an open-source, offline, no-account alternative to Razer Synapse for **Windows, macOS, and Linux** written in Rust.

This fork adds **desktop-wide per-profile mouse button playback on Windows**, **full local profile switching (DPI, polling rate, lighting, and buttons)**, **System Tray profile controls**, and **App Shortcuts for local profiles**, primarily to bring Synapse-like per-profile button remapping (such as Turbo Click on side buttons) to mice without onboard button memory (`no-obm`).

---

## What changed from upstream UnSynapsed

- **Desktop-wide mouse button playback (Windows):** In upstream UnSynapsed, software mouse button playback only runs while a configured *Linked Games* window is focused. This fork adds an opt-in **Active across the desktop (follows the active profile)** toggle in **Customize**, plus a quick **Pause / Resume** control in both the UI and the **System Tray**.
  - Intercepts only buttons that are actually remapped via `WH_MOUSE_LL` (ignoring injected events so Turbo Click never loops, while leaving cursor motion and primary click untouched).
  - Unhooks completely (zero overhead) whenever you switch to a profile whose buttons are all set to default.
  - Automatically yields to focused *Linked Games*, macro recording, and Windows lock/UAC screens, and cleans up on exit or device disconnect.
- **Full local profile switching:** Switching a local profile on a single-slot or `no-obm` catalog mouse now applies saved **DPI**, **Polling Rate**, **LED brightness**, and **lighting effects** (including monochrome `Static` / `Breathing` while preserving the edition's reported LED color), and automatically restores the active profile and desktop playback on startup/reconnect.
- **System Tray improvements:** Displays the active checkmark on local profiles for `no-obm` mice, lets you switch local profiles with one click, and includes a quick **Pause / Resume** action for desktop button playback.
- **App Shortcuts for local profiles:** Lets you bind global keyboard shortcuts directly to any saved **local profile** or to **Cycle up / Cycle down** through local profiles on devices without onboard profile slots. Shortcuts follow profile renames and deletions automatically.
- **Full localization:** All new UI strings are translated across all 15 bundled languages in `locales/*.json`.

---

## Compatibility: what works for everyone vs. DeathAdder Essential (`006E`)

### Works across supported catalog devices

| Feature | Scope |
| --- | --- |
| **Desktop-wide mouse button playback** (Windows) | All catalog mice with software mouse assignments (`RightClick`, `ScrollButton`, `ScrollUp`, `ScrollDown`, `Button4`, `Button5`), including `no-obm` models. |
| **Full local profile switching** (DPI, polling rate, brightness, saved lighting) | All catalog mice without multi-slot onboard memory (`!multi_slot`). |
| **System Tray local profile switching & Pause/Resume** | All catalog devices with local profiles (Pause/Resume on Windows when desktop playback is enabled). |
| **App Shortcuts (direct local profile & cycle up/down)** | All catalog devices with local controls. |

### Specifically targeted & verified on Razer DeathAdder Essential (`1532:006E`)

- Targeted and tested against **Razer DeathAdder Essential (`1532:006E`, USB, firmware `1.01`, Windows)** for switching between a default work profile (e.g., `Lavoro` with default Back/Forward side buttons) and a gaming profile (e.g., `Gaming1` with Turbo Left/Right Click on Mouse 4/5, plus separate DPI, polling rate, and monochrome Logo/Wheel lighting).
- Monochrome lighting switching (`Static` / `Breathing`) applies to the monochrome DeathAdder Essential family (`006E`, `0071`, `0098`) while keeping each edition's native LED color intact.

### Known Windows & `006E` hardware limitations

- **Raw Input games (e.g., Overwatch):** Physical protocol testing on `1532:006E` (fw `1.01`) confirmed that its firmware has no live/onboard button remapping commands (`02/84` and `02/8C` unsupported) and still emits standard `Mouse 4` / `Mouse 5` HID reports even in Razer Driver Mode (`00/04` = `03 00`). Official Razer Synapse suppresses side buttons before Raw Input using a Microsoft-signed Windows kernel filter driver. Because Better-UnSynapsed runs purely in user-mode (`WH_MOUSE_LL`), normal desktop apps and browsers do **not** receive the original side-button click, **but games reading Windows Raw Input (`WM_INPUT`) will still see the original `Mouse 4` / `Mouse 5` press alongside the remapped/Turbo output**.
  - **Workaround:** Unbind or move the in-game action off `Mouse 4` / `Mouse 5` in Raw Input games (for example, keep Melee on `V` in Overwatch).
- **Elevated windows & anti-cheat:** On Windows (UIPI), run Better-UnSynapsed as Administrator if a game itself runs as Administrator. Kernel-level anti-cheats may block user-mode `SendInput` events.

---

## Get started

### Download a CI build

Unsigned builds from `main` are produced automatically by GitHub Actions:

1. Open the latest green **[Native checks](https://github.com/Tabb04/Better-UnSynapsed/actions)** run on `main`.
2. Download the **`candidates-Windows`** (or `candidates-Linux`) artifact at the bottom of the run page and extract `UnSynapsed-Windows-x64.exe`.
3. If upstream UnSynapsed is currently running, **exit it from the System Tray first** (closing only the window leaves the background process and hardware lock active), then launch the new executable.

Better-UnSynapsed uses the same local data folder and profile format as upstream UnSynapsed.

### Build from source

Install [Rust and the tools for your platform](docs/guide.md#building), then run from the repository root:

```sh
cargo run --release --locked
```

### Quick setup for a `no-obm` mouse (e.g., DeathAdder Essential `006E`)

1. Open your mouse in UnSynapsed and create your local profiles (for example, **Work** and **Game**).
2. Configure each profile's DPI, Polling Rate, and Lighting.
3. On your **Game** profile, open **Customize**, assign your buttons (e.g., **Turbo mouse click** on Mouse Button 4 / Mouse Button 5), and enable **Active across the desktop (follows the active profile)**.
4. Switch profiles anytime from the app, the **System Tray**, or global **Shortcuts**.

---

## Upstream UnSynapsed features

Everything from upstream [remesis/UnSynapsed](https://github.com/remesis/UnSynapsed) remains available:

- **Offline & private:** No account, no cloud sync, no telemetry.
- **Macros & imports:** Record/edit macros and import profiles or macros from Synapse 2/3/4 and other vendors ([User guide](docs/guide.md#importing-macros)).
- **Lighting, audio, cooling & power:** Studio lighting, Ambient screen sync, per-device lighting opt-out, battery thresholds, and more ([Controls reference](docs/controls.md)).
- **15 languages:** English, Français, Italiano, Deutsch, Español (España), Português (Brasil), Русский, Polski, Українська, Türkçe, 日本語, 简体中文, 繁體中文, 한국어, ภาษาไทย, Română.

---

[User guide](docs/guide.md) · [Device compatibility](docs/catalog-audit.md) · [Upstream UnSynapsed](https://github.com/remesis/UnSynapsed) · [Contributing](CONTRIBUTING.md) · [MIT license](LICENSE)

Better-UnSynapsed and UnSynapsed are independent projects unaffiliated with Razer.
