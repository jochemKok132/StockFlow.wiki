## Prerequisites

- .NET 10 SDK
- Visual Studio with .NET 10 support and the ASP.NET and Windows desktop workloads. The cash register is a Windows-only WinForms app.

## Run

1. Open `StockFlow.slnx` in Visual Studio.
2. Set multiple startup projects: `StockFlow.API`, `StockFlow.ManagementApp` and/or `StockFlow.CashRegister`.
3. Start with the **https** profiles.

| App | URL |
|---|---|
| API | https://localhost:7037 (http://localhost:5077) |
| Swagger UI | https://localhost:7037/api |
| Management app | https://localhost:7158 (http://localhost:5120) |
| Cash register | Desktop window, talks to `https://localhost:7037/` |

On startup the API applies all pending migrations and runs the seeders (`Database.Migrate()` in `Program.cs`). The database file is created at `StockFlow.Infrastructure/Data/app.db`. Seeders skip tables that already contain data, so restarting is safe.
