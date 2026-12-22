# tiny-crop

**What is it?**
A simple, browser-based tool to prepare PDF documents for LLMs. It works in two ways:

- **Keep selection:** extract only the areas you select and discard the rest of the page.
- **Remove selection:** black out the areas you select (e.g. names, ID numbers) and keep the rest of the page.

**Why use it?**
Standard PDF "redaction" (black bars) often leaves hidden text that Large Language Models (LLMs) can still read. Tiny-crop rasterizes the result, so hidden text layers, covered content and the original document's metadata are not carried over. The resulting PDF can then be used with any LLM (Gemini, Claude, ChatGPT, etc.).

**Important: always review the result.** In *keep* mode, everything visible inside a box is kept (names, ID numbers, dates, signatures). In *remove* mode, everything you don't cover is kept: any data you miss stays visible.

## Key features

- **True removal:** the output is an image, so text under black boxes or outside the kept areas does not exist in the final PDF.
- **Fixed output resolution:** crops are rendered at 200 dpi regardless of screen size or zoom, so small text stays legible.
- **Real page size:** each output page has the physical size of the crop in the original document.
- **No metadata:** the generated PDF has no producer, dates or other document metadata.
- **100% local:** no files are uploaded; everything runs in the browser, including when opened directly from disk.
- **Review step:** all generated pages are shown before downloading.
- 1, 2 or 3+ boxes per page (with 3+, draw as many as you need and move on with the "Next page" button), with undo; works with mouse, pen and touch screens; drag-and-drop or file picker.
- Password-protected or damaged PDFs are reported and skipped.

## How to use

1. Load your PDFs (drag them onto the page or click to select).
2. Choose the action (keep or remove) and the number of boxes per page (1, 2 or 3+).
3. Draw the boxes, or skip the page.
4. Review the result and download the PDF.

## Limitations

- Cropping is manual.
- The output is an image-only PDF (no selectable text).
- Interface available in Spanish and English.

## Libraries

- [PDF.js](https://github.com/mozilla/pdf.js) 5.7.284 (legacy build, bundled as classic scripts `pdf.min.js` / `pdf.worker.min.js`)
- [pdf-lib](https://github.com/Hopding/pdf-lib)
- [FileSaver.js](https://github.com/eligrey/FileSaver.js)

To rebuild the PDF.js bundles:

```bash
npm i pdfjs-dist@5.7.284 esbuild
npx esbuild node_modules/pdfjs-dist/legacy/build/pdf.mjs --bundle --minify --format=iife --global-name=pdfjsLib --legal-comments=inline --outfile=pdf.min.js
npx esbuild node_modules/pdfjs-dist/legacy/build/pdf.worker.mjs --bundle --minify --format=iife --legal-comments=inline --outfile=pdf.worker.min.js
```
