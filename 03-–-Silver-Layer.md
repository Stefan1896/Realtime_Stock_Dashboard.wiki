### 3.1 silver_stock_daily

**Purpose**
Transform raw daily data into a clean, deduplicated, analytics‑ready table.

**Transformations**

- Convert Datetime to date

- Cast numeric fields

- Deduplicate (ticker, date)

- Add ingestion timestamp

**Output**

silver_stock_daily

### 3.2 silver_stock_minutes

**Purpose**

- Normalize intraday minute data.

**Transformations**

- Convert Datetime to timestamp

- Adjust timezone (UTC → CET)

- Deduplicate (ticker, timestamp)

- Add ingestion timestamp

**Output**

silver_stock_minutes