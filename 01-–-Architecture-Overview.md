### Lakehouse Architecture

The solution follows a classic Bronze → Silver → Gold Lakehouse pattern:

- Bronze Layer  
Raw ingestion from external sources (yfinance).
Schema‑flexible, idempotent via MERGE for minute-level stock data and full‑overwrite ingestion for daily stock data to ensure consistent adjusted Close values across the entire historical time series.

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

### High‑Level Flow

```mermaid
flowchart TD

    subgraph Bronze
        B1[bronze_stock_daily]
        B2[bronze_stock_minutes]
    end

    subgraph Silver
        S1[silver_stock_daily]
        S2[silver_stock_minutes]
    end

    subgraph Gold
        G1[gold_stock_daily_indicators]
        G2[gold_stock_minutes_indicators]
        G3[gold_stock_daily_aggregated_from_minutes]
        G4[gold_stock_trend_signals]
    end

    subgraph Dimensions
        D1[dim_date]
        D2[dim_ticker]
        D3[dim_trading_minutes]
    end

    B1 --> S1
    B2 --> S2

    S1 --> G1
    S2 --> G2
    S2 --> G3

    G1 --> G4

    G2 --> D3
    G1 --> D1
    G1 --> D2
