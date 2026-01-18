### 5.1 dim_date

**Purpose**

Provide a complete date dimension with incremental updates.

**Features**

- Anti‑join to avoid duplicates

- No future dates

- Year, Month, Quarter, Weekday

- Weekend flag

### 5.2 dim_ticker

**Purpose**

Static reference table for ticker metadata.

**Content**

- Ticker

- Company name

### 5.3 dim_trading_minutes

**Purpose**

Stable surrogate key for minute‑level timestamps.

**Features**

- Incremental updates

- Hour, minute, date

- trading_minute_id as surrogate key