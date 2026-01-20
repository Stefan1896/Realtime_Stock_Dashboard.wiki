### Overview

Microsoft Fabric is a rapidly evolving platform, and certain features are still limited or not yet supported.
This project required several engineering workarounds to ensure a stable Dev → Test → Prod workflow, especially around:

- stage‑specific parameters in notebooks

- semantic model data source rules


This page documents the most important workarounds implemented in the project.

### 1. Stage‑Specific Parameters in Notebooks

**Problem**

Fabric Deployment Pipelines currently do not support overriding notebook parameters during promotion.

This means:

- You cannot pass different values for Dev, Test, and Prod

- You cannot use deployment rules to change notebook inputs

- You cannot dynamically adjust tickers, date ranges, or Lakehouse paths per stage

**Impact**

Without a workaround, all environments would run with the same configuration, which breaks environment‑specific logic like loading subset of data in dev and test

**Workaround Implemented**

A JSON configuration file stored in the Lakehouse:

- Files/Data Pipeline Parameters.json

- Each environment contains this file, saved in a lakehouse named according to the stage.

- Each stage then has the following notebook with the according lakehouse as data source:

```python
config_path = "Files/Data Pipeline Parameters.json"
raw_lines = spark.read.text(config_path).collect()
raw_json = "\n".join([row['value'] for row in raw_lines])
config = json.loads(raw_json)
```


This enables:

- stage‑specific tickers

- stage‑specific date ranges

- stage‑specific Lakehouse connections

**Why this works**

Deployment Pipelines do not overwrite files inside the Lakehouse unless explicitly configured.
So each environment keeps its own parameter file.

This effectively simulates:

✔ environment variables
✔ parameter injection
✔ configuration‑as‑data

### 2. Semantic Model Data Source Rules

**Problem**

Deployment Pipelines only allow data source rules for semantic models that originate from an SQL Endpoint.

But Direct Lake models created from a Lakehouse:

- do not expose a data source

- cannot be parameterized

- cannot be modified via deployment rules

Workaround
The semantic model was designed to:

use Lakehouse shortcuts

rely on consistent table names across environments

avoid environment‑specific data source bindings

This ensures the model works identically in all stages without requiring deployment rules.


### 3. Incremental Dimension Tables

**Problem**

Fabric does not provide built‑in surrogate key generation or dimension management.

**Workaround**

Custom logic was implemented:

* anti‑join for dim_date

* row_number() for dim_trading_minutes

* manual overwrite for dim_ticker

This ensures stable, reproducible dimension tables.