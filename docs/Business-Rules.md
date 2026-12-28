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

## Return validation
- BR-021: Cumulative finalized returned quantity must not exceed original sold quantity per invoice line.
- BR-022: Return quantity must be positive.
- BR-023: Include all prior finalized returns when validating remaining returnable quantity.
- BR-024: Rejected returns have no inventory or financial effects.

## Payments
- BR-025: Preserve the original invoice total.
- BR-026: Record each payment independently, linked to its invoice.
- BR-027: Record payment date and amount.
- BR-028: Total payments equal the sum of finalized payments.
- BR-029: Calculate outstanding balance from net sales and net payments (payments less finalized refunds).
- BR-030: Payment amounts must be positive.

## Settlement (proposed policy)
- BR-031: Net sales equal original invoice total minus finalized return amounts.
- BR-032: Apply returns against outstanding invoice debt first.
- BR-033: If net payments exceed net sales, the difference is refundable.
- BR-034: Record refunds independently and link them to the invoice.
- BR-035: Include prior finalized refunds to prevent duplicate refunds.
- BR-036: Preserve original finalized transaction records.

### Acceptance examples
- Invoice 10,000; payments 7,500; returns 4,000; no prior refunds: net sales 6,000; debt 0; refundable 1,500.
- Invoice 20,000; payments 12,000; returns 5,000; no prior refunds: net sales 15,000; debt 3,000; refundable 0.

### Remaining decisions
The cumulative return limit and basic settlement policy are now drafted. Confirm damaged goods, discount allocation and rounding, payment methods, overpayment handling, stock reconciliation, and inventory valuation after returns before implementation. These rules are not implemented or tested in C#.
