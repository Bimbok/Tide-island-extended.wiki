# Configuration & Theming

Tide Island Extended is highly customizable through a dedicated graphical settings application, direct JSON configuration files, and automatic system-wide theme integration.

---

## Table of Contents
1. [Tide Island Settings App](#tide-island-settings-app)
2. [Configuration Schema (`userconfig.json`)](#configuration-schema-userconfigjson)
3. [Dynamic Palettes & Matugen](#dynamic-palettes--matugen)
4. [Custom Page Configuration](#custom-page-configuration)
5. [Sound & Notification Feedback](#sound--notification-feedback)

---

## Tide Island Settings App

Launch the graphical configuration tool by searching for **Tide Island Settings** in your application launcher or running:

```bash
tide-island-config-app
```

### Key Tabs in Settings:
* **General**:
  * Island Style: Toggle between floating **Island** and top-attached **Notch**.
  * Positioning & Visibility: Offset margins, capsule width/height, `islandAboveFullscreen` (layer above fullscreen windows), and `islandOutputs` (monitor allow-list such as `eDP-1, HDMI-A-1`).
  * Notifications & Focus: **Do Not Disturb** (`dndEnabled`) and **Allow Critical Alerts** (`dndAllowCritical`).
* **Modules & Panels**:
  * Enable/disable individual components (Music, System Glance, Calendar, Weather, Tray).
  * Configure island click interactions (Left Click, Middle Click, Right Click actions).
* **Color & Wallpaper**:
  * Inspect active color tokens.
  * One-click Matugen template installer and TOML copy assistant.
  * Unified capsule & flyout background opacity slider (`islandBackgroundOpacity`), synchronized across the island capsule, `GlassSurface` panels, and privacy bubbles.
* **Shortcuts**:
  * Interactive shortcut recorder for Hyprland and niri shortcuts.
* **Lockscreen**:
  * Custom lockscreen wallpaper picker with real-time preview.
  * Toggles for Wallpaper Blur, Lockscreen Media Player, Power Action pills, and Battery status pill.
  * Typography selector (`Time Font Family`).
  * PAM authentication service name (`login`, `system-auth`, or `hyprlock`).

---

## Configuration Schema (`userconfig.json`)

Tide Island stores its active configuration in:
```
~/.config/tide-island/userconfig.json
```

### Sample Key Options
```json
{
  "islandStyle": "island",
  "islandTopMargin": 12,
  "islandBackgroundOpacity": 85,
  "islandAboveFullscreen": false,
  "islandOutputs": [],
  "dndEnabled": false,
  "dndAllowCritical": true,
  "weatherEnabled": true,
  "weatherLocation": "",
  "weatherUnits": "metric",
  "weatherRefreshInterval": 1800000,
  "lockscreenBlur": true,
  "lockscreenMedia": true,
  "lockscreenPowerActions": true,
  "lockscreenShowBattery": true,
  "lockscreenWallpaperPath": "",
  "lockscreenPamService": "login"
}
```

---

## Dynamic Palettes & Matugen

Tide Island natively integrates with [Matugen](https://github.com/InioX/matugen) (and Pywal) for dynamic wallpaper-derived color schemes.

### 1. Color Palette File
The color scheme is read from:
```
~/.config/tide-island/colors.json
```
Changes to this file are automatically detected by an internal `QFileSystemWatcher` and hot-reloaded **instantly without restarting the service**.

### 2. Matugen Integration Setup
Add the template configuration to your `~/.config/matugen/config.toml`:

```toml
[templates.tide_island]
input_path = '~/.config/matugen/templates/tide-island-colors.json'
output_path = '~/.config/tide-island/colors.json'
```

Copy the bundled template from the repository:
```bash
mkdir -p ~/.config/matugen/templates
cp templates/tide-island-colors.json ~/.config/matugen/templates/
```
*(Alternatively, click **"Install Template"** in the Tide Island Settings app under the Color & Wallpaper tab).*

Now, whenever you change wallpapers with Matugen:
```bash
matugen image /path/to/wallpaper.jpg
```
Tide Island's capsules, glow rings, borders, and buttons will adapt their colors in real time.

---

## Custom Page Configuration

Tide Island supports user-defined custom info widgets inside the island. You can customize the layout and metrics displayed:
* Time & Date
* Battery status & health
* Volume & Mic levels
* CPU & RAM usage
* Active Workspace indicator
* Live Cava visualizer
* Storage capacity
* Weather conditions

---

## Sound & Notification Feedback

Tide Island delivers visual on-screen display (OSD) feedback directly inside the dynamic island capsule:
* **Volume adjustments**: Displays current volume percentage with dynamic volume glyph.
* **Microphone adjustments**: Displays input gain and mute status (`[   XX%  ◯ ]`).
* **Brightness adjustments**: Sun glyph morphs with backlight intensity (`<30%`, `30%–70%`, `>70%`).
* **Battery transitions**: Alerts for charging, discharging, and 80% conservation threshold engagement.
* **Desktop Notifications & DND**: Interactive capsule popups with inline action buttons when DND is off, or silent queuing into Notification History with an unread dot on the resting pill when Do Not Disturb is active.
