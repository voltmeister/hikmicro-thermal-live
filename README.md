# Thermal Live for HIKMICRO

**English** · [Deutsch](README.de.md)

**Live view, snapshots, video recording and time-lapse** from HIKMICRO thermal cameras via USB – in the browser, on macOS, Windows and Linux. The Windows-only HIKMICRO streaming software is not needed. It is a single HTML file: no installation, no server, no account. The camera image never leaves your computer.

**[▶ Open the app](https://voltmeister.github.io/hikmicro-thermal-live/)** · or [download the HTML file](https://github.com/voltmeister/hikmicro-thermal-live/releases/latest) and open it locally

![Screenshot](docs/screenshot-en.png)

> **Unofficial tool – not affiliated with HIKMICRO.**

## Tested with

**HIKMICRO B10** (firmware V5.5.62) on macOS with Chrome.

Other HIKMICRO handheld cameras with *USB Cast Screen* (e.g. **B20**) appear as a standard USB camera (UVC) as well and should work, but are untested. If the image looks scrambled or wrong, try switching *Block correction* off – and please report your model as an issue.

## Getting started

1. Connect the camera via USB.
2. On the camera, choose **USB Cast Screen** as USB mode (on older firmware: *More Settings → USB Cast Screen*).
3. Open the app and click **Start camera**, allow camera access.

Via `https://` (e.g. the link above) the browser remembers the permission and the camera starts automatically next time. Choosing a save folder and installing as an app only work in Chrome/Edge.

| Browser | Status |
|---|---|
| Chrome, Edge (desktop) | ✅ tested with Chrome; recording as MP4 |
| Safari, Firefox | should work, untested (Firefox records WebM; no save folder) |

## Features

- **Live image** with *block correction*: the B10 sends its portrait display in shuffled 16×16 blocks at 320 × 240 – the tool puts them back in order.
- **Snapshot** (PNG), **video recording** (MP4 or WebM), **interval shots and time-lapse video**.
- **Overlay** below the image: date, time and a note (two lines) – included in snapshots, videos and time-lapse.
- **Image view**: hides all controls, e.g. for screen recordings or presentations.
- Rotate, mirror, smoothing, **save folder** (files go there directly instead of the downloads folder).
- Finds the HIKMICRO camera automatically (USB ID `2bdf`), even if the computer has a built-in camera; reconnects after the cable was unplugged.
- **German and English**, light/dark mode.
- Keyboard: `S` snapshot, `Space` record, `F` fullscreen, `B` image view, `Esc` back.

## Good to know

- Via USB the camera only transmits **its display as compressed video** – with all overlays, but **without temperature data**. For analysis use the photos saved on the camera, e.g. with the [Thermal Analyzer for HIKMICRO](https://github.com/voltmeister/hikmicro-thermal-analyzer).
- The image is less sharp than on the camera display because of the compression (MJPEG). Faint lines at the block borders come from the camera's compression and cannot be removed completely.
- **Use the live image in other apps** (Zoom, Teams …): capture the browser window in [OBS Studio](https://obsproject.com) (window capture, ideally in *image view*) and start OBS's virtual camera.
- Why QuickTime and other apps show no image: they usually request 640 × 480, where the camera delivers only an empty (green) image. It only works at 320 × 240 – the tool requests exactly that.

## Data and privacy

The camera image is processed only locally in the browser and is not transmitted anywhere. The tool loads no external content, sets no cookies and uses no tracking. Only settings are stored in the browser (`localStorage`, key `hmlive.settings`).

## Development

Everything is in [`index.html`](index.html) (HTML, CSS, JavaScript, no build step, no dependencies). [`manifest.webmanifest`](manifest.webmanifest), [`sw.js`](sw.js) and [`icons/`](icons) make it an installable, offline-capable app when served via https.

Block correction in brief: the camera delivers a 240 × 320 portrait image as a 320 × 240 frame. The 300 blocks of 16 × 16 pixels arrive in reading order of the portrait image (15 per row) but are laid out with 20 per row. The tool reads the frame pixel by pixel from a canvas and copies each block back to its place.

Bug reports and pull requests are welcome – please state camera model and firmware version.

## See also

- [Thermal Analyzer for HIKMICRO](https://github.com/voltmeister/hikmicro-thermal-analyzer) – analyze the camera's radiometric photos: temperature per pixel, measurements, reports.

## License

[MIT](LICENSE) © 2026 Daniel Ettenhuber ([voltmeister.de](https://voltmeister.de/))

“HIKMICRO” is a trademark of its respective owner. This project is not affiliated with or endorsed by HIKMICRO.
