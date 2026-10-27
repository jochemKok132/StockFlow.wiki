All rules live in `StockFlow.Shared/Common/IdentifierFormats.cs` and are shared by the API, the cash register and the seeders.

| Identifier | Format | Example |
|---|---|---|
| Product barcode | 9 digits | `500000001` |
| Customer id | 8 digits, starts with `8` | `80000001` |
| Receipt id | 10 digits, starts with `9` | `9000000001` |
| Customer order number | 7 digits, starts with `7` | `7000001` |
| Supplier order number | Number from `1001` | `1001` |
| Stock count number | Number from `1001` | `1001` |
| Employee id | 6 digits | `000001` |

- New products get the next barcode after the highest existing one.
- New employees get the next free employee id.
- Every cash register log (receipt) gets the next receipt id after the highest existing one, starting at `9000000001`. Receipt ids are unique.
- On the cash register the **number of digits decides** what was scanned: 9 digits is a product, 8 digits (starting with 8) is a customer, 7 digits (starting with 7) is a customer order to pick up, 10 digits (starting with 9) is a receipt for a return.
