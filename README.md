# EMESRT L7/L8/L9 Tracker (Expanded)

This package is ready to deploy on **Netlify**. It includes:

- `index.html` UI (toggle categories, CSV export, notes/changelog panels)
- `netlify/functions/emesrt.js` API (JSON + CSV) with **fallback store** (works even if Netlify Blobs is not enabled)
- `netlify/functions/refresh.js` scheduled function (weekly cache build; also supports fallback)
- `netlify/functions/_shared/dataset.js` curated dataset with:
  - **Australia** (QLD QGN27, NSW MDG 2007, WA autonomous mining code)
  - **South Africa** (DMRE L9 Gazette)
  - **United States** (MSHA proximity detection final rule)
  - **Canada** (BC OHS Part 16)
  - **India** (DGMS circulars, CMR 2017)
  - **European Union** (Machinery Regulation 2023/1230; Use of Work Equipment Directive 2009/104/EC)
  - **Chile, Peru, Brazil, Colombia** (national mining safety rules)

A new column **`Vehicle scope`** is included (HEMM / LVs / HEMM + LVs / Underground transport) so users can distinguish applicability.

## Deploy

1. Create a Netlify site (connect the repo or drag-and-drop this folder).
2. Open the site root (`/index.html`).
3. (Optional) Visit `/.netlify/functions/refresh` once to warm the cache. Toggle **Use cached (scheduled)** in the UI as desired.

## API examples

- JSON: `/.netlify/functions/emesrt?cached=0&include_changelog=1`
- CSV:  `/.netlify/functions/emesrt?cached=0&format=csv`

## Notes

- The function uses an in-memory fallback if Blobs is not enabled; enable **Blobs** under Project → **Blobs** to persist the weekly cache and changelog.
- Column order is inferred from the first row; CSV includes a default header if there are no rows.
