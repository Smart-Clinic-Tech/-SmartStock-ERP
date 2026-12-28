# Conceptual UML — V1
```mermaid
classDiagram
Product "1" -- "1" StockBalance
Product "1" -- "*" StockMovement
Product "1" -- "*" SaleLine
Product "1" -- "*" ReceiptLine
Sale "1" *-- "*" SaleLine
Receipt "1" *-- "*" ReceiptLine
class Product {
  Id
  SKU
  Name
  SalePrice
  ReorderLevel
}
class StockBalance {
  Quantity
  InventoryValue
}
class SaleLine {
  Quantity
  UnitPriceAtSale
  DiscountRate
  NetAmount
  CostAtSale
}
class StockMovement {
  QuantityDelta
  CostValueDelta
  SourceId
  Timestamp
}
```
Conceptual associations, not final C# signatures. Draft lines may be empty; finalized sales require at least one line. Advanced entities deferred.
