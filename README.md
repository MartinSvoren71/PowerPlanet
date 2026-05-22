
# PowerPlanet

**by Jupiter Electronics**

A native macOS app for the **Coherent PowerMax-USB (PM10)** laser power meter.  
Connects over the device's virtual COM port using the SCPI protocol — no drivers, no Python, no third-party packages required.

---

## Features

| | |
|---|---|
| **Auto-connect** | Scans USB serial ports every 2 s and connects automatically when the PM10 is plugged in |
| **Live power display** | Large auto-scaling readout — W, mW, µW, or nW depending on signal level |
| **Scrolling chart** | 300-sample history sparkline with min / max labels |
| **Wavelength** | Software wavelength setting (190–1100 nm) with one-click presets for common laser lines |
| **Averaging** | Configurable N-sample boxcar average (1–1000); changing N takes effect immediately |
| **Gain correction** | Hidden panel (click the green status dot) — compensates for beam splitters, ND filters, or any optical attenuation; retroactively rescales all history, chart, and statistics |
| **Statistics** | Min, Max, Mean, σ (absolute and as % of mean) — all gain-corrected |
| **CSV logging** | One checkbox — creates a timestamped `PM10_YYYY-MM-DD_HH-mm-ss.csv` on your Desktop |
| **Zero calibration** | Guarded "Zero Now" button (blocks stray light first) |

---

## Requirements

| | |
|---|---|
| **macOS** | 13 Ventura or later |
| **Architecture** | Apple Silicon (arm64) |
| **Device** | Coherent PowerMax-USB / PM10 (firmware V1.6 confirmed) |
| **Dependencies** | None |

---

## Installation

### Option A — Pre-built app (simplest)

1. Download `CoherentPM10.app` from [Releases](../../releases)
2. Drag it to `/Applications` (or anywhere you like)
3. **First launch only:** right-click → **Open** → **Open** to bypass Gatekeeper  
   *(the app is self-signed, not notarized — see [Security note](#security-note) below)*

### Option B — Build from source

Requirements: Xcode Command Line Tools (`xcode-select --install`)

```bash
git clone https://github.com/your-username/CoherentPM10.git
cd CoherentPM10
bash build.sh
```

The script compiles, bundles, signs, and copies `CoherentPM10.app` to your Desktop, then launches it automatically.

---

## Usage

1. Plug the PowerMax-USB into any USB port
2. PowerPlanet detects the device and connects within 2 seconds
3. The green dot in the title bar confirms a live connection — click it to open the **Gain Correction** panel

### Gain correction

Use this when the sensor is behind any optics (beam splitter, ND filter, window, fibre coupler, etc.).

- Click the **green status dot** → Gain Correction panel appears
- Enter the factor manually (e.g. `100` for a 1 % pickoff) or use the quick-select buttons (÷1000 … ×1000)
- All live readings, history, chart min/max, and statistics update instantly — the raw (pre-gain) value is shown next to the corrected reading

### Averaging

Type a number or use the stepper in the main panel.  
With N = 1 (default) every query is displayed immediately.  
With N = 30 and the internal 3 Hz poll rate, the display updates roughly once per 10 seconds with a 10-sample mean — useful for noisy or low-power signals.

### CSV logging

Tick **Log to file** — a file named `PM10_YYYY-MM-DD_HH-mm-ss.csv` appears on your Desktop.  
Each row: `ISO-8601 timestamp, gain-corrected watts (averaged)`.

---

## Protocol

The PM10 communicates over a CDC-class USB virtual COM port at **9600 baud, 8N1**.  
PowerPlanet uses the following SCPI commands:

| Command | Response | Notes |
|---|---|---|
| `*IDN?` | `Coherent, Inc - PowerMax USB - V1.6 - ...` | Used during connect to identify the device |
| `READ?` | `<power_W>,<status>,<counter>` | Polled at ~3 Hz; only the first CSV field is used |
| `CAL:ZERO:INIT` | — | Triggers an internal zero calibration |

Wavelength commands (`CONF:WAV`, `SENS:WAV?`) are accepted by the SCPI parser on V1.6 firmware but return no response and have no effect — wavelength is therefore maintained as a software-only label.

---

## Security note

PowerPlanet is **ad-hoc self-signed** (not notarized with Apple).  
On first launch macOS will show *"app can't be opened because it is from an unidentified developer."*

**Workaround:** right-click the app → **Open** → click **Open** in the dialog.  
You only need to do this once.

For organisations that require notarized software, building from source and signing with your own Apple Developer ID certificate is straightforward.

---

## Disclaimer

PowerPlanet is an **independent, unofficial** project.  
It is not affiliated with, endorsed by, or supported by Coherent Corp.  
*Coherent* and *PowerMax* are trademarks of Coherent Corp.  
This software communicates with the device over its standard serial interface using the open SCPI / IEEE 488.2 protocol.

---

## License

MIT — see [`LICENSE`](LICENSE)

---

*Made with ❤️ by Jupiter Electronics*
