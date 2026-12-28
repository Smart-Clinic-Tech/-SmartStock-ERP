# Sale finalization
```mermaid
flowchart TD
 A[Draft sale] --> B[Validate lines and aggregate stock demand]
 B --> C{Valid?}
 C -- No --> D[Show errors; no changes]
 C -- Yes --> E[Calculate net and historical COGS]
 E --> F{Below cost?}
 F -- Yes --> G{Operator confirms?}
 G -- No --> A
 G -- Yes --> H[Stage invoice and stock changes]
 F -- No --> H
 H --> I[Apply once in memory]
 I --> J[Refresh inventory and reports]
```
V1 single operator only. Durable transaction guarantees deferred to SQL integration.
