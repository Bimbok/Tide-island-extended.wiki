# Troubleshooting & FAQ

Common questions, troubleshooting steps, and configuration solutions for Tide Island Extended.

---

## Table of Contents
1. [General Diagnosis & Logs](#general-diagnosis--logs)
2. [Audio & Equalizer Issues](#audio--equalizer-issues)
3. [Screen Recorder Permissions](#screen-recorder-permissions)
4. [Lockscreen PAM Authentication](#lockscreen-pam-authentication)
5. [Package Update Counters Across Distros](#package-update-counters-across-distros)
6. [Battery Conservation Mode Permissions](#battery-conservation-mode-permissions)
7. [Dependencies & Wayland Protocols](#dependencies--wayland-protocols)

---

## General Diagnosis & Logs

To check runtime logs and detect any missing Wayland protocols or errors:

```bash
# View real-time user service logs
journalctl --user -u tide-island.service -f

# Run directly from terminal to inspect console output
systemctl --user stop tide-island.service
tide-island
```

---

## Audio & Equalizer Issues

### Equalizer is not producing sound or streams don't route
* **Verify PipeWire**: Tide Island requires PipeWire and WirePlumber:
  ```bash
  systemctl --user status pipewire wireplumber
  ```
* **Verify Socket Permissions**: Ensure the equalizer socket exists and has correct user permissions:
  ```bash
  ls -la /run/user/$UID/tide-equalizer.sock
  ```
* **Verify Sink**: When the equalizer is enabled, run `wpctl status` or `pactl list sinks short` and ensure `tide_equalizer_sink` appears.
* **Stream Fallback**: If an audio application doesn't automatically move to the equalizer sink, open the **Mixer** tab in the Audio flyout and ensure its volume is not muted.

---

## Screen Recorder Permissions

Tide Island uses `gpu-screen-recorder` for hardware-accelerated screen capture:
* Ensure `gpu-screen-recorder` is installed:
  ```bash
  which gpu-screen-recorder
  ```
* **NVIDIA Users**: Make sure the proprietary driver or NVK with proper DRM modesetting is active (`nvidia-drm.modeset=1`).
* **Recordings Directory**: Videos and instant replays are saved to:
  ```
  ~/Videos/Recordings/
  ~/Videos/Replays/
  ```
  Tide Island automatically creates these directories if they do not exist.

---

## Lockscreen PAM Authentication

### Failed password attempts or "Authentication Failure"
* **PAM Configuration**: Different Linux distributions configure PAM services slightly differently:
  * Arch Linux, Fedora, and Debian typically use `login` or `system-auth`.
  * If your system uses a dedicated Hyprland PAM rule (such as `hyprlock`), open **Tide Island Settings** $\rightarrow$ **Lockscreen** and change the **PAM Service** field to `hyprlock` (or edit `"pamService": "hyprlock"` in `~/.config/tide-island/config.json`).
* **Locked out / faillock**: If you enter the wrong password repeatedly, Linux PAM's `faillock` module may temporarily lock authentication for 10–15 minutes. Wait for the live countdown timer on the lockscreen to expire or unlock from a TTY with `faillock --user <username> --reset`.

---

## Package Update Counters Across Distros

Starting in **v1.3.1**, System Glance natively queries package managers asynchronously depending on your OS:

| Distro | Tool Used | Refresh Trigger |
|---|---|---|
| **Arch Linux** | `checkupdates` / `pacman` | `/var/lib/pacman/db.lck` & `/var/log/pacman.log` |
| **Debian / Ubuntu** | `apt-get -s upgrade` | `/var/log/dpkg.log` |
| **Fedora** | `dnf check-update -q` | `/var/log/dnf.log` |
| **openSUSE** | `zypper -q lu` | `/var/log/zypp/history` |

* If updates show `0` on Debian/Ubuntu/Fedora, ensure your package index has been refreshed (`sudo apt update` or `sudo dnf check-update`). System Glance queries available updates without requiring root privileges.

---

## Battery Conservation Mode Permissions

Laptop charge capping (such as Lenovo IdeaPad 80% conservation mode or standard `charge_control_end_threshold`) requires write access to the relevant sysfs node:

The installer sets up a `systemd-tmpfiles` configuration rule in `/usr/lib/tmpfiles.d/tide-island-battery.conf`:
```
w /sys/bus/platform/drivers/ideapad_acpi/VPC2004:00/conservation_mode - - - - 0
z /sys/bus/platform/drivers/ideapad_acpi/VPC2004:00/conservation_mode 0666 - - -
z /sys/class/power_supply/BAT*/charge_control_end_threshold 0666 - - -
```
To apply immediately without rebooting:
```bash
sudo systemd-tmpfiles --create /usr/lib/tmpfiles.d/tide-island-battery.conf
```

---

## Dependencies & Wayland Protocols

* **Quickshell**: Tide Island requires Quickshell >= v0.3.0. If your distribution doesn't package a recent version, running `./install.sh --force-build-quickshell` will build the verified compatibility release automatically.
* **Layer Shell Protocol**: Ensure your compositor supports `zwlr_layer_shell_v1` (native in Hyprland, niri, Sway, River).
