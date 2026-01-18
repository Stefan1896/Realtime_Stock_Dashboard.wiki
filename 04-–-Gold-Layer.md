### 4.1 gold_stock_daily_indicators

**Purpose**

Compute daily technical indicators.

**Indicators Included**

- SMA (10, 20, 50, 200)

- EMA (12, 26)

- MACD, Signal, Histogram

- RSI‑14

- Bollinger Bands

- Daily returns

- Rolling volatility

- Rolling high/low

**Output**

gold_stock_daily_indicators

### 4.2 gold_stock_minutes_indicators

**Purpose**

Compute intraday technical indicators.

**Indicators Included**
- EMA (3, 8, 21)

- EMA Cross Signal

- 1‑minute returns

- Volatility (5m, 15m, 30m)

- Rolling high/low

- VWAP (30m)

**Output**

gold_stock_minutes_indicators

### 4.3 gold_stock_daily_aggregated_from_minutes

**Purpose**

Aggregate minute‑level data into daily metrics.

**Metrics**

- Open/High/Low/Close (from minutes)

- Volume

- VWAP

- Intraday volatility

- Uptrend/downtrend minutes

- Intraday range

**Output**

gold_stock_daily_aggregated_from_minutes

### 4.4 gold_stock_trend_signals

**Purpose**

Generate daily trend signals for analytics.

**Signals**

- Trend direction (SMA cross)

- Momentum score

- Volatility regime

- Breakout signal

- Mean reversion signal

- Trend strength

**Output**

gold_stock_trend_signals