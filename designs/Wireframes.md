# V1 desktop wireframes

Low-fidelity layouts, not implemented screens. Target 1100x700 logical pixels, resizable; use Dock, Anchor and TableLayoutPanel where appropriate.

## Main
```
+ SmartStock ERP | Session only ---------------------+
| Products     | Stock units | Sales net | Gross profit |
| Receipts     |---------------------------------------|
| Sales        | Low stock: SKU | Name | Qty | Limit   |
| Inventory    |---------------------------------------|
| Reports      | Recent finalized sales                |
+--------------+---------------------------------------+
```
## Products
Search [________] [Add] [Edit]
List: SKU | Name | Sale price | Reorder threshold
Editor: SKU, name, price, threshold; Save / Cancel.
## Receipt
Product [selector] Quantity [numeric] Unit cost [decimal]
Preview: old quantity, new quantity, new average cost.
Confirm / Cancel.
## Sales
Product selector | Quantity | Discount % | Add line
Lines: SKU | Qty | Unit price | Discount | Net
Remove line / Clear draft
Gross | Discount | Net | Finalize cash sale / Cancel
Validation: insufficient stock; below-cost confirmation.
## Inventory
Search / Low-stock filter
SKU | Name | Quantity | Average cost | Inventory value
## Reports
Session date range; finalized sales, COGS, gross profit.
No persistent history in V1.
