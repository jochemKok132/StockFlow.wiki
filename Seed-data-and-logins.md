## Employees

All employee passwords are **`001273`**.

| Employee Id | Role |
|---|---|
| 000001 | Admin |
| 000002 | Manager |
| 000003 – 000005 | ShiftLeader |
| 000006 – 000009 | ServiceDesk |
| 000010 – 000012 | Cashier |
| 000013 – 000022 | FloorWorker |
| 000023 | Tester (view-only demo account, see [Tester account](Roles-and-permissions#tester-account)) |
| 000024 | Support (handles support requests, see [Help and support](Management-app#help-and-support)) |

## Customers

15 customers with customer ids **80000001 – 80000015** (Dutch names, postal codes, house numbers and some saved points). They share the same password hash as the employees (`001273`), so every seeded customer can log in through `Customer/Login` with their email and `001273`. New customers can sign up through `Customer/Register` and start with **250 welcome points** (€2.50).

## Stock

- 150 products with barcodes **500000001 – 500000150**
- 25 brands, each with a description, website, country, contact email and customer service phone
- 15 shelves. Product locations follow `meterNumber * 1000 + productNumberInMeter`.
- 6 sales, products are linked through matching sales tags:
  - *Paint Promotion* (10 % off, `paint`) and *Hardware Promotion* (5 % off, `hardware`), no end date
  - *Sanitary 2+1* (`sanitary`) and *Electronics second half price* (`electronics`), active now
  - *Wood bundle* (3 for €25, `wood`), starts in a week (*Scheduled*)
  - *Summer Paint Sale* (15 % off), ended two months ago (history)
- The *Moving sale* (10 % off, see [Moving sales](Sales-and-prices#moving-sales)). It always exists and can be edited but not deleted.

## Suppliers, products and ordering

All dates are relative to the day the database is seeded.

| Supplier | Shelves | Order day | Lead time |
|---|---|---|---|
| StockFlow Wholesale (default, created by the migration) | Screws, nails, locks | Monday | 2 days |
| ColorPro Paint Supply | Paint (Flexa, Sigma, Histor) | Tuesday | 2 days |
| ElectroParts Supply | Sockets, plugs, wires | Wednesday | 1 day |
| Sanitary Direct | Showers, taps, shower mats | Thursday | 3 days |
| TimberTrade | Planks, beams, impregnated wood | Friday | 5 days |

- **Min / max stock:** 10 / 60, wood 5 / 25. Screws and nails **order automatically**.
- **Below the minimum:** `500000033` (6, auto order), `500000041` (3, auto order, reserved for a customer order), `500000065` (7, shows up as a suggestion) and `500000124` (2, already on the sent order).
- **Status:** `500000148` is disabled, `500000149` and `500000150` are drafts.
- **Not orderable:** `500000090` and `500000146`.
- **Recalled:** `500000064` (stock 0, recalled 5 days ago).
- **Order blocks:** `500000094` until 3 weeks from now, `500000137` without an end date.
- **Prices:** every product has an older price (120 days ago) and the current price (30 days ago), set by the manager. `500000001`, `500000031`, `500000081` and `500000121` have a planned price that starts in a week.
- **Expiry:** the 30 paint products can expire and have two batches each. The first batch of `500000021` expires in 5 days, so on the first start the stock automation creates a **forced expiry count** for the Histor shelf.
- **Purchases:** 81 receipts (`9000000001` – `9000000081`) spread over the last 30 days, a few with returned items and about 40 % with a customer, so the statistics page and the sales graph per product have data. The 13 receipts with returned items each have a return record (refund and points taken back, see the *Return logs* page).
- **Supplier orders:**
  - `1001` ColorPro, received (one line short).
  - `1002` Sanitary Direct, sent last Thursday, waiting to be received.
  - `1003` StockFlow Wholesale, open for next Monday: a manual line and a line for customer order `7000003`. The stock automation adds the automatic lines on the first start.
  - `1004` ElectroParts, cancelled.
- **Customer orders:** `7000001` picked up (with its receipt), `7000002` ready for pickup (scan it at the cash register), `7000003` waiting for stock (3 of 5 reserved) and `7000004` cancelled.
- **Stock counts:** `1001` completed for the screws shelf (two differences) and `1002` open for the locks shelf, due tomorrow. The forced expiry count becomes `1003`.
- **Logs:** the stock logs and customer logs follow the rest of the seed data. Every product has a *Create* log, a price change 30 days ago (`Price: New: x. Old: y`) and, for the planned prices, a `ScheduledPrice` log. Every receipt line has a *Sold* log and every return a *Returned* log; order `1001` has *Received* logs, count `1001` has *Counted* logs for its two differences, `500000064` has a *Recalled* log and a *WrittenOff* log, and the two order blocks are logged. The `Stock: New: x. Old: y` values are worked out backwards from the current stock, so the product history adds up. Each customer has a *Create* log and a points log for every receipt with points (`Receipt:`, `PointsEarned:`) and every return (`Return: Receipt …`, `PointsDeducted:`); the saved points of the customer are the end result of those logs.
- **Staff schedule:** 13 weekly shifts (opening and closing shift leader, service desk early and late, register morning and evening, stock filling with 2 floor workers, floor afternoon and evening, and smaller Sunday shifts; the store is open 07:00 – 21:15 Monday – Saturday and 09:30 – 17:15 on Sunday). Every employee from `000003` to `000022` has contract hours (8 – 32), and three have limited availability (`000012` not on Sunday, `000015` only Wednesday afternoon and Saturday, `000020` only weekday mornings). The current and the next week are generated and confirmed by the manager; the stock automation makes the 3 weeks after that as drafts on the first start. A few shifts stay open where the contract hours run out.
- **Schedule requests:** `1001` approved day off for `000014` (next week's Friday, so that day is planned without them), `1002` rejected day off, `1003` a pending swap of one of Cashier One's shifts next week to Cashier Two, `1004` a pending day off for `000013`.
- **Tickets:** 4 tickets (`1001` – `1004`): a support request that is done, an open support request, a bug in progress and an open feature request.
