| Log | Written when |
|---|---|
| Stock logs | Product, brand, sale or shelf is created, updated or deleted; a product is sold (*Sold*, with `Receipt: <receipt id>`), returned (*Returned*), written off (*WrittenOff*, with reason and note), received from a supplier (*Received*, with the order number), counted (*Counted*, with the count number) or recalled (*Recalled*, with the reason); a deleted item is restored (*Restored*); prices change or are planned (`Price: New: x. Old: y`, `ScheduledPrice: …`); an order block is set or removed |
| Cash register logs | A purchase is completed (receipt id, lines, prices at time of sale, applied sales, total, discount, points used, points earned, customer). A return raises `ReturnedAmount` on the lines of the original receipt. |
| Return logs | A return is completed at the cash register: one record with the receipt id, employee, customer, date and time, the returned products with amount, price paid and refund per line, the total refund and the points taken back. |
| Employee logs | Employee created, updated, logged in |
| Customer logs | Customer registered, logged in, updated, password changed, saved points changed at the register (purchase or return), moving sale requested, approved or rejected |

- Update logs contain the changed fields, built by `DifferenceFinder` *before* the change is applied, in the form `Field: New: x. Old: y`.
- Navigation properties (`Shelf`, `Brand`, …) and GUID fields (`Id`, `BrandId`, `ShelfId`, …) are skipped, so a log never contains an internal id. When a product moves to another brand or shelf, the update log gets `BrandName: New: x. Old: y` / `ShelfName: New: x. Old: y` instead.
- Older log lines that still contain a GUID are hidden when logs are read (`WithoutGuids`).
- Passwords are never written to a log; a password change is logged as `Password: Changed.`.
