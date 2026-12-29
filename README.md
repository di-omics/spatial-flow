# SpatialFlow

[![ci](https://github.com/di-omics/spatial-flow/actions/workflows/ci.yml/badge.svg)](https://github.com/di-omics/spatial-flow/actions/workflows/ci.yml)

**A clickable demo of lab-operations software for spatial biology. Synthetic data only.**

SpatialFlow is a clickable demo of an operations platform for a lab that profiles
human tumor tissue at scale. It runs entirely on procedurally-generated synthetic
data: no real backend lab, no real specimens, no real images.

## What this demonstrates

A lab that profiles tumor tissue has to coordinate a long pipeline - accession and
QC each specimen, cut it into cores, arrange ~130 cores onto a tissue microarray
(TMA) with every patient deliberately spread across slides to minimize batch
effects, run 3 imaging assays on adjacent sections (multiplex immunofluorescence,
H&E, and imaging-based spatial transcriptomics), QC the images, and ingest
everything for ML. Today that coordination usually lives in spreadsheets.
SpatialFlow shows what it looks like when the software layer around that pipeline is
automated: a **Command Center** system-of-record with full specimen lineage, a
**TMA randomization planner** that spreads cores and scores the batch balance, and
an **Imaging QC** review screen that shows a verdict for every core and lets a
reviewer approve a batch in one click.

## Run it

```bash
npm install     # installs deps and generates the Prisma client
npm run seed    # creates the SQLite DB and fills it with synthetic data
npm run dev     # http://localhost:3000
```

Needs Node.js 20.19+, 22.13+ or 24+, the versions every package in the lockfile accepts. Zero external infrastructure - the data store is a local SQLite file.

## The 3 modules

1. **Command Center** - KPIs (patients profiled, QC pass rate, active batches,
   weekly throughput), a pipeline board, throughput/indication charts, and a
   filterable sample inventory. Click any specimen for full lineage
   (patient -> cores -> TMA position -> slides -> image files) with a decorative
   barcode and QR-style tag drawn from the specimen ID (not scannable).
2. **TMA Layout & Randomization** - pick a cohort, grid size, cores-per-patient and
   control cadence; the optimizer spreads each patient's cores across the array and
   inserts controls, then reports a **batch-balance score** (same-patient spread +
   indication evenness). Re-randomize for a new layout, Optimize to hill-climb the
   score live, and export `layout.json` + `picklist.csv`. On the 4 seeded arrays the
   optimizer reaches batch-balance scores of 81, 85, 84 and 85 out of 100
   (`npm run seed` prints them).
3. **Imaging QC** - pick an assay run to see a grid of procedurally-generated core
   thumbnails (toggle mIF marker channels), each with a PASS, FLAG or FAIL verdict.
   The seed script draws each verdict at random (about 80% pass, 12% flag, 8% fail)
   and generates focus, marker-completeness, saturation, tissue-loss and segmentation
   numbers to match it. No image is analyzed and no scoring rule runs. Filter to what
   needs review, open a core for its metrics and a manual override, and
   **Approve batch** to clear the review queue.

## Stack

Next.js 14 (App Router) - TypeScript - Tailwind CSS - Recharts - Prisma + SQLite.

The TMA randomization optimizer ([`src/lib/tma.ts`](src/lib/tma.ts)) runs in
TypeScript, so it executes live in the browser.

## Notes

- **All data is synthetic**, generated deterministically by
  [`prisma/seed.ts`](prisma/seed.ts). A "Demo data" badge is shown throughout.
- Placeholder tissue/marker images are procedurally-generated gradient tiles - no
  real histology.

## Data model

`Specimen -> Core -> CorePlacement (TMA) -> Slide -> ImageFile / QCResult`, with
`AssayRun` grouping slides. See [`prisma/schema.prisma`](prisma/schema.prisma).
