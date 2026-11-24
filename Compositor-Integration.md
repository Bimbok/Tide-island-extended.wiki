# Compositor Integration

Tide Island Extended is purpose-built for modern Wayland compositors, with first-class support for **Hyprland** and **niri**.

---

## Compositor Detection Order

When Tide Island starts, it identifies your compositor using the following order:
1. `TIDE_ISLAND_COMPOSITOR` environment variable (if explicitly set to `hyprland` or `niri`).
2. `$XDG_CURRENT_DESKTOP` (e.g. `Hyprland` or `niri`).
3. Sockets check (`$NIRI_SOCKET` or `$HYPRLAND_INSTANCE_SIGNATURE`).
4. Fallback to Hyprland.

---

## Hyprland

### 1. Autostart
If you enabled the systemd user service during installation:
```bash
systemctl --user enable --now tide-island.service
```
No extra autostart line is needed!

Alternatively, to start it directly from `hyprland.conf`:
```conf
exec-once = tide-island
```
Or in `hyprland.lua`:
```lua
hl.exec_once("tide-island")
```

### 2. Recommended Keybindings (`hyprland.conf`)
Add these bindings to your `~/.config/hypr/hyprland.conf` to control Tide Island:

```conf
# --- Tide Island Extended Keybindings ---
bind = SUPER, Space, exec, quickshell ipc call tide toggleApplicationLauncher
bind = SUPER, V,     exec, quickshell ipc call tide toggleClipboard
bind = SUPER, G,     exec, quickshell ipc call glance toggle
bind = SUPER, E,     exec, quickshell ipc call tide toggleWeather
bind = SUPER, K,     exec, quickshell ipc call tide toggleCalendar
bind = SUPER, M,     exec, quickshell ipc call tide togglePlayer
bind = SUPER, C,     exec, quickshell ipc call tide toggleControlCenter
bind = SUPER, N,     exec, quickshell ipc call tide toggleNotificationCenter
bind = SUPER, Escape,exec, quickshell ipc call tide togglePowerMenu

# Toggle between Dynamic Island and Top Notch styles
bind = SUPER ALT, N, exec, quickshell ipc call island toggleStyle

# Dynamic Island Lockscreen
bind = SUPER, L,     exec, tide-island-lock

# Screen Recording (Toggle Record / Instant Replay)
bind = SUPER ALT, R, exec, quickshell ipc call recorder toggle
bind = SUPER ALT, S, exec, quickshell ipc call recorder saveReplay 30
```

### 3. Layer Rules & Window Rules
Tide Island utilizes Wayland layer-shell. To ensure smooth blur and proper layering under Hyprland, add:

```conf
# Blur for Tide Island panels
layerrule = blur, quickshell:.*
layerrule = ignorealpha 0.2, quickshell:.*

# Ensure lockscreen stays on top
layerrule = order 10, quickshell:lockscreen
```

### 4. Night Light
Tide Island integrates with `hyprsunset` for night light toggling inside the Control Center drawer. Ensure `hyprsunset` is installed for this toggle.

---

## niri

Tide Island has native support for `niri`, including focused-output IPC commands, workspace change hints, native niri overview triggers, and `gammastep` night light.

### 1. Autostart (`config.kdl`)
In `~/.config/niri/config.kdl`:
```kdl
spawn-at-startup "tide-island"
```

### 2. Keybindings (`config.kdl`)
In `~/.config/niri/config.kdl`:
```kdl
binds {
    Mod+Space { spawn "quickshell" "ipc" "call" "tide" "toggleApplicationLauncher"; }
    Mod+V     { spawn "quickshell" "ipc" "call" "tide" "toggleClipboard"; }
    Mod+G     { spawn "quickshell" "ipc" "call" "glance" "toggle"; }
    Mod+E     { spawn "quickshell" "ipc" "call" "tide" "toggleWeather"; }
    Mod+K     { spawn "quickshell" "ipc" "call" "tide" "toggleCalendar"; }
    Mod+M     { spawn "quickshell" "ipc" "call" "tide" "togglePlayer"; }
    Mod+C     { spawn "quickshell" "ipc" "call" "tide" "toggleControlCenter"; }
    Mod+N     { spawn "quickshell" "ipc" "call" "tide" "toggleNotificationCenter"; }
    Mod+Escape { spawn "quickshell" "ipc" "call" "tide" "togglePowerMenu"; }

    Mod+Alt+N { spawn "quickshell" "ipc" "call" "island" "toggleStyle"; }
    Mod+L     { spawn "tide-island-lock"; }

    Mod+Alt+R { spawn "quickshell" "ipc" "call" "recorder" "toggle"; }
}
```

### 3. Layer Rules in niri (`config.kdl`)
```kdl
layer-rules {
    match namespace="quickshell:.*" {
        block-out-from "screencast"
    }
}
```

### 4. Custom niri Shortcuts Configuration
Tide Island can automatically load and synchronize dedicated niri shortcuts from:
```
~/.config/tide-island/niri-shortcuts.kdl
```

---

## Idle Daemon Integration

You can pair `tide-island-lock` with `hypridle` to automatically lock the screen on inactivity and turn off displays.

In `~/.config/hypr/hypridle.conf`:

```conf
general {
    lock_cmd = tide-island-lock
    before_sleep_cmd = loginctl lock-session
    after_sleep_cmd = hyprctl dispatch dpms on
}

listener {
    timeout = 300                                 # 5 min
    on-timeout = tide-island-lock                 # Lock screen
}

listener {
    timeout = 330                                 # 5.5 min
    on-timeout = hyprctl dispatch dpms off        # Screen off
    on-resume = hyprctl dispatch dpms on          # Screen on
}

listener {
    timeout = 1800                                # 30 min
    on-timeout = systemctl suspend                # Suspend PC
}
```
