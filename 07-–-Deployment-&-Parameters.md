**Purpose**

Enable Dev → Test → Prod promotion while ensuring each environment uses the correct configuration (tickers, date ranges, Lakehouse connections). Because Fabric notebooks do not currently support parameterization of notebooks through Deployment Pipelines, a lightweight workaround is used to inject environment‑specific settings.

<hr style="border:0; border-top:1px dotted #ccc; width:10%; margin:auto;">



### Mechanism

**1. Environment‑Specific Lakehouses**

Each stage has its own Lakehouse:

- **DEV**

- **TEST**

- **PROD**

These Lakehouses are not promoted between stages. Each one contains its own configuration file.

**2. JSON Parameter File Inside Each Lakehouse**

Every Lakehouse stores a small JSON file:

{
  "environment": {
    "Stage": "DEV"
  }
}

Only the Stage value differs between environments. This file acts as the source of truth for the notebook to determine where it is running.

**3. Notebook Reads the JSON File at Runtime**

At the top of each notebook:

- The JSON file is loaded from the current Lakehouse

- The Stage value is extracted

- The notebook adjusts its behavior accordingly

**4. Stage‑Specific Logic Inside the Notebook**

Based on the stage value, the notebook applies:

- Ticker selection

   - DEV → small subset

   - TEST → full list

   - PROD → full list

- Date ranges

   - DEV → short history

   - TEST → medium history

   - PROD → full history

- Lakehouse connections

   - Each stage writes to its own Lakehouse

   - No cross‑environment dependencies

This keeps development fast, testing representative, and production complete.

**Deployment Pipeline**

The Deployment Pipeline promotes:

- Notebooks

- Dataflows

- Semantic model

- Gold tables

It does not promote the JSON parameter file or the Lakehouse itself. Each environment keeps its own configuration file so that parameters remain local and safe.