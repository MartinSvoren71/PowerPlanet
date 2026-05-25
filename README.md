# PowerPlanet / laser power meters / osx sw

**by Jupiter Electronics**

A native macOS app for laser power meters communicating over USB serial (SCPI protocol).  
Confirmed working with the Coherent PowerMax-USB series — no drivers, no Python, no third-party packages required.

![macOS 13+](https://img.shields.io/badge/macOS-13%2B-blue) ![Swift](https://img.shields.io/badge/Swift-5-orange) ![Apple Silicon](https://img.shields.io/badge/Apple%20Silicon-arm64-lightgrey) ![License](https://img.shields.io/badge/license-MIT-green)

---

## Features

| | |
|---|---|
| **Auto-connect** | Scans USB serial ports every 2 s and connects automatically when a meter is plugged in |
| **Live power display** | Large auto-scaling readout — W, mW, µW, or nW depending on signal level |
| **Scrolling chart** | 300-sample history sparkline with min / max labels |
| **Wavelength** | Software wavelength setting (190–1100 nm) with one-click presets for common laser lines |
| **Averaging** | Configurable N-sample boxcar average (1–1000); changing N takes effect immediately |
| **Gain correction** | Hidden panel (click the green status dot) — compensates for beam splitters, ND filters, or any optical attenuation; retroactively rescales all history, chart, and statistics |
| **Statistics** | Min, Max, Mean, σ (absolute and as % of mean) — all gain-corrected |
| **CSV logging** | One checkbox — creates a timestamped `PowerPlanet_YYYY-MM-DD_HH-mm-ss.csv` on your Desktop |
| **Zero calibration** | Guarded "Zero Now" button (blocks stray light first) |

---

## Compatible devices

| Status | Devices |
|---|---|
| ✅ **Confirmed** | Coherent / II-VI PowerMax-USB — PM10, PM30, PM100, PM150, PM500 |
| ✅ **Confirmed** | Coherent FieldMax-USB |
| 🟡 **Likely** | Newport / MKS — 1936-R, 2936-R, 843-R (via RS-232 adapter) |
| 🟡 **Likely** | Scientech — 372, 38 series (via RS-232 adapter) |
| 🟡 **Likely** | Laser Point — UM, PH series (USB-CDC models) |
| ❌ **Not compatible** | Thorlabs PM100D / PM200 / PM400 — USB-TMC, not serial |
| ❌ **Not compatible** | Ophir Vega / Nova II / Juno — proprietary StarCom protocol |
| ❌ **Not compatible** | Gentec-EO MAESTRO / SOLO 2 — proprietary protocol |

The meter must enumerate as a **USB CDC virtual COM port** (`/dev/tty.usb*`). Meters using USB-TMC will not be detected.

---

## Requirements

| | |
|---|---|
| **macOS** | 13 Ventura or later |
| **Architecture** | Apple Silicon (arm64) |
| **Dependencies** | None |

---

## Installation

### Option A — Pre-built app (simplest)

1. Download `PowerPlanet.app.zip` from [Releases](../../releases)
2. Unzip and drag `PowerPlanet.app` to `/Applications` (or anywhere you like)
3. **First launch only:** right-click → **Open** → **Open** to bypass Gatekeeper
   *(the app is self-signed, not notarized — see [Security note](#security-note) below)*

### Option B — Build from source

Requirements: Xcode Command Line Tools

```bash
xcode-select --install   # if not already installed
git clone https://github.com/your-username/PowerPlanet.git
cd PowerPlanet
bash build.sh
```

The script compiles, bundles, signs, and copies `PowerPlanet.app` to your Desktop, then launches it automatically.

---

## Usage

1. Plug a compatible meter into any USB port
2. PowerPlanet detects it and connects within 2 seconds — the status dot turns **green**
3. Live readings appear immediately

### Gain correction

Use this when the sensor is behind any optics (beam splitter, ND filter, window, fibre coupler, etc.).

- Click the **green status dot** → Gain Correction panel slides open
- Enter the factor manually (e.g. `100` for a 1 % pickoff) or use the quick-select buttons (÷1000 … ×1000)
- All live readings, history, chart, and statistics update instantly
- The raw pre-gain value is shown alongside the corrected reading when a factor is active

### Averaging

Type a number or use the stepper (1–1000 samples).  
At the internal 3 Hz poll rate, N = 30 gives a ~10-second rolling mean — useful for noisy or low-power signals.  
Changing N resets the buffer; history is unaffected.

### CSV logging

Tick **Log to file** — a file named `PowerPlanet_YYYY-MM-DD_HH-mm-ss.csv` is created on your Desktop automatically.  
Each row: `ISO-8601 timestamp, gain-corrected averaged watts`.

---

## Protocol

Meters communicate over a CDC-class USB virtual COM port at **9600 baud, 8N1**.  
PowerPlanet uses the following SCPI commands:

| Command | Response | Notes |
|---|---|---|
| `*IDN?` | Device identification string | Used on connect to verify the meter |
| `READ?` | `<power_W>,<status>,<counter>` | Polled at ~3 Hz; first CSV field parsed as watts |
| `CAL:ZERO:INIT` | — | Triggers internal zero calibration |

> **Note:** Wavelength commands (`CONF:WAV`, `SENS:WAV?`) are accepted by the SCPI parser on confirmed firmware versions but return no response — wavelength is therefore a software-only label used for annotation purposes.

---

## Security note

PowerPlanet is **ad-hoc self-signed** and not notarized with Apple.  
On first launch macOS will show *"app can't be opened because it is from an unidentified developer."*

**Workaround:** right-click → **Open** → **Open**. You only need to do this once.

For organisations requiring notarized software, build from source and sign with your own Apple Developer ID certificate.

---

## Disclaimer

PowerPlanet is an **independent, unofficial** project.  
It is not affiliated with, endorsed by, or supported by Coherent Corp.  
*Coherent* and *PowerMax* are trademarks of Coherent Corp.  
This software communicates with devices over their standard serial interface using the open SCPI / IEEE 488.2 protocol.

---

## License

MIT — see [`LICENSE`](LICENSE)

---

*Made with ❤️ by [Jupiter Electronics](https://jupiterelectronics.com)*
