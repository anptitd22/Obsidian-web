Batch Meets Real-Time

**Purpose:** Progressively clean and enrich data through quality tiers.

- **Bronze:** Raw ingestion, exactly as it landed. Immutable.
- **Silver:** Deduplicated, validated, conformed, joined.
- **Gold:** Aggregated, modeled, ready for BI and ML features.

**Why it works:** Each layer has one job, so failures are easy to isolate and reprocessing is cheap — you never re-pull from the source, you just rebuild downstream.

**Used in:** Databricks, Delta Lake, Azure Data Lake, most modern Lakehouses.
