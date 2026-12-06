# IPC & CLI Reference

Tide Island Extended provides a comprehensive command-line interface and IPC protocol via Quickshell's inter-process communication mechanism.

---

## Command-Line Binaries

Tide Island installs the following executable binaries into `/usr/bin/`:

| Binary | Description |
|---|---|
| `tide-island` | Core desktop daemon. Launches the Dynamic Island, notification server, and panel system. |
| `tide-island-lock` | Native Dynamic Island Wayland lockscreen with PAM authentication. |
| `tide-island-config-app` | Graphical Qt6 settings and theme customization application. |
| `tide-island-equalizer` | Standalone real-time 10-band DSP PipeWire audio equalizer daemon. |

---

## Quickshell IPC Protocol

All runtime widgets, panels, and services can be remotely invoked using:
```bash
quickshell ipc call <target> <method> [args...]
```

### Spotlight Search & Application Launchers
| Command | Arguments | Description |
|---|---|---|
| `quickshell ipc call spotlight toggle` | None | Toggle unified Spotlight search modal |
| `quickshell ipc call spotlight show` | None | Open Spotlight search modal |
| `quickshell ipc call spotlight close` | None | Close Spotlight search modal |
| `quickshell ipc call tide toggleSpotlight` | None | Alternative toggle for Spotlight search |
| `quickshell ipc call tide showSpotlight` | None | Alternative open for Spotlight search |
| `quickshell ipc call tide closeSpotlight` | None | Alternative close for Spotlight search |
| `quickshell ipc call launcher toggle` | None | Toggle application launcher grid |
| `quickshell ipc call appLauncher toggle` | None | Alternative trigger for application launcher |

### Battery & Power Profiles
| Command | Arguments | Description |
|---|---|---|
| `quickshell ipc call battery toggle` | None | Open/toggle Control Center battery profile drawer |
| `quickshell ipc call battery show` | None | Open battery profile drawer |
| `quickshell ipc call battery setProfile` | `power-saver`, `balanced`, or `performance` | Apply power profile via power-profiles-daemon or TLP |
| `quickshell ipc call battery setSaver` | None | Immediately switch to Power Saver profile |
| `quickshell ipc call battery setBalanced` | None | Immediately switch to Balanced profile |
| `quickshell ipc call battery setPerformance` | None | Immediately switch to High Performance profile |
| `quickshell ipc call tide setPowerProfile` | `power-saver`, `balanced`, or `performance` | Alternative trigger to set power profile |
| `quickshell ipc call tide toggleBattery` | None | Alternative trigger to toggle battery drawer |

### Audio & 10-Band DSP Equalizer
| Command | Arguments | Description |
|---|---|---|
| `quickshell ipc call equalizer toggle` | None | Toggle 10-band DSP Audio Equalizer flyout |
| `quickshell ipc call equalizer show` | None | Open 10-band DSP Audio Equalizer flyout |
| `quickshell ipc call equalizer close` | None | Close Audio Equalizer flyout |
| `quickshell ipc call tide toggleEqualizer` | None | Alternative trigger for Audio Equalizer |
| `quickshell ipc call tide showEqualizer` | None | Alternative trigger to show Audio Equalizer |
| `quickshell ipc call player toggle` | None | Toggle Expanded Music Player flyout |

### Dynamic Island Style & Visibility
| Command | Arguments | Description |
|---|---|---|
| `quickshell ipc call island toggle` | None | Toggle visibility of dynamic island capsules |
| `quickshell ipc call island show` | None | Force show island capsules |
| `quickshell ipc call island hide` | None | Force hide island capsules |
| `quickshell ipc call island toggleStyle` | None | Toggle between Dynamic Island and Top Notch styles |
| `quickshell ipc call island setStyle` | `island` or `notch` | Explicitly set island presentation style |
| `quickshell ipc call tide toggleStyle` | None | Alternative trigger to toggle island style |
| `quickshell ipc call tide setStyle` | `island` or `notch` | Alternative trigger to set island style |

