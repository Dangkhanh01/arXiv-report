# arXiv Project — Jupyter Book Report

This repository contains the Jupyter Book technical report for the **arXiv Knowledge Discovery and Entity Resolution Project** (HCMUS Introduction to Data Science).

The [published Jupyter Book](https://dangkhanh01.github.io/arXiv-report/) covers [Milestone 1 — Data Crawling](https://hcmus-cs-ta.github.io/lab-book/intro-ds/statement/crawling/) and [Milestone 2 — Hierarchical Parsing and Standardization](https://hcmus-cs-ta.github.io/lab-book/intro-ds/statement/parsing/). It generates figures and performance tables during compilation from the checked-in measurements. The [project code repository](https://github.com/Hireophant/arXivProject) contains the crawler, parser and Colab notebooks.

---

## 📖 Architecture & Table of Contents

The book includes a homepage, the two milestone reports and a references appendix.

1. **Homepage (`content/index.md`)**: Research context, 3-milestone pipeline diagram, and team responsibilities.
2. **Milestone 1 — Data Crawling**:
   - `01_overview.md`: Assigned scope (20,000 papers), target tables (`papers`, `references`).
   - `02_methodology.md`: OAI-PMH `arXivRaw`, selective `.tex`/`.bib` extraction, Semantic Scholar pagination, dual-backup.
   - `03_corpus_stats.ipynb`: **Dynamic notebook** computing success rates, size reduction bar charts, and reference distributions.
   - `04_performance.ipynb`: **Dynamic notebook** reporting wall clock time, RAM/Disk timelines, and Google Colab CPU footprints.
3. **Milestone 2 — Hierarchical Parsing & Standardization**:
   - Parsing and standardization chapters trace publication 2606.15734 from TeX inputs to shared elements across two versions.
   - The results notebook reports version coverage, export decisions, deduplication, storage and benchmarks. Its lookup accepts a dotted or hyphenated publication ID.
4. **Appendix & Academic References (`content/references.md`, `references.bib`)**:
   - Course statements, technical documentation and sources cited in the Milestone 2 chapters.

---

## 🚀 Quickstart: Local Setup & Build

### 1. Prerequisites
Use Python 3.11, as configured in the GitHub Pages workflow. Run these commands from the report repository root. The checked-in measurements in `book/data/` and `book/data_m2/` are sufficient to build the book.

### 2. Install Dependencies
```bash
# Optional: create a virtual environment
python -m venv .venv
# Windows (PowerShell): .\.venv\Scripts\Activate.ps1
# Linux/macOS: source .venv/bin/activate

python -m pip install -r requirements.txt
```

### 3. Build the Book Locally
Execute the Jupyter Book compiler:
```bash
jupyter-book build --all -W --keep-going book/
```
The compiled HTML site will be generated inside `book/_build/html/`.

### 4. Preview the Site
Open the main page in your default browser:
- **Windows (PowerShell)**:
  ```powershell
  Start-Process "book/_build/html/index.html"
  ```
- **macOS**
  ```bash
  open book/_build/html/index.html
  ```
- **Linux**
  ```bash
  xdg-open book/_build/html/index.html
  ```

---

## Rebuild Milestone 1 measurements

The [M1 aggregator](scripts/aggregate_data.py) reads archived runs under `member/account/Milestone1/` for all four team members and writes the crawl measurements to `book/data/`.

Before replacing output files, the script verifies **every selected report ZIP** against its adjacent `backup_receipt.json`: run ID, archive filename, byte count and SHA-256 must match. Missing or mismatched receipts stop ingestion, including an invalid earlier checkpoint. `run_metadata.json` records the verified report inputs. This verifies report transport integrity. Adjacent corpus ZIPs, when present, are verified separately using their corpus receipt entry and CRC. Neither check establishes semantic correctness.

Historical provenance records cover 201 report ZIPs across 107 runs. Retained run summaries record CPU-only flags. The final merged filesystem size remains unmeasured in the [M1 benchmark](book/data/benchmark.json). The retained `.tex` and `.bib` byte count covers source files only.

### 1. Ingest & Aggregate Multi-Member Corpus (20,000 Papers)
```bash
# Auto-detect input directory from workspace
python scripts/aggregate_data.py

# Or specify custom source and target paths:
python scripts/aggregate_data.py --source /path/to/input --target book/data

# Aggregate and immediately rebuild the book:
python scripts/aggregate_data.py --build
```

### 2. Standardized Aggregated Datasets in `book/data/`
The script generates the measurement files:
```text
book/data/
├── summary.json           # Crawl KPI rates, version counts, reference totals, denominators
├── benchmark.json         # Multi-run synthesis: 107 runs, median/total wall time, peak RAM
├── resource_samples.csv   # Thinned RAM/Disk timeline samples across runs
├── papers_unique.csv      # 20,000 deduplicated papers (member, account, arxiv_id, title)
├── papers_detail.csv      # Per-paper elapsed time, version status, reference status
├── versions.csv           # 27,608 unique version records (status, before/after bytes)
└── run_metadata.json      # Provenance metadata across all 107 processed runs
```

Aggregation also writes `references_agg.csv`, which is excluded from Git. The book uses per-paper citation counters for reference totals and distributions. The historical crawl snapshot shows **366,416 arXiv-keyed reference rows**. In the later READY handoff, DOI fallback and submission-date verification produced **368,418 rows**, an increase of **2,165** over the preceding handoff's **366,253** rows. [Handoff notes](https://github.com/Hireophant/arXivProject/blob/a28d41b4b7359e077a5800b1fc22292620332e17/docs/milestone3/KICH_BAN_HOP_TEAM_20261201.md)

### 3. Rebuild the Book
```bash
jupyter-book build --all -W --keep-going book/
```
The build executes the notebooks to calculate statistics and render interactive Plotly figures.

Run the report regression tests with the Python standard library.

```bash
python -m unittest discover -s tests -v
```

---

## Rebuild Milestone 2 measurements

The checked-in M2 measurements come from twelve full-corpus Colab CPU runs on 17–18 November 2026 using parser schema 21 and code revisions `d150eb6` and `2594da5`. That benchmark recorded **18,902 export-ready publications**. The later full replay recorded **18,899**. The READY handoff applied **293 verified metadata corrections to existing BibTeX rows across 201 publications** and preserved their citation keys. [M2 report](https://dangkhanh01.github.io/arXiv-report/content/milestone2/03_standardization.html#verified-metadata-updates-for-the-final-handoff)

To regenerate the checked-in measurements, use the existing M1 inventory and the twelve archived M2 runs.

```bash
python scripts/aggregate_m2.py --source ../input
jupyter-book build --all -W --keep-going book/
```

The aggregator streams each `member/account/Milestone2/dataset/snapshot/full/full.tar.gz` and checks its internal summary against the adjacent `m2_stats.json`. It reconciles per-paper outcomes with the export manifest, checks benchmark receipts, and matches the M1 publication and version keys. Account labels identify runs within their own milestone. Member assignment and publication ID connect the two inventories.

The resulting `book/data_m2/` snapshot contains one row per publication, one per version, node-kind counts, and one provenance and benchmark row per run. Join `versions.csv` to `papers.csv` on the string `arxiv_id` and join papers to `runs.csv` on `run_id`. Run one ingestion at a time.

In `runs.csv`, `parse_peak_ram_mb` is the peak process-tree RSS during parsing in MiB. `peak_ram_mb` uses the window recorded by `ram_sampling_scope`. For the November receipts the window is `parse`. With the updated runner and `--parquet`, `parse_and_export` covers parsing through Parquet export, and the receipt also reports the separate parse-only peak.

To measure the updated parser, pin the code revision and rerun the twelve full account partitions on Colab CPU with `--parquet`. Use a fresh output directory or `--force` to process all publications, since both revisions use schema 21 and can reuse completed output. The `--reprocess-papers` option is for checking selected publications. Keep the new receipts and archives together and update the snapshot descriptions and coverage figures when incorporating the new measurements.

## 🌐 Automated GitHub Pages Deployment

The repository includes a GitHub Actions workflow in `.github/workflows/deploy.yml`.

### One-Time Setup on GitHub:
1. Push this repository to GitHub (e.g. `https://github.com/<your-username>/arxiv-report`).
2. Go to repository **Settings** → **Pages**.
3. Under **Build and deployment**:
   - Source: Select **Deploy from a branch**.
   - Select **`gh-pages`** and **`/ (root)`** once the workflow has created the branch.
   - Click **Save**.
4. The workflow runs the repository tests and builds the book on pushes to `main` or `master`. When both steps pass, it publishes the generated HTML to `gh-pages`.

## QC and reproducibility

The versioned `config/assignments.json` is the report repository's assignment source
(including recorded month boundaries); it is independent of the code repository at
build time. Use `--assignments PATH` for a different experiment. Coverage is computed
from ID sets and nonempty title/date metadata, with missing, unexpected and
wrong-member counts recorded separately.

Ingestion rejects missing/malformed required entries, run identity mismatches,
invalid counters and selected reference-pool/count mismatches. Expected versions
are merged across checkpoints; absent versions remain explicitly missing. Reference
rows are selected from the same snapshot as their counters, never unioned across
retries. Observed citation rows come from actual stores; unknown counts stay null.

Outputs are built in a sibling staging directory and published as a directory
snapshot. Ordinary publication errors roll back to the previous snapshot. Run one
writer at a time and build the Book after ingestion; an interrupted directory swap
may leave `.data-previous` beside the target for recovery. The legacy
`scripts/sync_data.py` now delegates to this same ingestion path and requires the
member/account/Milestone1 input tree; it no longer extracts a single run or copies
partial pre-aggregated files over an existing report.

See [reviewQC.md](reviewQC.md) for the M1 audit, the coverage of the retained measurements, and the checks that require original archives or upstream records.
