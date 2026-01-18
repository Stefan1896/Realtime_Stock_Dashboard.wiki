**Purpose**

Support Dev → Test → Prod promotion.

**Mechanism**

- JSON parameter file stored in Lakehouse

- Notebook reads parameters via "Read Deployment Parameters"

- Stage‑specific logic for:

   * Ticker selection
   * Date ranges
   * Lakehouse connections

**Deployment Pipeline**

- Compare notebooks

- Promote changes

- Validate differences

- Deploy to next stage