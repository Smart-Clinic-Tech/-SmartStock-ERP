# Requirements

V1 acceptance requirements:
- FR01: Create products with unique SKU, nonblank name, positive sale price and nonnegative reorder threshold.
- FR02: Receive positive integer quantities at positive decimal unit cost; update quantity and moving weighted average.
- FR03: Draft cash sale with positive quantities, aggregate repeated SKUs and validate available stock before finalization.
- FR04: Apply line percentage discount 0–100; warn and require confirmation for below-cost sales.
- FR05: Finalize once, retain historical prices/costs and update stock together; cancel draft without effects.
- FR06: Show current recorded stock, low-stock alerts and session sales/gross profit summaries.
- NFR01: Separate calculation logic from forms; use decimal and explicit rounding.
- NFR02: Clear validation messages; no silent changes.
- NFR03: V1 data is session-only; clearly warn on exit. Not production ready.
- NFR04: Document manual acceptance tests and known limitations.
