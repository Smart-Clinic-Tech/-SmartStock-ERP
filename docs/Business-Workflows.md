# Workflows

Receipt: enter product, quantity, cost -> validate -> compute new stock value and average -> commit receipt and movement together -> refresh views.

Sale: draft lines -> aggregate quantities -> validate stock and discounts -> calculate totals and historical cost -> confirm below-cost warning if needed -> finalize once -> record movements and invoice -> refresh views. Rejected/canceled drafts have no stock effects.

V3 return: identify original line -> validate cumulative quantity -> calculate original net price and cost -> approve condition -> record return and applicable stock movement -> calculate settlement -> record refund separately if paid.

V3 purchase order: create order -> receive partial quantities -> validate remaining -> derive status. Credit settlement: net sales minus payments plus refunds; positive is debt, negative refundable.
