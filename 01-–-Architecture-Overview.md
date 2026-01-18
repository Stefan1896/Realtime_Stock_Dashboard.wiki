Lakehouse Architecture

The solution follows a classic Bronze → Silver → Gold Lakehouse pattern:

- Bronze Layer  
Raw ingestion from external sources (yfinance).
Append‑only, schema‑flexible, idempotent via MERGE.

- Silver Layer  
Cleaned, standardized, deduplicated data.
Schema normalization and timestamp alignment.

- Gold Layer  
Analytics‑ready features, indicators, trend signals, and aggregations.
Optimized for Power BI Direct Lake.

- Dimensions  
Slowly growing, stable reference tables (date, ticker, trading minutes).

- Data Quality  
Automated checks across all layers.

- Dashboard  
Direct Lake semantic model powering near real‑time visuals.