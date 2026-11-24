# Audio Equalizer Daemon

Tide Island Extended includes a high-performance native C++ audio equalizer daemon: `tide-equalizer`.

---

## Table of Contents
1. [DSP Architecture](#dsp-architecture)
2. [Frequency Bands & Presets](#frequency-bands--presets)
3. [PipeWire Integration & Socket Protocol](#pipewire-integration--socket-protocol)
4. [SIMD Power-of-Two DSP FrameRing](#simd-power-of-two-dsp-framering)
5. [Zero-Resource On-Demand Lifecycle](#zero-resource-on-demand-lifecycle)
6. [State Persistence & Debouncing](#state-persistence--debouncing)

---

## DSP Architecture

The equalizer daemon operates directly on real-time stereo PCM streams (32-bit floating point, 48 kHz standard):

* **10-Band Peaking Biquad Filters**: Direct Form II transposed IIR filter stages cascaded per channel.
* **Stereo Dynamics Processing**: Five dynamics modes:
  * `off`: Pure biquad filter curve.
  * `smooth`: Gentle RMS-based soft compression.
  * `dynamic_eq`: Frequency-selective compression that attenuates harsh peaks dynamically.
  * `warm`: Subtle harmonic warming with tube-style saturation curve.
  * `crisp`: Transient enhancement for vocal and instrument clarity.
* **Stereo Balance & Mono Summing**: Continuous Left/Right balance slider and a mono summing toggle (`(L + R) * 0.5`).

---

## Frequency Bands & Presets

### Precision Frequency Bands
Each band provides continuous gain adjustment from **-12.0 dB** to **+12.0 dB**:

| Band | Center Frequency | Filter Type | Q Factor |
|---|---|---|---|
| **Sub-Bass** | 31 Hz | Peaking Biquad | 1.41 |
| **Bass** | 63 Hz | Peaking Biquad | 1.41 |
| **Warmth** | 125 Hz | Peaking Biquad | 1.41 |
| **Low-Mid** | 250 Hz | Peaking Biquad | 1.41 |
| **Mid** | 500 Hz | Peaking Biquad | 1.41 |
| **Upper-Mid** | 1 kHz | Peaking Biquad | 1.41 |
| **Presence** | 2 kHz | Peaking Biquad | 1.41 |
| **Clarity** | 4 kHz | Peaking Biquad | 1.41 |
| **Air / Treble** | 8 kHz | Peaking Biquad | 1.41 |
| **Brilliance** | 16 kHz | Peaking Biquad | 1.41 |

### Curated Presets
* **Flat**: All bands at 0.0 dB.
* **Bass Boost**: Enhanced low end (+5 dB at 31/63/125 Hz).
* **Vocal**: Clean mid lift (+3 dB at 1 kHz and 2 kHz) with gentle low cut.
* **Rock**: Classic V-curve with boosted punch and crisp cymbals.
* **Classical**: Natural orchestral balance with subtle warmth.
* **Electronic**: Heavy sub-bass elevation and crisp highs.
* **Pop**: Controlled low-mid compression with clear presence.
* **Treble Boost**: High frequency shelf enhancement (+4 to +6 dB at 8/16 kHz).

---

## PipeWire Integration & Socket Protocol

### Audio Graph Routing
When enabled:
1. `tide-equalizer` instantiates a dedicated PipeWire virtual audio sink: `tide_equalizer_sink`.
2. All desktop audio playback streams are automatically routed into `tide_equalizer_sink`.
3. The daemon captures audio, processes it through the 10-band DSP pipeline on its real-time audio thread, and writes the output directly to the currently selected physical hardware sink (speakers, headphones, or Bluetooth).
4. Switching audio outputs in the Audio Flyout dynamically updates the equalizer's target device without interrupting playback.

### Socket Protocol
Tide Island communicates with `tide-equalizer` via a secure UNIX domain socket:
```
/run/user/<UID>/tide-equalizer.sock
```
Socket permissions are restricted to user-only (`0600`) with safe atomic `umask(0177)`.

#### Common Socket Commands:
```
SET_BAND <0-9> <gain_dB>     # Adjust individual band gain
SET_ALL_BANDS <g0> ... <g9>  # Adjust all 10 bands simultaneously
SET_PRESET <name>            # Apply preset profile
SET_BALANCE <-1.0 to 1.0>    # Set stereo balance
SET_MONO <0|1>               # Toggle mono summing
SET_MODE <mode_name>         # Set dynamics mode (off, smooth, dynamic_eq, warm, crisp)
SET_TARGET <sink_name>       # Update hardware destination sink
GET_STATE                    # Query active configuration state
```

---

## SIMD Power-of-Two DSP FrameRing

In version `1.3.1`, the audio processing ring buffer was refactored for maximum real-time throughput:
* The buffer capacity is strictly constrained to a power-of-two (e.g. 8192 frames).
* Replaced slow per-frame `% cap_` integer modulo division in the hot audio loop with bitwise masking (`index & mask_`).
* Data copy operations use 1–2 contiguous SIMD-vectorized `std::memcpy` and `std::memset` blocks.
* Eliminates audio buffer underruns, dropouts, and CPU wakeups in low-latency PipeWire quantum configurations (e.g. 128 / 256 samples).

---

## Zero-Resource On-Demand Lifecycle

Unlike traditional system equalizers (such as EasyEffects or JamesDSP) that run heavy daemons continuously in the background:
* When equalization is toggled **OFF**: The `tide-equalizer` binary terminates immediately. It consumes **0% CPU, 0 MB RAM, and 0 background threads**.
* When toggled **ON**: The process starts on demand in <20 ms with a lightweight footprint (~4.7 MB RSS).
* UI delegates in QML are dynamically destroyed when the Equalizer flyout is closed.

---

## State Persistence & Debouncing

* Equalizer settings are saved to `~/.config/tide-island/equalizer.json`.
* State saves are debounced via a 250 ms native PipeWire event loop timer, preventing heavy disk I/O when dragging sliders.
* State writes use atomic temporary file replacement (`write` $\rightarrow$ `fsync` $\rightarrow$ `rename`) with write-integrity verification, preventing configuration corruption if disk space is full.
