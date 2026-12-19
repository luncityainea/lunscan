# LunScan

**LunScan** is a privacy-first, offline-capable universal file converter that runs entirely in your browser. It’s styled like a tactile desktop scanner/printer (model LS-01): drop files into the paper tray, pick an output format, and “scan” them into converted prints — with no uploads, no servers, and no accounts.

## Highlights

- **100% local conversion** — files never leave your device. Close the tab and everything is gone.
- **Offline-ready PWA** — installable and works without a connection after the first load (service worker caches the app shell; conversion libraries are cached opportunistically).
- **Hardware-inspired UI** — LCD status display, LED indicators, analog progress meter, mechanical toggle switches, and synthesized Web Audio sound effects (muteable).
- **Desk surfaces** — Warm Oak, Cutting Mat, or Dark Slate.

## Supported conversions

| Input | Output |
|---|---|
| Images (PNG, JPG/JPEG, WEBP, BMP, ICO, GIF/AVIF input) | PNG, JPEG, WEBP, BMP, ICO, PDF |
| Images + OCR (optional) | DOCX, TXT |
| PDF | DOCX, TXT, PNG, JPEG, WEBP, BMP, ICO |
| DOCX | PDF, TXT |
| TXT | PDF, DOCX |
| Markdown (MD) | PDF, DOCX, TXT |
| JSON | CSV |
| CSV | JSON |

**Extras**
- **Merge/Collate PDF** — combine multiple images and/or PDFs into a single PDF.
- **B&W Photocopy** filter for image/PDF output.
- **Quality & scale controls** (JPEG/WEBP quality, 1× / 0.5× image scale).
- **Page options** — A4 / Letter, Portrait / Landscape.
- **OCR scan** (Tesseract.js) to extract text from images into DOCX/TXT.
- **Bundle all outputs** as a ZIP.

> Available output presets light up based on the files you load. Some conversions depend on in-browser libraries loaded from CDN on first use.

## How it works

LunScan is a static web app (no backend). Conversions are performed in-tab using browser APIs and client-side libraries:

- **Canvas API** — image decoding/encoding, scaling, B&W filter, BMP/ICO generation
- **[pdf-lib](https://pdf-lib.js.org/)** — PDF creation/merging
- **[pdf.js](https://mozilla.github.io/pdf.js/)** — PDF parsing/rendering
- **[mammoth](https://github.com/mwilliamson/mammoth.js)** — DOCX to HTML/text
- **[html2pdf.js](https://github.com/eKoopmans/html2pdf.js)** — styled HTML to PDF
- **[docx](https://docx.js.org/)** — DOCX generation
- **[Tesseract.js](https://tesseract.projectnaptha.com/)** — OCR
- **[JSZip](https://stuk.github.io/jszip/)** + **[FileSaver.js](https://github.com/eligrey/FileSaver.js/)** — ZIP bundling and downloads

Sound effects are synthesized at runtime with the **Web Audio API** (no audio files).

## Run locally

Because LunScan is a static site, you can serve it with any static file server. A local server is recommended (service workers don’t run from `file://`).

```bash
# from the project root
python -m http.server 8080
# then open http://localhost:8080
```

Or with any other static server (e.g. `npx serve .`).

## Project structure

```text
.
├── index.html          # App UI (hardware chassis markup)
├── style.css           # Skeuomorphic styling
├── manifest.json       # PWA manifest
├── sw.js               # Service worker (offline app shell)
├── icons/
│   └── icon.svg
└── js/
    ├── app.js          # UI state, tray I/O, conversion routing
    ├── soundEngine.js  # Synthesized mechanical sounds (Web Audio)
    └── converters/
        ├── imageConverter.js  # Image conversions + filters
        ├── docConverter.js    # PDF/DOCX/TXT/MD/OCR conversions
        └── dataConverter.js   # JSON <-> CSV
```

## Privacy

LunScan is designed around a simple rule: **your documents stay yours**. All processing happens locally in your browser. The app does not upload files to a server. (Note: on a first load, conversion libraries may be fetched from their CDNs; after that, the service worker can serve cached assets offline.)

## Deploy

The repo includes Firebase Hosting config (`firebase.json`). To deploy your own instance:

```bash
firebase deploy
```

## License

No license file is included in this repository yet. Add a license if you plan to share or accept contributions.
