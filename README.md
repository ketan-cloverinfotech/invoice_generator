# Darshana Enterprises — Invoice Generator

A single-page, fully static invoice generator. No build step, no backend. Just open `index.html` in a browser, or host it on GitHub Pages.

## Features

- Pre-filled with Darshana Enterprises header, address, bank details and GST number — all editable in-place.
- Live editing: click any text on the invoice to change it (company name, address, customer block, bank details).
- Dynamic material rows: add/remove as many line items as you need.
- Auto-calculated columns: `Amount = Quantity × Rate`, subtotal, CGST, SGST, Royalty, Advance, Final Amount.
- "Total in Words" computed automatically using Indian numbering (Lakh / Crore).
- Settings panel for Bill No, Date, GST percentages, Advance and Royalty.
- Download as **Excel (.xlsx)** with proper layout, merged cells, borders, and live formulas.
- Download as **PDF** styled to match the on-screen invoice.
- Print-friendly: hit Print and the controls hide automatically.
- Works offline once loaded (libraries are cached by the browser).

## How to use

1. Open `index.html` in any modern browser (Chrome, Edge, Firefox, Safari).
2. Fill in the **Settings** at the top: Bill No, Date, GST %, Advance, Royalty.
3. Edit any text on the invoice by clicking on it (company name, customer "To" block, bank details, etc.).
4. Use **+ Add Material Row** at the bottom of the table to add line items.
   - For each row: Date, Vehicle No, Challan No, Description, Quantity + Unit, Rate.
   - Amount is computed automatically.
5. Click **⬇ Excel** to download an .xlsx file.
6. Click **⬇ PDF** to download a PDF file.
7. Click **🖨 Print** for a clean print preview.

## Deploy to GitHub Pages

1. Create a new GitHub repository (e.g. `invoice-generator`).
2. Push these files to the repo root:
   - `index.html`
   - `README.md`
   - `.nojekyll` (already included — prevents Jekyll from interfering)
3. On GitHub, go to **Settings → Pages**.
4. Under **Build and deployment** → **Source**, choose **Deploy from a branch**.
5. Select branch `main` (or `master`) and folder `/ (root)`. Click **Save**.
6. Wait ~1 minute. Your invoice generator will be available at
   `https://<your-username>.github.io/<repo-name>/`

### Quick commands

```bash
git init
git add .
git commit -m "Initial invoice generator"
git branch -M main
git remote add origin https://github.com/<your-username>/<repo-name>.git
git push -u origin main
```

Then enable Pages from the repository Settings as described above.

## Tech

- Plain HTML / CSS / JavaScript — no framework, no build tooling.
- [ExcelJS](https://github.com/exceljs/exceljs) (via CDN) for the .xlsx export.
- [FileSaver.js](https://github.com/eligrey/FileSaver.js) (via CDN) for downloads.
- [html2pdf.js](https://github.com/eKoopmans/html2pdf.js) (via CDN) for the .pdf export.

## Files

- `index.html` — the entire app (UI + logic).
- `.nojekyll` — tells GitHub Pages to skip Jekyll processing.
- `README.md` — this file.
- `sample_invoice.xlsx` — reference invoice format that the layout is based on.
