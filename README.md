# PicDoc

**PDF & image tools that stay on your laptop.**

PicDoc is a Windows- and Mac-friendly website with light and dark mode and its own logo (`logo.svg`) for everyday PDF and image jobs. Files are processed locally in the browser — nothing is uploaded to a server.

## Features (v0.2)

### PDF
- **Edit PDF text** — click text on a page and replace it. PicDoc detects the position, size, font style (serif / sans / mono, bold, italic) and samples the text colour from the page, then draws the replacement to match.
- **Merge PDFs** — combine multiple PDFs in any order.
- **Compress PDF** — balanced mode keeps selectable text; strong mode rebuilds pages as compressed images for the smallest size.
- **Split / extract pages** — e.g. `1-3, 5, 8-10`.
- **PDF to images** — every page as JPG/PNG in a ZIP.
- **Images to PDF** — A4, Letter, or fit-to-image pages.

### Images
- **Compress & enhance** — quality, max width, format conversion (JPG/PNG/WebP), brightness, contrast, saturation, sharpening, and a one-click enhance preset.
- **Batch compress** — many images at once, downloaded as a ZIP.

## Run it

Open `index.html` in Chrome, Edge, Safari or Firefox on Windows or Mac.

Or serve the folder:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

An internet connection is needed the first time to load the PDF libraries from CDN. Your files themselves are never uploaded.

## Known limitations

- PDF text editing works best on PDFs with selectable text. Scanned PDFs need OCR (planned).
- Exact embedded fonts cannot always be reused, so PicDoc matches the closest standard font family, weight, size and colour.
- Strong PDF compression rebuilds pages as images, so text is no longer selectable in that mode.

## Roadmap

- Desktop installer for Windows and Mac (Tauri)
- OCR for scanned PDFs
- Signatures, annotations and form filling
- Rotate / reorder / delete PDF pages visually
- AI image enhancement and background removal
- Offline support (PWA)

## Tech

Plain HTML/CSS/JavaScript with [pdf-lib](https://pdf-lib.js.org/), [PDF.js](https://mozilla.github.io/pdf.js/) and [JSZip](https://stuk.github.io/jszip/). No build step. Deployable as a static site (e.g. Vercel).
