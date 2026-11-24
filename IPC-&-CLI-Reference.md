# IPC & CLI Reference

Tide Island Extended provides comprehensive command-line tools and IPC controls via Quickshell's inter-process communication protocol.

---

## Command-Line Binaries

Tide Island installs several executable binaries into `/usr/bin/`:

| Binary | Description |
|---|---|
| `tide-island` | The core desktop daemon. Launches the Dynamic Island, notification server, and panel system. |
| `tide-island-lock` | Launches the native Dynamic Island lockscreen. |
| `tide-island-config-app` | Opens the graphical Qt6 configuration and settings application. |
| `tide-island-equalizer` | The standalone real-time 10-band DSP PipeWire equalizer daemon. |

---

## Quickshell IPC Calls

All runtime widgets and panels can be remotely invoked using:
```bash
quickshell ipc call <target> <method> [args...]
```

### Dynamic Island Style & Visibility
| Command | Arguments | Description |
|---|---|---|
| `quickshell ipc call island toggle` | None | Toggle visibility of dynamic island capsules |
| `quickshell ipc call island show` | None | Force show island capsules |
| `quickshell ipc call island hide` | None | Force hide island capsules |
| `quickshell ipc call island toggleStyle` | None | Toggle between Dynamic Island and Top Notch styles |
| `quickshell ipc call island setStyle` | `island` or `notch` | Explicitly set island presentation style |

### Interactive Panels & Widgets
| Command | Arguments | Description |
|---|---|---|
| `quickshell ipc call tide togglePlayer` | None | Toggle Media Player panel |
| `quickshell ipc call tide toggleControlCenter` | None | Toggle Control Center drawer and quick toggles |
| `quickshell ipc call tide togglePowerMenu` | None | Open/close system power menu |
| `quickshell ipc call tide toggleFileShelf` | None | Toggle drag-and-drop File Shelf |
| `quickshell ipc call tide toggleWallpaperPicker` | None | Open/close wallpaper switcher |
| `quickshell ipc call tide toggleApplicationLauncher`| None | Open/close application launcher |
| `quickshell ipc call tide toggleCalendar` | None | Toggle Calendar and notes view |
| `quickshell ipc call tide toggleWeather` | None | Toggle Weather view |
| `quickshell ipc call weather refresh` | None | Force refresh weather telemetry |
| `quickshell ipc call tide toggleClipboard` | None | Open/close clipboard history manager |
| `quickshell ipc call tide toggleNotificationCenter`| None | Open/close Notification Center |
| `quickshell ipc call glance toggle` | None | Open or close System Glance & Mini Dashboard |
| `quickshell ipc call privacy toggle` | None | Open or close Privacy & Media Activity HUD |

### Screen Recorder & Replay
| Command | Arguments | Description |
|---|---|---|
| `quickshell ipc call recorder toggle` | None | Start or stop screen recording |
| `quickshell ipc call recorder start` | None | Start recording screen |
| `quickshell ipc call recorder stop` | None | Stop recording and finalize MP4 |
| `quickshell ipc call recorder toggleMic` | None | Toggle microphone audio capture during recording |
| `quickshell ipc call recorder pause` | None | Pause or resume active recording |
| `quickshell ipc call recorder toggleReplay` | None | Start or stop background instant replay buffer |
| `quickshell ipc call recorder saveReplay` | `<seconds>` (e.g. `10`, `30`, `60`) | Save instant replay clip to disk |
| `quickshell ipc call recorder openRecordings` | None | Open recordings directory in default file manager |
| `quickshell ipc call recorder openReplays` | None | Open replays directory in default file manager |

### Theme & Lockscreen
| Command | Arguments | Description |
|---|---|---|
| `quickshell ipc call theme reload` | None | Hot-reload color palette from `colors.json` |
| `quickshell ipc call lock lock` | None | Lock the screen immediately |
| `quickshell ipc call lock unlock` | None | Dismiss and unlock the screen |
| `quickshell ipc call lock toggle` | None | Toggle lockscreen state |

---

## Systemd Service Management

Tide Island runs as a systemd user service:

```bash
# Start Tide Island
systemctl --user start tide-island.service

# Restart after configuration or binary update
systemctl --user restart tide-island.service

# Stop Tide Island
systemctl --user stop tide-island.service

# Enable automatic start on login
systemctl --user enable tide-island.service

# Inspect live log stream
journalctl --user -u tide-island.service -f
```
