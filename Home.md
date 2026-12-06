# Welcome to the Tide Island Extended Wiki!

**Tide Island Extended** is an independently maintained, ultra-responsive desktop widget and control center for **Hyprland** and **niri**, styled after the Dynamic Island concept.

When resting, it sits compactly in your bar or screen corner as a minimalist pill or attached MacBook-style notch. When interacted with, it dynamically expands into a comprehensive suite of panels: media player, lyrics display, workspace switcher, system settings, interactive notifications, hardware telemetry, audio DSP equalizer, screen recording, and system glance.

---

## Quick Navigation

| Guide | Description |
|---|---|
| **[Installation Guide](Installation-Guide)** | Installation methods for Arch Linux, Debian/Ubuntu, Fedora, openSUSE, and NixOS. |
| **[Compositor Integration](Compositor-Integration)** | Complete setup, keybindings, window rules, and idle daemon configs for Hyprland and niri. |
| **[Island Modes & Features](Island-Modes-&-Features)** | Deep dive into Dynamic Island vs Top Notch, Multi-Audio, Screen Recording, Battery Health, and Lockscreen. |
| **[Audio Equalizer Daemon](Audio-Equalizer-Daemon)** | Architecture, PipeWire filter-chains, real-time SIMD DSP FrameRing, and socket IPC of `tide-equalizer`. |
| **[Configuration & Theming](Configuration-&-Theming)** | Using the Config App, editing `userconfig.json`, and setting up live hot-reloading Matugen color themes. |
| **[IPC & CLI Reference](IPC-&-CLI-Reference)** | Exhaustive list of `quickshell ipc call` commands, desktop binaries, and scripting hooks. |
| **[Troubleshooting & FAQ](Troubleshooting-&-FAQ)** | Common questions, permissions, audio routing solutions, log inspections, and debugging. |

---

## Key Highlights

* **Fluid Dual-Style Morphing**: Seamlessly switch between the floating **Dynamic Island** (capsule pill with customizable top margin) and top-attached **MacBook-Style Notch** (flush with top bezel at `y: 0`, 0px top corners, smooth rounded bottom corners) with `Super + Alt + N` or via settings.
* **Unified Spotlight Search & Math Evaluator**: macOS-style Spotlight modal (`Super + Space`) with application launching, inline clipboard search (`clip <query>`), safe arithmetic/conversions without `eval()`, direct URL opening, battery profile control, and local file lookup.
* **Native 10-Band DSP Equalizer**: Dedicated low-latency C++ audio daemon (`tide-equalizer`) with 10 peaking biquad filters, 8 curated presets, stereo balance, and zero-resource on-demand lifecycle (0% CPU, 0 MB RAM when disabled).
* **Multi-Device Simultaneous Output ("Multi-Audio")**: Play audio across multiple physical outputs (e.g. Speakers + Bluetooth earbuds + USB DAC) at the same time with independent device sliders and automatic PipeWire combined-sink orchestration.
* **Native GPU Screen Recorder & Instant Replay**: Dedicated screen recorder powered by `gpu-screen-recorder` with zero-overhead `pidfd` monitoring, mic capture, and 10s/30s/60s instant replay clipping.
* **Battery Profile & Health Mode**: Direct 3-mode power profile selector (Power Saver, Balanced, Performance) and laptop battery conservation threshold (80%).
* **System Glance & Mini Dashboard**: On-demand system dashboard (`Super + G`) displaying live CPU/RAM/GPU telemetry, disk capacity, network throughput, Linux kernel/scheduler stats, and multi-distro package update checks (Arch, Debian/Ubuntu, Fedora, openSUSE).
* **Native Dynamic Island Lockscreen**: Authentic Wayland lockscreen (`tide-island-lock`) with zoom-blur morphing, hero media player, live audio visualizer, PAM security, lockout detection, and multi-monitor ambient standby.
* **Resource Efficient**: Engineered for ~0.1%–0.5% idle CPU usage, ~50–65 MB unique process RAM, and fully on-demand background daemons.

---

## Quick Start

### Install on Arch Linux:
```bash
curl -LO https://github.com/Bimbok/Tide-island-extended/releases/latest/download/tide-island-extended-x86_64.pkg.tar.zst && sudo pacman -U tide-island-extended-x86_64.pkg.tar.zst
```

### Install from Source:
```bash
git clone https://github.com/Bimbok/Tide-island-extended.git
cd Tide-island-extended
./install.sh
```

### Start Service:
```bash
systemctl --user enable --now tide-island.service
```

Launch the configuration UI anytime with:
```bash
tide-island-config-app
```
