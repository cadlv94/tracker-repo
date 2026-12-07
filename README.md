# Injectable Production Tracker

A single-page dashboard for PerfectionRx sterile injectable fill/finish — production
metrics, cost model, SKU pipeline, QA release pipeline, weekly report, and forecasting.
It reads the **Sterile Production Log** live from Google Sheets, in the viewer's browser,
so leadership sees the same numbers you see, refreshed automatically.

No build step and no server: it's plain HTML + JavaScript, meant to be hosted on
**GitHub Pages**.

---

## 1. Put it on GitHub Pages

1. Create a new repository and add these files (or push this folder to it).
2. In the repo: **Settings → Pages → Build and deployment → Source = "Deploy from a branch"**,
   branch `main`, folder `/ (root)`. Save.
3. After a minute your site is live at `https://<your-user>.github.io/<repo>/`.

> **GitHub Pages sites are public.** Anyone with the link can open the page and see the
> data. If that isn't acceptable for this data, host it somewhere access-controlled
> instead (see *Privacy* below).

## 2. Turn on the live feed

The page needs a URL it can read the log from. Publish the log as CSV:

1. Open the Sterile Production Log in Google Sheets.
2. **File → Share → Publish to web.**
3. Under **Link**, choose the log tab (e.g. *COMPOUNDING RECORD LOG*) and format
   **Comma-separated values (.csv)**. Click **Publish**.
4. Copy the URL (looks like
   `https://docs.google.com/spreadsheets/d/e/XXXX/pub?gid=0&single=true&output=csv`).
5. Paste it into **`js/config.js`** as `csvUrl`, commit, and push.

That's it — the page fetches that CSV on load, every couple of minutes, and when a
viewer clicks **↻ Refresh**. Leave `csvUrl` blank to run in **offline-snapshot mode**
using the data bundled in `js/snapshot.js`.

```js
// js/config.js
window.TRACKER_CONFIG = {
  csvUrl: "https://docs.google.com/spreadsheets/d/e/XXXX/pub?single=true&output=csv",
  refreshSeconds: 120,
};
```

## 3. Edit / preview locally (Node + VS Code)

Because everything is static, any static server works:

```bash
npm start        # runs: npx serve .   (or use the VS Code "Live Server" extension)
```

Then open the printed `http://localhost:...` URL. Edit files under `js/` in VS Code and
refresh the browser. No compile step.

---

## What each file does

| File | Purpose |
|------|---------|
| `index.html` | Page shell: header, tabs, styles. Loads the scripts below in order. |
| `js/config.js` | **The one file you normally edit** — the published-CSV URL and refresh cadence. |
| `js/data.js` | Data model: cost assumptions, aggregations (weekly/daily/SKU), yield, forecasting, persistence. |
| `js/snapshot.js` | Bundled offline snapshot of the log (`LOG_DATA`) used when the live feed is off/unreachable. |
| `js/live.js` | Fetches & parses the published CSV, drives the sync-status pill, handles downloads. |
| `js/charts.js` | Hand-rolled SVG charts (columns, lines, stacked, overlay, heatmap, sparkline). |
| `js/views1.js` | Dashboard + Batch Log tabs. |
| `js/views2.js` | Costs, SKU Pipeline, **Orderly - SP**, Targets & Forecast, Weekly Report tabs; app init. |
| `data/production-log-snapshot.csv` | A CSV copy of the log at bundle time, for reference. |

### Products & nomenclature

The tracker recognizes seven GLP-1 product lines: TZ + Glycine, TZ + B12, Sema + Glycine, Sema + B12, and the
two **B3/B5** families — **TZ + B3/B5** and **Sema + B3/B5** (Niacinamide + Dexpanthenol). The dual-GLP test formula **Sema/TZ + B3/B5** (Semaglutide + Tirzepatide +
Niacinamide + Dexpanthenol) is its own line; its fulfillment name is `SG/TIRZ TEST`.

It also tracks five **peptides** — BPC-157, MOTs-C, Semax (nasal), TB-500 and Epitalon — each as
its own line. Any formula the tracker doesn't recognize yet (e.g. NAD+) is shown as **Other**
rather than being counted under a GLP-1 line. On the dashboard, the product-line dropdown can
show all products, all GLP-1 lines, all peptides, or any single line; the stacked output chart
groups peptides and other into one "Peptides & other" series. Lots whose Total Count Released
says `DNR-MS` or `MS` are treated as method-suitability (validation) lots. Peptide API costs are
entered on the Costs tab ($/g); until then their unit costs leave out the API.
They flow through the dashboard, filters, charts, SKU pipeline, costs and reports like any
other line.

The header **Names: Lab / Fulfillment** toggle flips every product/SKU label between lab
nomenclature (formula + strength) and fulfillment nomenclature. Fulfillment SKUs are computed
as per-container totals — the per-mL strength of each active × the vial volume — e.g. Tirz
B3/B5 `10/5/10 mg/mL` in a 2 mL vial → `TZT/B(3)/B(5)20/10/20U`. The choice is remembered per
browser.

The **Orderly - SP** tab is a focused view of just the B3/B5 products, summarized by
fulfillment SKU: a lab↔fulfillment mapping table plus weekly production, daily production, and
expected-release heatmaps (blue = released, yellow = scheduled / expected).

To refresh the **offline snapshot** so it isn't stale, replace `data/production-log-snapshot.csv`
with a fresh export and regenerate `js/snapshot.js` from it (the `LOG_DATA` array is just
the parsed rows).

---

## Privacy

- The live feed requires **Publish to web**, which makes that sheet tab readable by anyone
  who has the CSV URL.
- **GitHub Pages is public hosting.** The page, the bundled snapshot, and the live feed are
  all reachable by anyone with the site link.
- If the data must stay internal: keep `csvUrl` blank (snapshot-only) and/or host the page
  behind your own auth (e.g. an internal server, Netlify/Vercel password protection, or a
  private intranet) instead of public GitHub Pages.
- The page only **reads** the sheet — it never writes back to Google.

## Notes

- Google caches the published CSV for a few minutes, so the live view can lag the sheet by
  up to ~5 min even after a manual refresh.
- If a viewer's browser can't reach the CSV, the page shows the bundled snapshot and says so.
- Per-viewer conveniences (last tab, cost-assumption edits) are stored in that viewer's
  browser only; they don't change the sheet or what other viewers see.
# tracker-repo
