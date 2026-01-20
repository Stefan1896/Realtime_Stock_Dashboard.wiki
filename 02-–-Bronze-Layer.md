### 2.1 Minute Ingestion (01_fetch_minute_stock_data)

**Purpose**

Fetch 1‑minute intraday stock data for selected tickers and load it into the Bronze Delta table.

**Key Features**

- Multi‑ticker ingestion via yfinance  
Efficiently retrieves intraday data for multiple tickers in a single run.

- Flattening of multi‑index structures  
Normalizes yfinance’s nested column format into a clean tabular schema

- Idempotent MERGE on (ticker, Datetime)  
Ensures each minute‑level observation is stored exactly once. Prevents duplicates and supports safe re‑runs without altering existing data

- Stage‑aware ticker selection (Dev/Test/Prod)  
Controls data volume and runtime by adjusting ticker lists and date ranges per environment.

**Output**

bronze_stock_minutes (Delta)

### 2.2 Daily Ingestion (02_fetch_daily_stock_data)

**Purpose**

Load daily historical stock data from 2011 onward.

**Key Features**

- Stage‑based date range selection

- Flattening of multi‑index columns

- Full refresh (overwrite) for stable daily data

- Consistent schema across tickers

**Output**

bronze_stock_daily (Delta)