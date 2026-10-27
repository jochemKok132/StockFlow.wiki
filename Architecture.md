## Solution structure

| Project | Type | Responsibility |
|---|---|---|
| `StockFlow.Domain` | Class library | Entities (`Product`, `ProductBrand`, `Shelf`, `Sales`, `Supplier`, `ProductPrice`, `StockBatch`, `Employee`, `Customer`, audit logs, `RegisterItemDetail`, in `Entities/Ordering` `PurchaseOrder`, `CustomerOrder`, `StockCount`, and in `Entities/Scheduling` `ShiftTemplate`, `EmployeeAvailability`, `ScheduleWeek` + `ScheduledShift` and `ScheduleRequest`) and enums. Depends on nothing. |
| `StockFlow.Application` | Class library | Services, mappings (`Extensions/`), validations (`Validations/`), repository and service interfaces. Depends on Domain and Shared. |
| `StockFlow.Shared` | Class library | Everything that crosses a process boundary: request/response DTOs (`DTOs/`), DTO enums, pagination types and order-by enums, `ApiResponse<T>`, and the rules both server and cash register need (`Common/`: `IdentifierFormats`, `FieldLimits`, `ImageFormats`, `LoyaltyPoints`, `ReturnRules`, `StockRules` with `ProductRules`, `PricePlanner`, `OrderDays`, `Reorder` and `ExpiryRules`). References nothing. |
| `StockFlow.Infrastructure` | Class library | EF Core `ApplicationDBContext` (SQLite), repositories, migrations, seeders, BCrypt password hashing. |
| `StockFlow.API` | ASP.NET Core Web API | Controllers, JWT authentication, `ErrorController`, Swagger, and the `StockAutomationWorker` background job (see [Stock automation](Products-and-ordering#stock-automation)). |
| `StockFlow.ManagementApp` | Blazor WebAssembly | Office application: inventory, brands, sales, shelves, suppliers, orders, customer orders, stock counts, logs, employees and customers. |
| `StockFlow.CashRegister` | WinForms (.NET, Windows) | Point of sale: scan products, attach customers, take payment, take returns, hand over customer orders. |
| `StockFlow.UnitTests` | xUnit + Moq test project | Tests for every service, validator, mapping, shared rule, repository (in-memory SQLite) and the main controllers. |

The solution file is `StockFlow.slnx` (folders `Backend` and `Frontend`; `StockFlow.Shared` is under `Backend`).

```
StockFlow.Domain          ──► (nothing)
StockFlow.Shared          ──► (nothing)
StockFlow.Application     ──► Domain, Shared
StockFlow.Infrastructure  ──► Application, Domain
StockFlow.API             ──► Application, Infrastructure, Shared
StockFlow.ManagementApp   ──► Shared
StockFlow.CashRegister    ──► Shared
StockFlow.UnitTests       ──► API, Application, Domain, Infrastructure, Shared
```

## Tech stack

- .NET 10 / C#
- ASP.NET Core Web API with JWT bearer authentication
- Entity Framework Core 10 with SQLite
- BCrypt.Net-Next for password hashing
- Blazor WebAssembly (management app), Bootstrap Icons
- Windows Forms (cash register)
- Swashbuckle (Swagger UI)
