## Products: status, recall and order block

- **Status:** a product is *Active*, *Draft* (saved but not for sale yet) or *Disabled* (kept for history, not for sale). Only active products can be sold at the register or ordered; drafts and disabled products are refused with a clear message.
- **Minimum and maximum stock:** when the free stock (stock minus what is reserved for customer orders) plus what is already on order drops below the minimum, the product shows up under *Below minimum stock* on the orders page with a suggested amount that fills it up to the maximum (or to twice the minimum when no maximum is set). `Reorder` in `StockRules.cs` holds the rule.
- **Non-orderable products:** untick *Orderable* and the product is never ordered (not manually, not automatically, not for customer orders). It can still be sold.
- **Order automatically:** tick *Auto order* (needs a minimum stock and an orderable product) and the stock automation adds the suggested amount to the supplier's open order by itself.
- **Recall:** a manager enters a reason and can write off all stock in one go. A recalled product can't be sold or ordered, and it is taken off every open supplier order. **Lift recall** undoes it. Logged as *Recalled*.
- **Order block (blokkade):** a temporary block on ordering with a reason and an optional end date, for example when the supplier can't deliver. The product can still be sold; ordering it is refused until the end date has passed or the block is removed.
- **More brand information:** logo, description, website, country, contact email and customer service phone.

## Suppliers and orders

- Every product has a **supplier** (new **Suppliers** page). Existing products are moved to the default supplier *StockFlow Wholesale* by the migration.
- A supplier has a **fixed order day** and a lead time. All products for that supplier are collected on **one open order** with the next order day as its date, whether they were added manually, automatically or for a customer order.
- On the order day the stock automation marks the open order **Sent** (an open order without products just moves to the next order day). Changing a supplier's order day moves its open order to the new day.
- When the delivery arrives, open the sent order and **Receive** it: enter what arrived (and the expiry date of products that can expire). The stock goes up (stock log *Received* with the order number), and waiting customer orders get their products reserved.
- An open order can be changed or cancelled; lines for customer orders can only be removed by cancelling that customer order.

## Customer orders

- A **customer order** belongs to a customer (customer id) and is made by an employee on the **Customer orders** page (*manual*). Later customers will also be able to order on the public site (*online*, already in the data model).
- On creation the products are **reserved** from the free stock. What isn't in stock is added to the supplier's open order (source *Customer order*); a product that can't be ordered (recalled, not orderable, blocked) is refused.
- When everything is reserved the order is **Ready for pickup**. The customer pays at the cash register: scan the order number (`7000001`), the customer and the products are loaded, then check out as usual. The purchase marks the order **Picked up** with the receipt id.
- Cancelling releases the reservations (they go to the next waiting order) and removes its lines from open supplier orders.

## Stock counts and expiry dates

- **Stock counts (tellingen):** plan a count of a shelf (optionally only the products that can expire). The count lists every product on the shelf; enter what is really there, the amount that has expired and, for expirable products, the first expiry date of what is left. Completing it writes off the expired amount (*WrittenOff*, reason *Expired*), sets the stock to the counted amount (*Counted*) and shows the differences.
- **Products that can expire:** tick *Can expire*. Every delivery adds an expiry batch (amount + date); sales and write-offs use the batch that expires first. A count replaces the batches with one batch of the counted amount and the first expiry date.
- **Forced counts:** **one week before** the first batch on a shelf expires, a stock count of that shelf's expirable products is created automatically (type *Expiry*, due the day before it expires). It can't be cancelled and is shown at the top of the stock counts page until it is done.

## Stock automation

`StockAutomationWorker` runs inside the API at startup and every 15 minutes. It applies prices that started, creates forced expiry counts, adds automatic orders for products below their minimum, sends the open orders whose order day has come and makes the staff schedule for the coming weeks (see [Staff schedule](Staff-schedule)). Turn it off with `StockAutomation:Enabled = false`.
