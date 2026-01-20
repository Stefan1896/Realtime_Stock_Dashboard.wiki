## 2.1 Minute Ingestion (01_fetch_minute_stock_data)

**Purpose**

Fetch 1‑minute intraday stock data for selected tickers and load it into the Bronze Delta table.

**Key Features**

- **Multi‑ticker ingestion via yfinance**  
Efficiently retrieves intraday data for multiple tickers in a single run.

- **Flattening of multi‑index structures**  
Normalizes yfinance’s nested column format into a clean tabular schema

- **Idempotent MERGE on (ticker, Datetime)**  
Ensures each minute‑level observation is stored exactly once. Prevents duplicates and supports safe re‑runs without altering existing data

- **Stage‑aware ticker selection (Dev/Test/Prod)**  
Controls data volume and runtime by adjusting ticker lists and date ranges per environment.

**Output**

bronze_stock_minutes (Delta)

## 2.2 Daily Ingestion (02_fetch_daily_stock_data)

**Purpose**

Load daily historical stock data from 2011 onward, ensuring consistent adjustment factors across the entire time series.

**Key Features**

- **Stage‑based date range selection**  
Dynamically adjusts the historical window based on environment (Dev/Test/Prod) to optimize performance.

- **Flattening of multi‑index columns**  
Converts yfinance’s multi‑level column structure into a unified schema.

- **Full refresh (overwrite) ingestion**  
Rebuilds the entire daily dataset on each run. Required because Adjusted Close values depend on the full historical series — append‑only ingestion would produce inconsistent adjusted prices.

- **Consistent schema across tickers**  
Ensures uniform column structure for all symbols, simplifying downstream Silver transformations.

**Output**

bronze_stock_daily (Delta)