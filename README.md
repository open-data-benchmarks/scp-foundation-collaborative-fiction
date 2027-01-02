> **Upstream Provenance & License Notice**: Original author: **C Ze**; original source: https://www.kaggle.com/datasets/czzzzzzz/joke-scps; original license: **CC BY-SA 3.0**. Processing by Open Data Benchmarks: converted source files into columnar ZSTD Parquet / UTF-8 CSV and added schema documentation. No ownership is claimed; the original upstream license governs all use and redistribution.

# SCP Collaborative Web Fiction & Satire Entries Corpus

> Structured archive of collaborative online speculative fiction entries, ratings, and tags — ZSTD Parquet.

[![Rows](https://img.shields.io/badge/rows-13,750-blue)](#dataset-files)
[![Format](https://img.shields.io/badge/format-Parquet%20%2B%20CSV-brightgreen)](#quick-start)
[![Updated](https://img.shields.io/badge/updated-2026-12-17-orange)](#dataset-files)

## Highlights

- **Ready-to-use ZSTD Parquet** (`13,750` total rows, `0.8 MB` compressed) — compact, columnar, instant analytics.
- **Instant GitHub preview**: inspect the first 1,000 rows directly in your browser at [`data/sample_1k.csv`](data/sample_1k.csv).
- **Schema & metadata**: full column definitions and row stats in [`data/schema.json`](data/schema.json).

## Dataset Files

Full Parquet files are attached to GitHub Release [`v2026.12`](https://github.com/open-data-benchmarks/scp-foundation-collaborative-fiction/releases/tag/v2026.12):

| Dataset File (ZSTD Parquet) | Rows | Size | Direct Download |
| --- | --- | --- | --- |
| `scpjokes.parquet` | 13,750 | 0.79 MB | [Download Parquet](https://github.com/open-data-benchmarks/scp-foundation-collaborative-fi |

## Dataset Tables & Compression Summary

| Parquet File | Rows | Size | Key Columns |
| --- | --- | --- | --- |
| `scpjokes.parquet` | 13,750 | 0.79 MB | code, title, text, image captions, rating |

## Quick Start

### DuckDB (query remote Parquet directly, zero manual download)

```python
import duckdb

url = "https://github.com/open-data-benchmarks/scp-foundation-collaborative-fiction/releases/download/v2026.12/scpjokes.parquet"
df = duckdb.sql(f"SELECT * FROM read_parquet('{url}') LIMIT 20").df()
print(df.head())
```

### Pandas / Polars (local sample or downloaded Parquet)

```python
import pandas as pd

# Preview sample included directly in this repo
sample = pd.read_csv("data/sample_1k.csv")

# Or load the full Parquet release file
# full = pd.read_parquet("scpjokes.parquet")
```

## Schema Preview (`scpjokes.parquet`)

| Column | Parquet Type |
| --- | --- |
| `code` | `VARCHAR` |
| `title` | `VARCHAR` |
| `text` | `VARCHAR` |
| `image captions` | `VARCHAR` |
| `rating` | `VARCHAR` |
| `state` | `VARCHAR` |
| `tags` | `VARCHAR` |
| `link` | `VARCHAR` |
| `column08` | `VARCHAR` |
| `column09` | `VARCHAR` |
| `column10` | `VARCHAR` |
| `column11` | `VARCHAR` |
| `column12` | `VARCHAR` |
| `column13` | `VARCHAR` |
| `column14` | `VARCHAR` |
| `column15` | `VARCHAR` |
| `column16` | `VARCHAR` |
| `column17` | `VARCHAR` |

## Reproducible Collection & Live Refresh

Historical files are provided as static ZSTD Parquet releases. For teams extending this schema with ongoing live collection, see `scripts/fetch_latest.py` (uses [EveryInfra](https://everyinfra.com/?ref=g3-gh-scpfict-d&utm_source=github&utm_medium=dataset&utm_campaign=scp-foundation-collaborative-fiction) for structured `reddit` endpoints; independent benchmarks at [BestDataAPI](https://bestdataapi.com/)).


---

_Data provenance: cleaned, standardized to Parquet, sliced, and derived from public open datasets (including public Kaggle dataset czzzzzzz/joke-scps and original public platform records) and enriched with reproducible refresh tooling._
