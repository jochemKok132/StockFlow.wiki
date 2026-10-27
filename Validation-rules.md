Validations are extension methods in `StockFlow.Application/Validations` that throw `ArgumentException`. Services call them before doing any work. Maximum lengths come from `FieldLimits` (see [Management app](Management-app)); the `[MaxLength]` attributes on the DTOs also make model binding refuse text that is too long.

| Subject | Rules |
|---|---|
| Paging | Page number ≥ 1, page size 1 – 100 |
| Product | Name (max 100) and description (max 1000) required, price 0 – 100,000 with at most 2 decimals, location ≥ 0, image ≤ 5 MB and a real PNG, JPEG, GIF or WebP (checked on the file's first bytes), brand and shelf must exist. Stock may be negative. |
| Brand | Name required |
| Shelf | Name and location required |
| Sale | Name and description required, a valid type, at least one sales tag, end date not before the start date. Percentage: 1 – 99 % off. Multi-buy: buy and free amount 1 – 99. Bundle: 2 – 99 items and a bundle price of 0.01 – 100,000 with at most 2 decimals. The moving sale can't be created, deleted or turned into another type, and no sale can become the moving sale |
| Employee | Name required, a real role (not `None`), password 4 – 12 digits on create, optional new password (same rule) on update |
| Employee login | Employee id digits only, password required |
| Customer | Name required, valid email, Dutch postal code (`1234 AB`), saved points ≥ 0 |
| Customer registration | Name at least 2 characters, valid email that is not in use yet, password and confirmation must match and follow the customer password rule, Dutch postal code (stored as `1234 AB`), house number like `12`, `12A` or `12bis` |
| Customer password | At least 8 characters with upper case, lower case, digit and special character; new and confirm must match and differ from the current password |
| Purchase | At least one line, amount 1 – 999 per line, no negative prices or totals, the customer must exist, sales only with a customer and only on days inside the sale's period, the moving sale only for a customer whose moving sale is running; points not negative, only with a customer, not more than the customer has, not worth more than the receipt, and all or nothing (exactly `min(customer points, receipt total in cents)`) |
| Stock change | Not 0 |
| Write-off | Product must exist, amount 1 – 999, a valid reason, note up to 200 characters and required for *Other* |
| Product history | Barcode must be 9 digits, page 1 or higher, page size 1 – 100 |
| Shift (per week) | Name required (max 100), at least one day, end after start, at most 12 hours, a store role (Manager, ShiftLeader, ServiceDesk, Cashier, FloorWorker or Support), 1 – 10 employees |
| Contract hours and availability | 0 – 60 hours, at most one window per day, end after start |
| Schedule shift | Date inside the week, end after start, at most 12 hours, a store role, the employee has that role, isn't working that day yet and has no day off; the week isn't over, and a confirmed week only by a manager |
| Swap / day off | A reason (max 200). Swap: your own shift in a confirmed week, after today, a colleague with the same role, optionally one of their shifts after today with the same role, no other open request for the shift. Day off: a day after today, not asked before |
| Return | Receipt id must be 10 digits starting with 9 and exist, at least one item, amount 1 – 999 per item, every product must be on the receipt, never more than bought minus already returned |

## Passwords

- Passwords are only ever stored as BCrypt hashes (`IPassword.Hash`).
- Update DTOs never contain a password hash.
- Employees get a password on create; a manager can reset it with the optional **New password** field when editing.
- Customers change their own password through `Customer/ChangePassword`.
- Customers log in with their email address (case-insensitive) and password. The token carries the `Customer` role, the customer's id, name, email and customer id.
- Accounts without a password hash cannot log in.
