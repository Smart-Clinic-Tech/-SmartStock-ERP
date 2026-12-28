# Business Rules — SmartStock ERP

Status: Draft, discussed 2026-12-28. Not implemented or tested. Costing policy remains proposed pending review.

## Inventory
- BR-001: Each product has a recorded stock balance.
- BR-002: Completing a purchase increases stock.
- BR-003: Completing a sale decreases stock.
- BR-004: Users can view the current recorded stock balance; physical stock may differ.
- BR-005: Sales cannot exceed available stock.
- BR-006: Stock must not become negative.

## Sales
- BR-007: Validate all invoice quantities before finalizing, including aggregate quantities of repeated products.
- BR-008: Report available quantity when stock is insufficient.
- BR-009: Change requested quantities only with operator approval.
- BR-010: Update stock on invoice finalization, not while drafting; all effects should succeed together or leave state unchanged.
- BR-011: Canceling a draft invoice does not affect stock.

## Costing (proposed moving weighted average)
- BR-012: Maintain current inventory cost.
- BR-013: Recalculate average cost when a purchase is finalized.
- BR-014: Use the current average cost to determine cost of goods sold.
- BR-015: Preserve historical unit cost and sale price on finalized invoice lines.

## Returns
- BR-016: Link returns to the original invoice and relevant lines.
- BR-017: Preserve the original finalized invoice; record returns separately.
- BR-018: Refund based on the original effective price paid, including applicable discounts.
- BR-019: Return saleable goods to saleable inventory; damaged goods require a separate policy.
- BR-020: Reverse cost of goods sold using the original recorded sale cost.

## Open questions
Cumulative return quantity limits, damaged returns, refund rounding, payment methods, stock reconciliation, and inventory valuation after returns. These require further analysis before implementation.
