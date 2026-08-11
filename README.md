# 🎤 Sound Meter

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
![No dependencies](https://img.shields.io/badge/dependencies-none-brightgreen)
![Single file](https://img.shields.io/badge/build-single%20HTML%20file-blue)

A lightweight, single-file, real-time sound level (dB) meter that runs entirely in your browser. No installation, no build step, no backend — just open the HTML file and start measuring.

Built on the Web Audio API, it captures live audio from any microphone (built-in or an external USB measurement mic such as the [miniDSP UMIK-1](https://www.minidsp.com/products/acoustic-measurement/umik-1)), computes an approximate decibel level, and displays it with a live chart, running min/max/average stats, and CSV export/recording.

> ⚠️ **Not a calibrated measurement instrument.** Readings are relative and depend on your microphone, drivers, and OS gain settings. Use the built-in calibration feature against a trusted reference meter if you need reasonably accurate absolute values.

<p align="center">
  <img src="screenshots/light.png" alt="Sound Meter — light theme" width="45%">
  &nbsp;&nbsp;
  <img src="screenshots/dark.png" alt="Sound Meter — dark theme" width="45%">
</p>

## Features

- **Real-time dB readout** with a color-coded level bar and rolling chart (RMS-based, smoothed to reduce jitter).
- **Selectable input device** — pick any connected microphone, including external USB measurement mics like the UMIK-1, instead of relying on the OS default.
- **Manual calibration** — enter a reference reading from a trusted SPL meter (or phone app) to compute and apply an offset.
- **Recording & CSV export** — log timestamped readings and download them as a `.csv` file for analysis in Excel, Numbers, Google Sheets, etc.
- **Live stats** — running min, max, and average dB while a session is active.
- **Light / dark theme** — toggle via the button in the header; your choice is remembered and the app also respects your OS preference on first load.
- **Zero dependencies** — a single `soundmeter.html` file, no frameworks, no build tooling, no network calls.

## Getting started

1. Download or clone this repository.
2. Open [`soundmeter.html`](soundmeter.html) directly in a modern browser (Chrome, Edge, or Firefox recommended).
3. Click **Start Mic** and grant microphone permission when prompted.
4. (Optional) Open the **Input device** dropdown to select an external mic such as a UMIK-1, then click **Refresh** if it doesn't appear immediately after connecting it.
5. (Optional) Click **Start Recording** to log readings, then **Save CSV** to export them.

No server or installation is required — it works fully offline once loaded.

## Calibration

The raw dB value computed from the microphone signal is arbitrary until calibrated:

1. Play a steady, continuous sound (e.g. pink noise or a consistent tone).
2. Measure it with a trusted reference SPL meter (a calibrated meter or a reasonably accurate phone app).
3. Enter that reading in the **Reference reading** field and click **Calibrate**.
4. The app computes and applies the offset needed to match your reference, saved in the **Calibration offset** field. You can also set this offset manually.

Calibration accuracy is limited by your microphone's frequency response and your reference meter's accuracy. For serious acoustic measurement work, an external calibrated mic (like the UMIK-1, which ships with an individual calibration file from miniDSP) will give far more consistent results than a laptop's built-in mic.

## Browser support

Requires a browser with support for the Web Audio API and `navigator.mediaDevices.getUserMedia` / `enumerateDevices` (all current versions of Chrome, Edge, Firefox, and Safari). Device labels are only populated after microphone permission has been granted, per browser privacy requirements.

## Privacy

All audio processing happens locally in your browser. No audio, recordings, or measurements are ever sent to a server — the app makes no network requests.

## Contributing

Issues and pull requests are welcome. Since this is a single self-contained HTML file, most changes only require editing [`soundmeter.html`](soundmeter.html) directly.

## License

MIT — see [LICENSE](LICENSE) for details.
