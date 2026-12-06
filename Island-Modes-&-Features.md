# Island Modes & Features

Tide Island Extended incorporates a wide spectrum of modular desktop widgets and features designed to merge aesthetics with high daily utility.

---

## Table of Contents
1. [Dynamic Island & MacBook Top Notch](#dynamic-island--macbook-top-notch)
2. [Bluetooth Earphone Satellite Bubble](#bluetooth-earphone-satellite-bubble)
3. [Control Center Drawer Grid](#control-center-drawer-grid)
4. [Horizontal Scrolling System Tray (SNI)](#horizontal-scrolling-system-tray-sni)
5. [Native GPU Screen Recorder & Instant Replay](#native-gpu-screen-recorder--instant-replay)
6. [Audio Device Switcher & Multi-Audio](#audio-device-switcher--multi-audio)
7. [Per-App Volume Mixer](#per-app-volume-mixer)
8. [Battery Health & Conservation Mode](#battery-health--conservation-mode)
9. [Privacy & Media Activity HUD](#privacy--media-activity-hud)
10. [System Glance & Mini Dashboard](#system-glance--mini-dashboard)
11. [Native Dynamic Island Lockscreen](#native-dynamic-island-lockscreen)
12. [Media Player & Marquee Scrolling](#media-player--marquee-scrolling)
13. [Lyrics Displayer](#lyrics-displayer)
14. [Clipboard History & File Shelf](#clipboard-history--file-shelf)
15. [Weather & Calendar](#weather--calendar)
16. [Unified Spotlight Search & Calculator](#unified-spotlight-search--calculator)
17. [Battery Profile Management](#battery-profile-management)

---

## Dynamic Island & MacBook Top Notch

Tide Island offers two distinct top-shell presentations:

* **Dynamic Island**: Floating rounded capsule pill with configurable top margin (`y: 12px`), smooth corner radiuses, and floating morph animations.
* **MacBook-Style Top Notch**: Flush with the top screen bezel (`y: 0px`), flat top corners (0px), and smooth organic bottom corner radii that seamlessly blend with your monitor's top edge.

### How to Toggle
* **Keyboard**: `Super + Alt + N`
* **Settings**: Open **Tide Island Settings** $\rightarrow$ **General** $\rightarrow$ select `[ Island ]` or `[ Notch ]`.
* **IPC**: `quickshell ipc call island toggleStyle` or `quickshell ipc call island setStyle notch`.

---

## Bluetooth Earphone Satellite Bubble

When any Bluetooth earphone, headset, or audio device connects:
* A satellite circular bubble automatically emerges adjacent to the main island.
* Displays a centered device glyph framed by a live circular battery ring gauge.
* Color dynamically transitions based on charge level (`batteryHigh`, `batteryMedium`, `batteryLow`).
* Dismisses automatically without residual clutter when disconnected.

---

## Control Center Drawer Grid

The redesigned Control Center features a symmetrical 2×2 drawer layout:
* **Row 1**: Battery power profile selector (`power-profiles-daemon`) alongside quick **Silent (Native Do Not Disturb)** and **Night Light** toggles (plus automatic Bluetooth `rfkill` unblocking when powering on adapters).
* **Row 2**: Horizontal scrolling System Tray (SNI) paired with a compact Screen Recorder companion card.

---

## Horizontal Scrolling System Tray (SNI)

* Fully interactive freedesktop StatusNotifierItem (SNI) tray embedded inside the Control Center drawer.
* Item count pill badge, 34×34 adaptive-contrast squircle icon tiles, and edge fade gradient masks when overflowed.
* Native embedded popup & nested submenu support (`TrayMenu`) via right-click/context menu actions, left-click activate, scroll events, and hover tooltips.

---

## Native Do Not Disturb & Notification History

* **Zero External Dependencies**: Persistent native DND state stored in `userconfig.json` (`dndEnabled`, `dndAllowCritical`) without requiring `swaync`.
* **Silent Routing & Unread Counter**: Notifications arriving while DND is enabled (or while overlays are open) are silently captured into **Notification History** and increment an accent unread dot indicator beside the resting clock pill.
* **Critical Alert Bypass**: Urgency `2` (critical) alerts can still break through as popups when `dndAllowCritical` is enabled.
* **Quick Controls**: Toggle directly from Control Center's **Silent** tile, Notification Center's header bell button, Spotlight (`Do Not Disturb`), `Tide Island Settings -> General`, or IPC.

---

## Native GPU Screen Recorder & Instant Replay

Powered by `gpu-screen-recorder` for near-zero CPU encoding:
* **Pull-Down Drawer Card**: Half-width companion card in Control Center for instant Record/Stop, mic audio toggle, and direct recordings folder launcher.
* **Dynamic Active Elevation**: While recording or when the instant replay buffer is active, an expanded recorder banner automatically elevates into the main Control Center view with live timer, pause/resume, mic toggle, and instant clip saving (10s, 30s, 60s).
* **Clock Indicator**: Pulsing dot inside the dynamic island clock capsule during active recording.
* **Kernel Epoll Monitoring**: Replaced background file polling with Linux `pidfd_open()` and `inotify` for zero-overhead, instant exit notifications.

---

## Audio Device Switcher & Multi-Audio

Accessible by clicking the `›` chevron on either the Sound or Microphone card in the Control Center:

* **Multi-Device Simultaneous Output ("Multi-Audio")**: Play audio across multiple physical outputs (e.g., Speakers + Headphones + Bluetooth earbuds) simultaneously without third-party utilities.
* **Independent Volume Sliders**: Selecting multiple devices automatically expands per-device volume sliders and mute toggles to balance levels independently.
* **PipeWire Orchestration**: Automatically sets up and tears down PipeWire's `module-combine-sink` (`tide_combined`) without stream stutter.
* **Port Conflict Resolution**: Automatically manages same-card hardware ports (e.g. Speakers vs 3.5mm Headphone jack on the same ALSA card) to switch mutually exclusively.
* **Hotplug Resilience**: Seamlessly handles secondary output disconnects without halting playback.

---

## Per-App Volume Mixer

Switch to the **Mixer** tab inside the Audio flyout:
* Displays individual volume sliders for running applications (Spotify, Firefox, Discord, Steam, games).
* Automatically filters internal routing and loopback streams (such as `tide_combined` and `tide-equalizer`).
* Dynamic 40ms event throttling prevents IPC stutter while dragging sliders.
* Automatically resolves high-resolution application icons via freedesktop themes.

---

## Battery Health & Conservation Mode

Protects laptop battery lifespan by preventing prolonged 100% saturation while connected to AC power:
* **Lenovo IdeaPad Conservation Mode**: Hardware-level 80% charge threshold integration via `ideapad_acpi` (`conservation_mode`).
* **Generic Laptop Charge End Threshold**: Standard Linux interface (`charge_control_end_threshold`) with preset pills (`80%`, `85%`, `90%`, `100%`).
* **Zero-Latency Non-Blocking Control**: Asynchronous C++ backend paired with automated `systemd-tmpfiles` permissions (`/usr/lib/tmpfiles.d/tide-island-battery.conf`) for instantaneous toggling without root prompts.

---

## Privacy & Media Activity HUD

* **Activity Bubbles**: Independent circular satellite bubbles pop out on the right of the dynamic island when camera (``) or microphone (``) streams are active (pulsing green for camera, orange for microphone, red when muted).
* **Interactive Drop-Down HUD**: Click to inspect applications currently accessing devices with process PIDs, one-click app mute/unmute, and master microphone kill switches.
* **Smart Filter**: Filters out transient 1–5ms enumeration probes via `/proc/<pid>/fd` descriptor inspection to prevent false UI flickers.

---

## System Glance & Mini Dashboard

Triggered via `Super + G`, Control Center, or `quickshell ipc call glance toggle`:
* **User Profile & Diagnostics**: Circular user avatar, hostname, system uptime, and multi-metric battery telemetry (`71% • 80% Cap • 100% Health`).
* **Hardware Meters**: Real-time meters for CPU utilization & core temperature, RAM & Swap consumption, active network throughput (`↓ MB/s`, `↑ KB/s`), and disk storage.
* **Package Updates**: Multi-distro update checking across Arch Linux (`checkupdates`/`pacman`), Debian/Ubuntu (`apt`), Fedora (`dnf`), and openSUSE (`zypper`), with one-click terminal updater.
* **Kernel & Scheduler Telemetry**: Active Linux kernel release, CPU governor (`powersave`), 1m/5m/15m system load averages, and active scheduling tasks.
* **100% On-Demand**: Timers and telemetry readers only run while the dashboard is visible (0% CPU at idle).

---

## Native Dynamic Island Lockscreen

Wayland lockscreen invoked via `tide-island-lock`, `tide-island --lock`, or desktop shortcuts:
* **Fluid Zoom-Blur Morphing**: Enters with a dynamic zoom-blur morph directly from the resting dynamic island capsule and smoothly lifts and unblurs upon unlocking.
* **Embedded Hero Music Player**: High-resolution album art, live 5-bar audio visualizer (Cava telemetry or procedural waves), pill capsule scrubber, and hero playback buttons.
* **Linux PAM Authentication**: Robust PAM authentication, Enter-to-unlock, `Esc`/`Ctrl+U` to clear, error shake animations, and `faillock` lockout countdown timers.
* **Cute Password Pearls**: Frosted glass pill input with bouncing 14px pearl bullets that dynamically compact for longer passwords.
* **Multi-Monitor Standby**: Non-primary displays display an elegant ambient clock and date over blurred wallpaper.
* **Soft Power Controls**: Rounded glass power buttons (`Sleep`, `Restart`, `Power Off`) with safe confirmation.

---

## Media Player & Marquee Scrolling

* Full MPRIS player with track title, artist, album art, seekable progress bar, and volume slider.
* **Marquee Title Scrolling**: Smooth scrolling for long track titles with an initial 1.8s reading pause and seamless looping (with a static ellipsis fallback option in settings for 0% CPU).
* **Dead-Reckoning Extrapolation**: Replaced high-frequency D-Bus polling with local timestamp dead-reckoning (`Position_0 + (Now - t_0) * Rate`), delivering 60 FPS slider motion with zero D-Bus traffic.

---

## Lyrics Displayer

* Real-time synchronized lyrics fetched via the `lyricsmpris` backend.
* Smooth auto-scrolling with current line highlighting and click-to-seek support.
* **On-Demand Lifecycle**: Daemon is spawned conditionally only when lyrics are visible, and automatically exits after 30 seconds of inactivity to save RAM.

---

## Clipboard History & File Shelf

* **Clipboard History (`Super + V`)**: Powered by `cliphist` with asynchronous image decoding and race-condition guards.
* **File Shelf**: Drag and drop temporary files or images onto the shelf for quick access across workspaces, with a one-click **Clear All** action.
* Direct supervision via Quickshell eliminates redundant background wrapper scripts.

---

## Weather & Calendar

* **Weather (`Super + E`)**: Automatic geolocation or custom city name, temperature units (°C or °F), conditions glyphs, and multi-day forecast.
* **Calendar (`Super + K`)**: Interactive month view with week numbers, relative date indicators, and integrated scratchpad notes (saved automatically per day).

---

## Unified Spotlight Search & Calculator

* **Spotlight Interface (`Super + Space`)**: macOS-style unified modal search launcher.
* **Application Launcher**: Instant search over desktop entries with asynchronous icon loading and fallback character badges.
* **Inline Clipboard Search**: Type `clip <query>` or `cb <query>` to search and paste recent clipboard snippets directly from Spotlight.
* **Math & Scientific Calculation**: Hand-parsed arithmetic (`2 + 2 * 3`), powers, trigonometric functions, roots (`sqrt(144)`), and percentages without `eval()`.
* **Unit & Data Conversions**: Real-time conversions for length (`10 km to mi`), temperature (`72 F to C`), mass (`5 kg to lbs`), and digital storage (`16 GB to MB`).
* **Direct Web & URL Launching**: Paste or type valid domains/URLs to open directly in the default browser.
* **Frecency Auto-Ranking**: Dynamically ranks recently and frequently launched items with half-life decay.
* **Local File Lookup**: Debounced background search powered by `fd`.
* **Lazy On-Demand Lifecycle**: Completely unloads from memory when closed (0% CPU, 0 MB RAM idle).

---

## Battery Profile Management

* **3-Mode Carousel**: Intuitive toggle between **Power Saver** (`power-saver`), **Balanced** (`balanced`), and **Performance** (`performance`).
* **Shared Reusable Component**: Seamlessly integrated inside both the Control Center drawer and Spotlight Search hero banner.
* **Interactive Control**: Supports both smooth horizontal dragging/swiping and direct 1-click slot selection.
* **Hardware Thresholds**: Integrated with laptop battery conservation mode badge (e.g. 80% charge threshold).
* **CLI & IPC Control**: Scriptable via `quickshell ipc call battery setProfile <mode>`, `setSaver`, `setBalanced`, and `setPerformance`.

