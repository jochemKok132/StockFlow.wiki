Roles: `Admin`, `Manager`, `Support`, `ShiftLeader`, `ServiceDesk`, `Cashier`, `FloorWorker`, `Tester` (employees) and `Customer` (given to customers when they log in or register).

All role lists live in one place, `StockFlow.Shared/Common/Permissions.cs`. The API uses them in its `[Authorize(Roles = ...)]` attributes and the management app uses the same constants for its page attributes, sidebar items and buttons, so the menu, the pages and the API can't disagree any more. A button is only shown to roles that may use it (Tester sees it too, but disabled).

| Area | Who (`Permissions`) |
|---|---|
| View inventory, brands, sales, shelves | Every logged-in employee |
| Create / update / delete products, brands, sales, shelves | Manager, Admin (`ManageStock`) |
| Write off stock | Every employee except the Tester (`WriteOffStock`) |
| Cash register (scan, look up customers, purchase, returns) | Cashier, ServiceDesk, ShiftLeader, Manager, Admin (`CashRegister`) |
| Cash register logs, return logs, receipt PDFs | Cashier, ServiceDesk, ShiftLeader, Support, Manager, Admin (`CashRegisterLogs`) |
| Stock logs, product history | ServiceDesk, ShiftLeader, Support, Manager, Admin (`StockLogs`) |
| Employee logs | ShiftLeader, Support, Manager, Admin (`EmployeeLogs`) |
| Customer logs | Support, Manager, Admin (`CustomerLogs`) |
| View employees | ShiftLeader, Support, Manager, Admin (`ViewEmployees`) |
| Create / update employees | Manager, Admin (`ManageEmployees`), only for roles below their own (see [Employee hierarchy](#employee-hierarchy)) |
| View customers | ShiftLeader, Support, Manager, Admin (`ViewCustomers`) |
| Update customers | Manager, Admin (`ManageCustomers`) |
| Approve or reject moving sales | ShiftLeader, Manager, Admin (`ApproveMovingSales`) |
| Statistics | Support, Manager, Admin (`Statistics`) |
| Send a support request, bug report or feature request, see your own tickets | Every employee (the Tester can look but not send) |
| Handle support requests | Support, Admin (`HandleSupport`) |
| Handle bug reports and feature requests | Admin (`HandleFeedback`) |
| See and restore deleted items | Support, Admin (`RestoreDeleted`) |
| Product status, prices, recall and order block | Manager, Admin (`ManageStock`) |
| Sales graph per product | Support, Manager, Admin (`ProductSales`) |
| View suppliers | ShiftLeader, Manager, Admin (`ViewSuppliers`) |
| Create / update / delete suppliers | Manager, Admin (`ManageSuppliers`) |
| View orders and reorder suggestions | Every employee except Support (`ViewOrders`) |
| Order products, change or cancel open orders | ShiftLeader, Manager, Admin (`ManageOrders`) |
| Receive a delivery | Every employee except the Tester and Support (`ReceiveOrders`) |
| View customer orders | Cashier, ServiceDesk, ShiftLeader, Manager, Admin (`ViewCustomerOrders`) |
| Create or cancel customer orders | ServiceDesk, ShiftLeader, Manager, Admin (`ManageCustomerOrders`) |
| Hand over a customer order | At the cash register (`CashRegister`) |
| View stock counts | Every employee except Support (`ViewStockCounts`) |
| Count stock (complete a count) | Every employee except the Tester and Support (`CountStock`) |
| Plan or cancel a manual stock count | ShiftLeader, Manager, Admin (`PlanStockCounts`) |
| See confirmed schedule weeks and own shifts | Every employee (`ViewSchedule`) |
| See draft weeks and planned hours | ShiftLeader, Manager, Admin, Tester (`ViewScheduleDrafts`) |
| Generate a week, add / change / remove shifts in a draft week | ShiftLeader, Manager, Admin (`EditSchedule`) |
| Confirm a week, change a confirmed week | Manager, Admin (`ConfirmSchedule`) |
| Ask for a swap or a day off | Manager, ShiftLeader, ServiceDesk, Cashier, FloorWorker, Support (`RequestScheduleChanges`) |
| Approve or reject swaps and days off | Manager, Admin (`ReviewScheduleRequests`) |
| Shifts per week, contract hours and availability | View: Manager, Admin, Tester (`ViewScheduleSettings`); change: Manager, Admin (`ManageScheduleSettings`) |
| Register a customer account | Anyone (no login) |
| View own customer account (`Customer/Me`), change own password, request a moving sale | Customer |
| Look up customers or employees by id / email through the API | Employees only (a customer token is refused) |
| Everything above, read-only | Tester |

## Employee hierarchy

`StockFlow.Shared/Common/RoleHierarchy.cs` orders the roles: **Admin > Tester > Manager > Support > ShiftLeader > ServiceDesk > Cashier > FloorWorker**.

- Only roles that may manage employees (Manager, Admin) can create or edit employees, and only **employees below their own role**. A manager can manage shift leaders and everyone below, but not other managers, the tester or the admin; the admin can manage everyone except other admins.
- You can only give out **roles below your own**. The role select in the employee form only offers those roles, and the **Edit** button only shows on employees you may change. The API checks the same rules and answers *You can only give out roles below your own.* or *You can only change employees below your own role.*
- **Hidden accounts:** for everyone except the admin, the admin and Tester accounts are left out of the employee list and the employee lookups. Managers don't see the admin at all.

## Tester account

`Tester` is a view-only account to hand out to people who want to look around (a teacher, a recruiter, a demo).

- **Sees everything:** every page, menu item and log, the create and edit forms, and the delete buttons. It can open every form and type in it.
- **Can't change anything:** in the management app **Save** is disabled with *View-only account: changes can't be saved.* and the delete buttons are disabled. The API enforces it too: `ViewOnlyGuard` (`StockFlow.API/ViewOnlyGuard.cs`) answers every `POST`, `PUT` and `DELETE` from a Tester token with `403` and *This is a view-only account. Nothing was saved.* (logging in is the only exception). On the cash register a Tester can log in and scan, but checking out or completing a return is refused.
- **Invisible to everyone except the admin:** Tester accounts are left out of the employee list, the employee lookups and the employee logs (their logins, and logs about them) for everyone but `Admin`. The Tester itself doesn't see other Tester accounts either.
- **Only the admin hands it out:** the Tester ranks just below the admin in the [hierarchy](#employee-hierarchy), so only an `Admin` can give someone the `Tester` role or edit a Tester; the role isn't offered in the role select for others, and the API refuses it with *Only an admin can give out the Tester role.*
- **Getting one:** a fresh database seeds `000023` (password `001273`). On an existing database (like the server) log in as the admin, open **Employees → New employee**, pick the role **Tester** and set a password. Give a Tester its own password, never the shared dev password.
