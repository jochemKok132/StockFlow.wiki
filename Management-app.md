Blazor WebAssembly app (`StockFlow.ManagementApp`). Log in with an employee id and password; the sidebar only shows the pages your role can use. At the bottom of the sidebar, above **LogOut**, it shows who is logged in: full name, employee id and role (for example *Admin* with *000001 · Admin* under it), read from the login token.

| Page | Route | Features |
|---|---|---|
| Releases | `/` (home, also the version link at the bottom of the sidebar) | The version of the management app and of the newest cash register (*Up to date* / *Update available*; the API version is not shown to employees, and the public site will be added here later), a download card for the newest cash register zip, and every GitHub release with its notes, badges (*Latest*, *Pre-release*, *Running here*) and download links. |
| Inventory | `/inventory` | Paged and sortable product list (also on price) with filters on barcode, name, location, **brand** (a searchable select: type part of the brand name), **on sale (yes / no)**, **a specific sale** (only the sales that are active today), **status**, **supplier** and **below minimum**. The price column shows the regular price, with the price after the best active sale under it. Badges show *Recalled*, *Draft*, *Disabled*, *Order block* and *Not orderable*; a stock below the minimum is shown in orange. Click a row for the product details panel (image, price incl. sale, barcode as text and as a scannable barcode image, location, stock with reserved and on-order amounts, min / max stock, supplier, expiry batches, tags, brand and description). Under it is a row of buttons that each open one section, so the panel isn't one long page: **Sold** (the sales graph of the last 30 days), **Price history** (with planned prices), **Recall** / **Lift recall**, **Order block** and **Write off**. Click the open button again to close it. **Public site** opens the product on the public site (`PublicSiteUrl` + `products/<barcode>`, see [Configuration](Configuration)). See [Products](Products-and-ordering#products-status-recall-and-order-block) and [Writing off stock](#writing-off-stock). Create, edit and delete for managers. In the create / edit form, brand, shelf and supplier are searchable selects and sales tags are a searchable multi-select that shows which sale each tag belongs to. Number fields (price, stock) always use a dot as decimal separator, whatever language the browser is set to. |
| Brands | `/productbrands` | List, create, edit, delete brands. A brand has a logo, description, website, country, contact email and customer service phone. |
| Orders | `/orders` | Supplier orders: order a product by barcode, filter on status and supplier, open an order to change amounts, remove products or cancel it (open orders) or to receive the delivery (sent orders). Below it, the products below their minimum stock with a suggested amount and an **Order** button. See [Suppliers and orders](Products-and-ordering#suppliers-and-orders). |
| Customer orders | `/customerorders` | Create an order for a customer (customer id, products, note), see what is reserved, cancel. See [Customer orders](Products-and-ordering#customer-orders). |
| Stock counts | `/stockcounts` | Plan a count of a shelf, count it (counted, expired and first expiry date per product) and see the differences. Forced expiry counts are marked and listed first. See [Stock counts and expiry dates](Products-and-ordering#stock-counts-and-expiry-dates). |
| Suppliers | `/suppliers` | List, create, edit, delete suppliers with contact details, fixed order day, lead time, next order date and number of products. |
| Sales | `/sales` | List, create, edit, delete sales. Columns: deal (`-10%`, `2+1`, `2nd half price`, `3 for €10.00`), period, status (*Scheduled* / *Active* / *Ended*), tags, products and items sold. Filter on status; *Ended (history)* shows past sales. See [Sales](Sales-and-prices#sales). Sales tags are a searchable multi-select with the tags already in use; new tags can be added by typing them. |
| Shelves | `/shelves` | List, create, edit, delete shelves. |
| Cash register logs | `/cashregisterlogs` | Every purchase with its receipt id, customer and employee; filterable by receipt id. The products column also shows how many items were returned. Click **Products** to see what was sold, the amounts, how many were returned per product, the price per item, applied sales, the discount and the total. Click a product to open its details. **Download** saves the receipt as a PDF (see [Receipt PDFs](#receipt-pdfs)). |
| Return logs | `/returnlogs` | Every return made at the cash register as one record: receipt id, employee, customer, date and time, number of items, refund and the points taken back. Filter on receipt id, employee id and customer id; sort on receipt, refund or date. Click **Products** to see each returned product with its amount, the price paid and the refund per line. |
| Stock logs | `/stocklogs` | Every create / update / sale / return / write-off / receive / count / recall / delete of products, brands, sales and shelves. **Open message** shows what changed (old → new) and, for a write-off, the reason and note. |
| Product history | `/producthistory?barcode=…` | Enter a barcode to see the product, current stock, units sold, units returned, units written off, units added and the history (a write-off shows its reason and note under *Other changes*). A *Sold* row shows the receipt id under the badge; click it to open that receipt on the cash register logs page (`cashregisterlogs?receiptId=…`). The history is paged (10 – 100 per page, default 25) on the server, and the totals are always over the whole history. Toggle between all changes and stock changes only. The barcode is kept in the URL so searches can be bookmarked or linked. |
| Schedule | `/schedule` | The week schedule: one column per day with every shift (time, role, employee, *Open* when nobody is on it), your own shifts highlighted, and *My next shifts* at the top with **Ask to swap**. Browse week by week or pick one of the next weeks (with its status and open shifts). Shift leaders and managers also see draft weeks, the planned hours against the contract hours, **Generate** / **Generate again** (upcoming weeks that aren't confirmed), **Add shift** and click a shift to change or remove it; a manager can **Confirm week** and change confirmed weeks. See [Staff schedule](Staff-schedule). |
| Swaps and days off | `/schedule/requests` | Ask a colleague with the same role to take over a shift (optionally in exchange for one of theirs), or ask for a day off, with a reason. Shows your own requests and the ones you're named in; a manager sees all of them with **Approve** / **Reject** (with an optional note). Your own pending request can be cancelled. |
| Schedule settings | `/schedule/settings` | The shifts the store needs every week (name, role, days, from / until, number of employees, hours per week) with the hours needed per role against the contract hours, and per employee the contract hours and availability per day. Managers can change them. |
| Customer logs | `/customerlogs` | Customer changes, filterable by customer id, name, email and log type. |
| Employee logs | `/employeelogs` | Employee changes and logins. |
| Employees | `/employees` | List, create (with password), edit (optional password reset). The role is a searchable select with only the roles below yours; **Edit** only shows on employees below you ([Employee hierarchy](Roles-and-permissions#employee-hierarchy)). |
| Customers | `/customers` | Customer list with customer id, filterable and sortable. The *Moving sale* column shows *Until dd-MM-yyyy*, *Waiting for approval*, *Ended* or *Rejected*. |
| Moving sales | `/movingsales` | Moving sale requests waiting for approval: customer, current address, new address and request time, with **Approve** and **Reject** (ShiftLeader and up). See [Moving sales](Sales-and-prices#moving-sales). |
| Help & feedback | `/help` | Every employee: send a support request, bug report or feature request and follow your own tickets (status and answer). See [Help and support](#help-and-support). |
| Support requests | `/supportrequests` | Support and Admin: all support requests, filter on status, open one to set the status and answer it. |
| Bugs & features | `/feedback` | Admin: all bug reports and feature requests, filter on status, open one to set the status and answer it. |
| Deleted items | `/deleteditems` | Support and Admin: every deleted product, brand, sale and shelf, with **Restore**. See [Deleted items](#deleted-items). |
| Statistics | `/statistics` | Revenue and customer card use for a period (default the last 30 days, quick buttons for the last 7 days, the last 30 days and this month). See [Statistics](#statistics). |

Forms are generated by the reusable `EditItem` component from the DTO type. Validation errors from the API are shown above the form and the form stays open.

**Overlays** (forms, log details, product details, products sold) use the `ModalOverlay` component. An overlay only closes when the mouse button is both pressed and released outside the box, so selecting text in a field and letting go outside the form no longer closes it. The close button and **Cancel** still close it straight away.

**Character limits:** every text field has a maximum length, so you can't type more than the API accepts. The limits live in `StockFlow.Shared/Common/FieldLimits.cs` and are put on the DTOs as `[MaxLength]`; `EditItem` reads them, sets `maxlength` on the input and shows a live counter under the field (`12 / 100`) that turns orange at 90 % and red at the limit. Filter fields and the login use the same limits (ids and barcodes use their exact length from `IdentifierFormats`). The API checks the same limits again.

| Field | Max |
|---|---|
| Names (product, brand, sale, shelf, employee, customer) | 100 |
| Descriptions | 1000 |
| Sales tag | 50 |
| Email | 254 |
| Postal code / house number | 7 / 10 |
| Shelf hallway / shelf location | 50 / 50 |
| Employee id / employee password | 6 / 12 |
| Customer password | 128 |

**Images:** the product image picker only offers PNG, JPEG, GIF and WebP files (`accept`), refuses other content types, and checks the file's first bytes (`ImageFormats.IsImage`) before using it, so a renamed PDF is refused. The API does the same byte check and the 5 MB limit again.

**Image downsizing:** the browser shrinks every product image before it is uploaded, so the longest side is at most **800 px** (`ImageFormats.MaxDimension`). Smaller images are never enlarged. JPEG stays JPEG and WebP stays WebP; PNG and GIF become PNG (so transparency is kept, a GIF loses its animation). The original may be up to 20 MB; after shrinking it has to fit the 5 MB limit.

## Confirmations

Everything that deletes or changes something asks first in a small popup (`ConfirmService` + `ConfirmHost` in the layout): deleting a product, brand, sale or shelf, saving an edited item (the popup lists which fields changed), writing off stock, approving or rejecting a moving sale, restoring a deleted item and saving a ticket. **Cancel** or clicking outside the popup does nothing. Creating something new doesn't ask, because nothing existing changes.

## Help and support

Every employee can open **Help & feedback** and send a ticket: a **support request** (a question or problem), a **bug report** or a **feature request**, with a title and a description. Tickets get a number from **#1001** upwards and start as *Open*. Below the form the employee sees their own tickets with the status and the answer.

- **Support requests** go to the **Support** role (and the admin) on the *Support requests* page.
- **Bug reports and feature requests** go to the **admin** on the *Bugs & features* page.
- Opening a ticket there shows the full description; the handler sets the status (*Open*, *In progress*, *Done* or *Rejected*) and writes an answer. The employee sees the answer and who handled it.

The **Support** role sits below the manager in the [hierarchy](Roles-and-permissions#employee-hierarchy), so a manager or the admin can give it out. Besides the support page it can see the normal pages every employee sees (inventory, brands, sales, shelves), plus the employees, customers, statistics and all logs (stock logs, product history, cash register logs and receipt PDFs, employee logs, customer logs), and it can restore deleted items. It can't use the cash register or create, edit or delete employees, customers or stock.

## Deleted items

Deleting a product, brand, sale or shelf only hides it (soft delete). The **Deleted items** page (Support and Admin) lists everything that was deleted, newest first, with its identifier (barcode, brand name, sale name or shelf name). **Restore** makes it visible again and writes a stock log of type *Restored*. A product can only come back when its brand and shelf aren't deleted; otherwise the page says which one to restore first.

## Writing off stock

Every employee except the Tester can write off stock from the **product details** panel, which opens from the inventory, the product history and the cash register logs.

1. Enter the **amount** (1 – 999) and pick a **reason**: *Damaged*, *Expired*, *Stolen*, *Lost* or *Other*.
2. Add a **note** (up to 200 characters). It's optional, except for *Other*, where it's required.
3. Click **Write off**. The stock goes down by that amount (stock may go negative, like with sales) and the panel shows the new stock.

`POST Product/WriteOff` writes a stock log of type *WrittenOff* with `Stock: New: x. Old: y`, `Reason: …` and `Note: …`. It shows on the stock logs page (filter on *WrittenOff*) and in the product history, which counts the units written off.

## Barcodes

`StockFlow.Shared/Common/Code128.cs` turns a barcode or receipt id into a **Code 128** barcode (set C for digits, so it stays short) and draws it as an SVG. The product details panel shows it under the barcode number, and the receipt PDF shows the receipt id at the bottom. Both can be scanned straight into the cash register: a product barcode adds the product, a receipt barcode starts a return.

**No GUIDs:** users never see an internal id. Forms hide GUID fields that have no searchable select, error messages say *Product not found.* instead of quoting an id, and logs use identifiers (barcode, brand name, shelf name, receipt id, employee id).

## Receipt PDFs

**Download** on the cash register logs page asks the API for `GET CashRegisterLogs/Receipt/{receiptId}/Pdf` and saves `receipt-<receiptId>.pdf`. The PDF looks like a till receipt (80 mm wide, made with QuestPDF in `StockFlow.Infrastructure/Receipts/ReceiptPdfService.cs`): store name and address, receipt id, date and time, employee, customer, every line with amount, price and applied sale, returned items, discount, points used and earned, the total and the VAT included. Store name, address lines, VAT percentage and time zone come from the `Receipt` section in `appsettings.json`. At the bottom, centered, is a scannable Code 128 barcode of the receipt id (its width follows from the barcode itself, so it is never stretched; at most the width of the paper), so a return can start by scanning the receipt into the cash register. The cash register itself doesn't print receipts yet.

## Statistics

`GET Statistics/Overview?from=yyyy-MM-dd&to=yyyy-MM-dd` (Support, Manager, Admin, Tester) and the **Statistics** page show for the chosen period:

- revenue, number of purchases and the average receipt
- **% of purchases with a customer card**
- items sold and returned, total discount from sales, points used and earned, new customers
- a bar chart of revenue per day and a table per day (purchases, revenue, customer card %)
- the top 10 products by items sold

**Updates only with changes:** when an edit form opens (any DTO with a non-empty `Id`), `EditItem` takes a snapshot of the editable fields. **Save** stays disabled with the hint *No changes to save.* until something actually differs from that snapshot, and a save without differences is never sent to the API. The comparison ignores leading/trailing spaces, the order of tags, empty tags and trailing zeros in prices (12.50 = 12.5), so typing a value back to what it was counts as no change. While you are typing in a text field Save is clickable, because the value is only applied when the field loses focus; the check runs again when you click it. Create forms are not affected.
