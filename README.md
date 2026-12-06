# Local PDF Toolkit

A PDF toolkit that runs entirely in your web browser. Your documents are processed on your own device and are never uploaded to a server.

**Live demo:** `https://YOUR-USERNAME.github.io/local-pdf-toolkit/` (replace after enabling GitHub Pages, see below)

## Why

Most free online PDF tools upload your files to a third-party server. That is a problem for contracts, IDs, invoices and other personal documents. This project does the common tasks locally, so the files stay on your computer.

## Features

| Group | Tools |
|---|---|
| Merge | Merge, Alternate & Mix |
| Split | Split by page ranges, every page, in half, every N pages (ZIP output) |
| Pages | Organize (reorder, rotate, remove), Extract, Delete, Rotate, Crop, N-up |
| Edit & Sign | Place text, cover or redact areas, draw a signature, Watermark, Page Numbers, Bates Numbering, Header & Footer |
| Convert | PDF to JPG/PNG, PDF to Text, JPG/PNG/WebP to PDF |
| Optimize | Compress, Grayscale |
| Other | Edit Metadata, Remove Annotations |

## Limitations

These need server-side software and are not included:

- PDF to Word, Excel or PowerPoint, and Word to PDF
- HTML to PDF
- OCR for scanned documents
- Password protect and unlock (the PDF library has no encryption)

Other things to know:

- Compress (strong levels) and Grayscale rebuild each page as an image, so text in the result is no longer selectable.
- A cover box in Edit & Sign only hides content visually. Tick "Flatten" when saving to make covered text unrecoverable.
- Added text supports Latin characters only (built-in PDF font).
- Very large PDFs are limited by your browser's memory.

## Privacy

- There is no backend and the code contains no upload logic. Files are read with the browser's File API and processed in memory.
- The page loads its libraries and fonts from public CDNs (cdnjs, Google Fonts). Those servers see a request for the library, never your files.
- To remove even that, download the libraries into a `vendor/` folder and point the `<script>` tags in `index.html` at them. Then the tool works fully offline.

## Run locally

No build step.

```bash
git clone https://github.com/YOUR-USERNAME/local-pdf-toolkit.git
cd local-pdf-toolkit
python3 -m http.server 8000
# open http://localhost:8000
```

Opening `index.html` directly in a browser also works.

## Host on GitHub Pages

1. Push this repository to GitHub.
2. Open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. After a minute the site is live at `https://YOUR-USERNAME.github.io/REPO-NAME/`.

## Built with

- [pdf-lib](https://pdf-lib.js.org/) for creating and modifying PDFs
- [PDF.js](https://mozilla.github.io/pdf.js/) for rendering pages and extracting text
- [JSZip](https://stuk.github.io/jszip/) for ZIP output
- Plain HTML, CSS and JavaScript in a single file

Developed with AI assistance (Claude).

## Project structure

```
local-pdf-toolkit/
├── index.html     the whole app
├── README.md
├── LICENSE        MIT
├── .gitignore
└── .nojekyll      tells GitHub Pages to serve files as they are
```

## License

MIT. See [LICENSE](LICENSE). The libraries above have their own licenses.
