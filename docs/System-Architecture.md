# Architecture

V1 single solution: SmartStock.WinForms (forms and presentation), SmartStock.Core (domain entities, calculation and validation services), optional manual test harness. Keep dependencies UI -> Core; Core does not reference WinForms. In-memory collections hold state; a single application operation validates and stages all changes before applying them. No claim of crash-safe atomicity. V2 introduces persistence interfaces and SQL transactions after relevant courses. Avoid unnecessary frameworks and patterns.
