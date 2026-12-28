# Business Rules — SmartStock ERP

Status: Draft, discussed 2026-12-28. Not implemented or tested. Moving weighted average is adopted as a design policy; detailed valuation and rounding remain open.

## Inventory
- BR-001: Each product has a recorded stock balance.
- BR-002: Finalizing a goods receipt increases stock.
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

## Costing (moving weighted average)
- BR-012: Maintain current inventory cost.
- BR-013: Recalculate average cost when a goods receipt is finalized.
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

## Purchasing and goods receipts
- BR-037: Creating a purchase order does not increase stock.
- BR-038: Finalizing a goods receipt increases stock by the actual received quantity only.
- BR-039: Each receipt references its original purchase order and relevant lines.
- BR-040: Cumulative finalized receipts cannot exceed ordered quantity per line.
- BR-041: Receipt quantities must be positive.
- BR-042: Derive pending, partially received and fully received status from finalized quantities.
- BR-043: Rejected receipts have no inventory effects.

## Inventory costing details
- BR-044: Recalculate moving weighted average cost on finalized receipt.
- BR-045: Include only actually received quantities and their acquisition cost.
- BR-046: Weight costs by quantities; guard against zero denominator.
- BR-047: Use decimal for monetary calculations; define rounding separately.
- BR-048: Do not change historical sale costs when average cost changes.

Example: 50 units at 1,000 plus receipt of 50 at 1,200 yields 100 units valued at 110,000 and average cost 1,100.

Scope note: These are adopted design requirements, not implemented features. Purchase orders, credit sales and returns may be staged after the initial Course 14 core. Detailed accounting, tax, concurrency, damaged goods and rounding policies remain open.

## Pricing and controls
- BR-049: V1 supports line percentage discounts from 0 to 100 inclusive; fixed and invoice-level discounts deferred.
- BR-050: Calculate line net amount from quantity, historical unit price and discount.
- BR-051: Calculate gross profit from net sales less historical COGS.
- BR-052: Below-cost sale requires explicit confirmation; authorization deferred.
- BR-053: Preserve finalized line discount and net amount.
- BR-054: Use a single configured currency; V1 assumes two decimal places and midpoint rounding away from zero for monetary line totals.
- BR-055: Retain inventory value and quantity; derive average without prematurely rounding unit cost. On final depletion allocate remaining inventory value to COGS.
- BR-056: Low-stock alert when recorded quantity is at or below reorder threshold.
- BR-057: Finalized sales cannot be finalized again.
- BR-058: V1 is session-only and must warn before exit.

Scope precedence: Project-Scope.md defines staged delivery; advanced rules are target design, not V1 commitments. Invoice-level discount allocation, damaged returns and tax remain deferred. BR-018 refers to original effective sale value, not necessarily cash received; settlement rules determine actual refund.
