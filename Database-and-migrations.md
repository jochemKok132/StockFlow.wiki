- SQLite database at `StockFlow.Infrastructure/Data/app.db`; migrations in `StockFlow.Infrastructure/Data/Migrations`.
- The API migrates and seeds automatically on startup.
- `AddPointsUsed` adds the `PointsUsed` column (default 0) to `CashRegisterLogs`.
- `AddReceiptsAndReturns` adds `ReceiptId` (unique) to `CashRegisterLogs` and `ReturnedAmount` (default 0) to `RegisterItemDetails`. Existing logs get receipt ids from `9000000001` upwards in order of creation.
- `AddPointsEarned` adds the `PointsEarned` column (default 0) to `CashRegisterLogs`.
- `AddSaleTypesAndMovingSale` adds `SaleType`, `BuyAmount`, `FreeAmount`, `StartDate` and `EndDate` to `Sales` (existing sales become *Percentage* without dates), the moving sale itself and `MovingSaleRequestedAt` / `MovingSaleUntil` to `Customers`.
- `AddMovingSaleApprovalAndBundles` adds `BundlePrice` to `Sales` and the moving sale approval columns (`MovingSaleStatus`, `MovingSalePostalCode`, `MovingSaleHouseNumber`, `MovingSaleReviewedAt`, `MovingSaleReviewedBy`) to `Customers`.
- `AddTickets` adds the `Tickets` table (unique `TicketNumber`, the employee who sent it and the one who handled it).
- `AddOrderingAndStockCounts` adds the product settings (status, min / max stock, orderable, auto order, can expire, recall, order block, supplier), the brand information columns, and the tables `Suppliers`, `ProductPrices`, `StockBatches`, `PurchaseOrders` + `PurchaseOrderLines`, `CustomerOrders` + `CustomerOrderLines` and `StockCounts` + `StockCountLines`. It creates the default supplier *StockFlow Wholesale*, puts every existing product under it, marks every existing product as orderable and writes each product's current price as its first price history entry.
- `AddStaffSchedules` adds `ContractHours` (default 0) to `Employees` and the tables `EmployeeAvailability`, `ShiftTemplates`, `ScheduleWeeks` (unique week start), `ScheduledShifts` and `ScheduleRequests` (unique request number). On an existing database nothing is scheduled until there are shifts and contract hours; the seeder only fills them when the seeded employees `000003` – `000022` exist.
- `AddReturnLogs` adds the tables `ReturnLogs` (receipt id, original receipt, employee, customer, refund, points deducted) and `ReturnLogLines` (product, amount, price paid, refund). Returns made before this migration have no return record; they are still visible as *Returned* stock logs and as returned amounts on the receipt.

Adding a migration in the Package Manager Console (set **Default project** to `StockFlow.Infrastructure`, startup project `StockFlow.API`):

```powershell
Add-Migration <Name>
Update-Database
```

Or with the CLI from the solution folder:

```bash
dotnet ef migrations add <Name> --project StockFlow.Infrastructure --startup-project StockFlow.API --output-dir Data/Migrations
dotnet ef database update --project StockFlow.Infrastructure --startup-project StockFlow.API
```

Seeders: `EmployeeSeeder`, `CustomerSeeder`, `ShelfSeeder`, `SupplierSeeder`, `ProductBrandSeeder`, `ProductSeeder`, `SalesSeeder`, `CashRegisterLogSeeder`, `CustomerOrderSeeder`, `PurchaseOrderSeeder`, `StockCountSeeder`, `TicketSeeder`, `ScheduleSeeder`, `LogSeeder` (stock logs, customer logs and return records that match the other seed data; it runs last) (fixed ids in `SeedIds`) (registered in `ApplicationDBContext.OnConfiguring` through `UseSeeding`). All seed data (product names, descriptions, brands, shelves and sales) is in English; seeders only fill empty tables, so a database that was seeded earlier keeps its old product names.
