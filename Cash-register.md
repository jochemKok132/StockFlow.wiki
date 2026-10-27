WinForms app (`StockFlow.CashRegister`), English UI. Amounts are shown as euros (`€12.50`).

## Flow

1. Log in with an employee id and password.
2. Scan or type a **product barcode** (9 digits) or a **customer id** (8 digits, starts with 8) in the same input and press Enter. The input takes at most 10 characters (the length of a receipt id); the quantity dialog takes at most 3 (999) and the login fields at most 6 and 12. A customer without their card can be found with **Find customer by address [F9]**: type their postal code and house number, pick the right person if more people live there, and click **Link**.
3. Optionally attach a customer. **Sales only apply when a customer is attached.** Attaching a customer reprices the receipt with each product's best active sale (any [sale type](Sales-and-prices#sales), or the customer's moving sale for products without a sale); removing the customer restores the normal prices.
4. Optionally press **Use points [F4]** to pay part of the receipt with the customer's saved points.
5. Press **Checkout [F10]**, choose PIN or cash, complete with **F12**. The confirmation shows the receipt id.

**Customer order pickup:** scan or type the customer order number (7 digits, starts with 7) on an empty receipt. The register loads the customer and the ordered products; check out as usual. The API checks that the order is ready, belongs to that customer and that every ordered product is on the receipt, then marks it picked up. **Stop pickup [F3]** cancels it.

Products that are recalled, drafts or disabled can't be scanned (the register shows why), and the API refuses them in a purchase too.

On completion the stock of every product is lowered by the sold amount (stock may go negative), a cash register log is written, and a stock log entry of type *Sold* is written per product.

## Loyalty points

- **Earning:** a customer attached to a purchase earns **1 point per whole euro paid**, rounded down: €1.99 gives 1 point, €2.00 gives 2. "Paid" is the receipt total after sales and after points used, so points spent don't earn new points. The server calculates this from the receipt lines, stores it as `PointsEarned` on the cash register log and adds it to the customer's saved points. Walk-in purchases earn nothing.
- **Welcome points:** every new account made through `Customer/Register` starts with 250 points (`LoyaltyPoints.WelcomePoints`). The *Create* entry in the customer logs mentions them.
- **Spending:** **100 points = €1**, so 1 point = €0.01. The rules live in `StockFlow.Shared/Common/LoyaltyPoints.cs`.
- **All or nothing, no minimum:** pressing F4 spends as many points as possible: all of the customer's points, or exactly the receipt total if the customer has more. The cashier can't pick a smaller amount. Examples: 1,250 points on an €8.40 receipt uses 840 points and leaves €0.00 to pay (410 points stay); 50 points on a €10.00 receipt uses all 50 (−€0.50); any number of points can pay a €0.05 receipt (5 points).
- When the points cover the whole receipt, the payment screen can be completed without choosing PIN or cash.
- The button is enabled when a customer with at least 1 point is attached. Pressing F4 again turns it off; changing or removing the customer resets it.
- The summary shows `Points: -€x` and `Earns: +n points`; the payment screen shows the points used and the points that will be earned next to the customer, and the confirmation shows the points earned.
- The server checks everything again (see [Validation rules](Validation-rules)), applies `earned − used` to the customer's saved points in one step and stores `PointsUsed` and `PointsEarned` on the cash register log.
- Every purchase where points were used or earned writes one customer log entry (type *Update*) with `SavedPoints: New: x. Old: y` (or `SavedPoints: Unchanged (x)` when used and earned cancel out), `Receipt: <receipt id>`, `PointsUsed: n (-€x)` and `PointsEarned: n`. Open it on the customer logs page with **Open message**.
- The cash register logs page has a **Points** column (`-used` in red, `+earned` in green), and the products overlay shows the points earned, the points used and their euro value.

## Returns

Items can only be returned with the receipt.

1. With an empty receipt on screen, type or scan the **receipt id** (10 digits, starts with 9) and press Enter. The register loads that receipt and switches to return mode (the card shows `RETURN`, the receipt id, date and customer).
2. Scan every item that comes back. Only products that are on that receipt are accepted, and never more than `bought − already returned` per product. F2 changes the amount within that limit, F6 removes a line.
3. Press **Finish return [F10]** and confirm. The refund amount is shown.
4. F3 or F5 stops the return without changing anything.

When a return is completed the server checks everything again, raises `ReturnedAmount` on the receipt lines (so the same items can't be returned twice), raises the stock of each product, writes a stock log entry of type *Returned* per product and takes back the points earned on the returned items.

- **Refund**: the price per item on the receipt (including sales). If points were used on the receipt, the refund is reduced in the same proportion as the points reduced the total (`ReturnRules` in `StockFlow.Shared/Common/ReturnRules.cs`), so points are never paid out as cash. Points are not given back.
- **Points on returns:** the points earned on the receipt are recalculated for the items the customer keeps (1 per whole euro of the value kept), and the difference is taken off the customer's saved points (never below 0). `PointsEarned` on the receipt is lowered to match, so returning in several steps never takes off more than was earned. The confirmation shows how many points were taken off, and the customer log entry contains `SavedPoints: New: x. Old: y`, `Return: Receipt <receipt id>` and `PointsDeducted: n`.
- Customer ids, other receipts, parking and points can't be used while in return mode.
- A receipt whose items have all been returned can't be opened for a return again.

## Keys

| Screen | Key | Action |
|---|---|---|
| Scan | F1 | Focus the input |
| Scan | F2 | Change quantity |
| Scan | F3 | Remove customer (in return mode: stop the return; during a customer order pickup: stop the pickup) |
| Scan | F4 | Use / stop using saved points |
| Scan | F5 | Cancel receipt or return |
| Scan | F6 | Delete line |
| Scan | F7 | Park receipt (customer is parked too) |
| Scan | F8 | Recall parked receipt |
| Scan | F9 | Find a customer by postal code and house number |
| Scan | F10 | Checkout (in return mode: complete the return) |
| Payment | F1 / F2 | PIN / cash |
| Payment | F12 | Complete |
| Payment | Esc | Back |
