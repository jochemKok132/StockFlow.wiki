StockFlow is a store management system for a (Dutch) hardware store, built around one ASP.NET Core API with a layered backend. Office staff work in a Blazor WebAssembly management app, and the shop floor uses a WinForms cash register. Every change to stock, prices, customers and employees is written to an audit log.

This wiki is the full manual. The short list of every feature, and the to-do list, is in [FEATURES.md](https://github.com/jochemKok132/StockFlow/blob/master/FEATURES.md).

## Start here

| Page | What's in it |
|---|---|
| [Getting started](Getting-started) | Prerequisites, running the API, management app and cash register locally, the local URLs |
| [Seed data and logins](Seed-data-and-logins) | The dev logins, and everything the seeders put in a fresh database |
| [Architecture](Architecture) | The projects in the solution and the tech stack |

## Using StockFlow

| Page | What's in it |
|---|---|
| [Management app](Management-app) | Every page of the office app, forms, overlays, write-offs, barcodes, receipt PDFs, statistics, support and deleted items |
| [Products and ordering](Products-and-ordering) | Product status, recall and order blocks, suppliers and orders, customer orders, stock counts and expiry dates, the stock automation |
| [Sales and prices](Sales-and-prices) | Sale types, the moving sale, price history and planned prices |
| [Staff schedule](Staff-schedule) | Shifts, contract hours and availability, automatic generation, confirming, swaps and days off |
| [Cash register](Cash-register) | The checkout flow, loyalty points, returns and keyboard shortcuts |
| [Roles and permissions](Roles-and-permissions) | Who can do what, the employee hierarchy and the Tester account |
| [Identifiers](Identifiers) | Barcodes, customer ids, receipt ids, order numbers and employee ids |

## Technical reference

| Page | What's in it |
|---|---|
| [API](API) | Response format, every endpoint, sessions |
| [Validation rules](Validation-rules) | What the API checks for every request, and the password rules |
| [Audit logging](Audit-logging) | Which logs exist and what is written to them |
| [Database and migrations](Database-and-migrations) | SQLite, every migration, adding a migration, the seeders |
| [Configuration](Configuration) | `appsettings.json` of the API, management app and cash register |
| [Styling conventions](Styling-conventions) | Colours, units, corners and the logo |
| [Tests and CI](Tests-and-CI) | The unit tests and the CI workflow |
| [Releases and deployment](Releases-and-deployment) | Making a release, versions, the server setup and automatic updates |
| [Known limitations](Known-limitations) | What doesn't work yet |