### Control Center & Quick Toggles
| Command | Arguments | Description |
|---|---|---|
| `quickshell ipc call controlCenter toggle` | None | Toggle Control Center drawer and quick toggles |
| `quickshell ipc call controlCenter show` | None | Open Control Center |
| `quickshell ipc call controlCenter close` | None | Close Control Center |
| `quickshell ipc call tide toggleControlCenter` | None | Alternative trigger for Control Center |
| `quickshell ipc call powerMenu toggle` | None | Toggle session power menu (sleep, reboot, poweroff) |
| `quickshell ipc call tide togglePowerMenu` | None | Alternative trigger for Power Menu |
| `quickshell ipc call notificationCenter toggle` | None | Toggle Notification Center |
| `quickshell ipc call notificationCenter toggleDnd` | None | Toggle native Do Not Disturb mode (`enabled` / `disabled`) |
| `quickshell ipc call notificationCenter enableDnd` | None | Enable native Do Not Disturb mode |
| `quickshell ipc call notificationCenter disableDnd` | None | Disable native Do Not Disturb mode |
| `quickshell ipc call notificationCenter dndStatus` | None | Query native Do Not Disturb status |
| `quickshell ipc call controlCenter toggleDnd` | None | Toggle Do Not Disturb via `controlCenter` target (also supports `enableDnd`, `disableDnd`, `dndStatus`) |
| `quickshell ipc call island toggleDnd` | None | Toggle Do Not Disturb via `island` target (also supports `enableDnd`, `disableDnd`, `dndStatus`) |
| `quickshell ipc call tide toggleNotificationCenter` | None | Alternative trigger for Notification Center |

### Productivity & System Utilities
| Command | Arguments | Description |
|---|---|---|
| `quickshell ipc call clipboard toggle` | None | Open/close clipboard manager and history |
| `quickshell ipc call clipboard clear` | None | Clear entire clipboard history |
| `quickshell ipc call clipboard delete` | `<id>` | Delete specific item from clipboard history |
| `quickshell ipc call tide toggleClipboard` | None | Alternative trigger for clipboard manager |
| `quickshell ipc call fileShelf toggle` | None | Toggle temporary drag-and-drop File Shelf |
| `quickshell ipc call tide toggleFileShelf` | None | Alternative trigger for File Shelf |
| `quickshell ipc call glance toggle` | None | Open or close System Glance & Mini Dashboard |
| `quickshell ipc call dashboard toggle` | None | Alternative trigger for System Glance |
| `quickshell ipc call privacy toggle` | None | Open or close Privacy & Media Activity HUD |
| `quickshell ipc call calendar toggle` | None | Toggle Calendar and notes view |
| `quickshell ipc call weather toggle` | None | Toggle Weather and forecast view |
| `quickshell ipc call weather refresh` | None | Force refresh weather telemetry |
| `quickshell ipc call wallpaperPicker toggle` | None | Open/close wallpaper switcher |
| `quickshell ipc call clock toggle` | None | Open/close expanded clock flyout |
| `quickshell ipc call timer toggle` | None | Open/close countdown timer flyout |

### Hardware Screen Recorder & Instant Replay
| Command | Arguments | Description |
|---|---|---|
| `quickshell ipc call recorder toggle` | None | Start or stop screen recording |
| `quickshell ipc call recorder start` | None | Start recording screen |
| `quickshell ipc call recorder stop` | None | Stop recording and finalize MP4 |
| `quickshell ipc call recorder toggleMic` | None | Toggle microphone audio capture during recording |
| `quickshell ipc call recorder pause` | None | Pause or resume active recording |
| `quickshell ipc call recorder toggleReplay` | None | Start or stop background instant replay buffer |
| `quickshell ipc call recorder saveReplay` | `<seconds>` (e.g. `10`, `30`, `60`) | Save rolling instant replay clip to disk |
| `quickshell ipc call recorder openRecordings` | None | Open recordings folder in default file manager |
| `quickshell ipc call recorder openReplays` | None | Open replays folder in default file manager |

### Theme & Lockscreen
| Command | Arguments | Description |
|---|---|---|
| `quickshell ipc call theme reload` | None | Hot-reload color palette from `colors.json` |
| `quickshell ipc call lock lock` | None | Lock screen immediately |
| `quickshell ipc call lock unlock` | None | Dismiss and unlock screen |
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
