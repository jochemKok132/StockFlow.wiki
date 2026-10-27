## Sales

Every sale has a **type**, an optional **start date** and **end date** (both inclusive, empty = no limit) and sales tags that link it to products. A sale only counts on the days inside its period; the Sales page shows it as *Scheduled* before the start, *Active* inside the period and *Ended* afterwards, so ended sales stay visible as history (with how many items were sold with them). Like all sales, they only apply when a customer card is attached at the register.

| Type | Fields used | Example |
|---|---|---|
| Percentage off | `PercentageOff` (1 – 99) | 10 % off every item |
| Multi-buy | `BuyAmount` + `FreeAmount` (1 – 99) | 1+1, 2+1: of every 3 items one is free |
| Second item half price | none | Every 2nd item 50 % off (3 items = 2 full + 1 half) |
| Bundle price | `BuyAmount` (items in the bundle, 2 – 99) + `BundlePrice` | 3 for €10.00; items that don't fill a bundle cost the normal price |
| Moving sale | `PercentageOff` | The 10 % moving sale (only one, can't be created or deleted) |

The prices are calculated by `StockFlow.Shared/Common/SalePricing.cs`, shared by the cash register, the management app and the receipt PDF. When a product is in more than one active sale, the register picks the sale that makes that line cheapest. A deal never makes a line more expensive than the normal price (a bundle that costs more than buying the items separately is ignored).

## Moving sales

Customers who move get **10 % off everything that isn't already on sale, for 90 days** (`SalePricing.MovingSalePercentage` / `MovingSaleDays`).

1. The customer asks for it with their new address: `POST Customer/MovingSale` (customer login) with `postalCode` and `houseNumber`. This is for the public site, which doesn't exist yet. The request waits for approval; nothing changes yet.
2. A shift leader or higher opens **Moving sales** in the management app and clicks **Approve** or **Reject**.
3. **Approve** moves the customer to the new address and starts the moving sale for 90 days. **Reject** keeps the old address and gives no discount.
4. At the register, attaching that customer applies the moving sale to every product without its own active sale. The customer card shows *moving sale 10% until dd-MM-yyyy*.

A customer can't send a new request while one is waiting or while the moving sale is still running. Every step is written to the customer logs (*MovingSale: Requested*, the new address, *Approved by 000003, until …* or *Rejected by …*, and the address change). The percentage, name, description and dates of the moving sale can be edited on the Sales page.

## Prices

- Every price is stored in a price history (`ProductPrices`): the price, the day it starts and who set it. The details panel shows the history with *Current* and *Planned* badges.
- **Plan a new price** with a future date; it starts automatically on that day (the stock automation applies it, and the register always asks the current price). A planned price can be cancelled until it starts. Changing the price in the edit form starts the new price today.
- The **latest started price** is the active price (`PricePlanner`); when two prices start on the same day, the one set last wins.
- Sales still apply on top of the active price.
