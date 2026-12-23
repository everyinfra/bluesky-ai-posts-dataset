# Bluesky AI & Creative Community Posts Dataset

> Public Bluesky social posts and engagement counts around AI tools, art, and technology — standardized to ZSTD Parquet.

[![Rows](https://img.shields.io/badge/rows-174,536-blue)](#dataset-files)
[![Format](https://img.shields.io/badge/format-Parquet%20%2B%20CSV-brightgreen)](#quick-start)
[![Updated](https://img.shields.io/badge/updated-2026-12-16-orange)](#dataset-files)

## Highlights

- **Ready-to-use ZSTD Parquet** (`174,536` total rows, `12.3 MB` compressed) — compact, columnar, instant analytics.
- **Instant GitHub preview**: inspect the first 1,000 rows directly in your browser at [`data/sample_1k.csv`](data/sample_1k.csv).
- **Schema & metadata**: full column definitions and row stats in [`data/schema.json`](data/schema.json).

## Dataset Files

Full Parquet files are attached to GitHub Release [`v2026.12`](https://github.com/everyinfra/bluesky-ai-posts-dataset/releases/tag/v2026.12):

| Dataset File (ZSTD Parquet) | Rows | Size | Direct Download |
| --- | --- | --- | --- |
| `bluesky_ai_posts.parquet` | 174,536 | 12.28 MB | [Download Parquet](https://github.com/everyinfra/bluesky-ai-posts-dataset/releases/downloa |

## Top 15 Breakdown by Disclosure

| Disclosure | Records |
| --- | --- |
| unknown | 174,536 |

## Quick Start

### DuckDB (query remote Parquet directly, zero manual download)

```python
import duckdb

url = "https://github.com/everyinfra/bluesky-ai-posts-dataset/releases/download/v2026.12/bluesky_ai_posts.parquet"
df = duckdb.sql(f"SELECT * FROM read_parquet('{url}') LIMIT 20").df()
print(df.head())
```

### Pandas / Polars (local sample or downloaded Parquet)

```python
import pandas as pd

# Preview sample included directly in this repo
sample = pd.read_csv("data/sample_1k.csv")

# Or load the full Parquet release file
# full = pd.read_parquet("bluesky_ai_posts.parquet")
```

## Schema Preview (`bluesky_ai_posts.parquet`)

| Column | Parquet Type |
| --- | --- |
| `source` | `VARCHAR` |
| `id` | `VARCHAR` |
| `record_kind` | `VARCHAR` |
| `disclosure` | `VARCHAR` |
| `likes` | `BIGINT` |
| `reactions` | `VARCHAR[]` |
| `text` | `VARCHAR` |

## Weekly Rolling Snapshots & Live API Extension

We refresh this repository on a recurring schedule via GitHub Actions. If your pipeline needs real-time or custom-filtered records beyond the static release, run `scripts/fetch_latest.py` with an [EveryInfra API key](https://everyinfra.com/?ref=g3-gh-bsky-c&utm_source=github&utm_medium=dataset&utm_campaign=bluesky-ai-posts-dataset) (Track live Bluesky, X, Threads, and Mastodon public posts across 156 platforms (1,595 APIs) with one API key.).


---

_Data provenance: cleaned, standardized to Parquet, sliced, and derived from public open datasets (including xiaoyangyyy/ai-content-reception (bluesky subset) and public platform feeds) and enriched with reproducible refresh tooling._
