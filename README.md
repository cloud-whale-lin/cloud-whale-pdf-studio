# Cloud Whale PDF Studio

**All the PDF tools you need, in one place. Edit, split, merge, compress, convert your documents.**

Cloud Whale PDF Studio is a lightweight, browser-based collection of PDF utilities. Open the site, choose a tool, and work with your documents without installing a desktop application or sending the PDF to an application server.

## Features

| Tool | What it does |
| --- | --- |
| **Edit PDF** | Select text regions, visually replace or cover text, drag text regions, and export the edited PDF. |
| **Split PDF** | Split a PDF into separate documents. |
| **Merge PDF** | Combine PDF documents. |
| **Compress PDF** | Choose Lossless, Balanced, or Maximum compression. |
| **PDF to Images** | Convert PDF pages to images. |
| **Watermark PDF** | Add a watermark to a PDF. |
| **Stamp PDF** | Upload a PNG/JPEG stamp, position it on the preview, adjust size/opacity, and apply it to all pages of one or more PDFs. Multiple outputs download as a ZIP. |
| **Page Numbers** | Add page numbering to PDF documents. |

## Try it

Once GitHub Pages is enabled, open your published site in a modern browser.

To run locally, download `index.html` and open it in Chrome or another modern browser. An internet connection is needed to load the JavaScript libraries from their CDNs.

## Deploy with GitHub Pages

1. Create a GitHub repository, for example `cloud-whale-pdf-studio`.
2. Place the latest stable application in the repository root **as `index.html`**. Add this `README.md` and retain the original project's `LICENSE` and required attribution.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Select **main** and **/(root)**, then **Save**.
6. After deployment, visit `https://YOUR-USERNAME.github.io/cloud-whale-pdf-studio/` (replace the username and repository name as needed).

No build step or application server is required for this single-file site.

## How it works

The application uses:

- [PDF.js](https://mozilla.github.io/pdf.js/) 3.11.174 for PDF rendering and text extraction.
- [pdf-lib](https://pdf-lib.js.org/) 1.17.1 for PDF creation and modification.
- [JSZip](https://stuk.github.io/jszip/) 3.10.1 for ZIP exports.

PDF processing is designed to run in your browser. The application loads its JavaScript dependencies over the network, so review your browser/network environment before working with sensitive documents.

## Important limitations

- **Edit PDF is an overlay-style editor**, not a full structural PDF text editor. Covered or replaced text may still exist in the underlying PDF. **Do not use it to redact confidential information.**
- Vector text export may not reproduce embedded fonts exactly; some non-Latin characters and complex layouts may not export as expected.
- **Balanced** and **Maximum** compression rasterize pages, which can remove searchable/selectable text, links, forms, and other interactive content. Verify small print and barcodes after compression.
- Stamp placement is relative to page dimensions and is applied to all pages; verify placement on PDFs with mixed page sizes or orientations.
- Password protection and unlocking are **not** included.
- Test exported documents before using them in operational or legal workflows.

## Privacy

The tool is designed for client-side document processing; it does not require an account or an application backend for PDF uploads. JavaScript dependencies are fetched from third-party CDNs. Hosting and browser providers may collect ordinary website access metadata.

## License and acknowledgments

This project builds on an existing open-source PDF utility. **Keep the upstream `LICENSE` file and required copyright notices in the repository.** Check the upstream license before redistributing or changing licensing terms. The PDF.js, pdf-lib, and JSZip libraries are third-party projects governed by their own licenses.

## Development status

The current stable tested version is **V11**, including the Stamp PDF preview and single-/multi-file export fixes. Feature compatibility and visual output should be verified in the target browser.
