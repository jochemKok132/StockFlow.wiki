`StockFlow.API/appsettings.json`:

| Key | Meaning |
|---|---|
| `DataSource` | SQLite file name (default `app.db`) |
| `DataFolder` | Folder for the database. Empty = `StockFlow.Infrastructure/Data` (local development); the Docker image sets `/app/data`. |
| `Cors:AllowedOrigins` | Browser origins allowed to call the API (default `https://localhost:7158`) |
| `JWT:Issuer` | Token issuer |
| `JWT:Key` | Signing key; keep it secret and long enough for HMAC-SHA256 |
| `JWT:ExpiryMinutes` | Token lifetime (default 30) |
| `Releases:Repository` | GitHub repository the releases page reads (`owner/name`, default `jochemKok132/StockFlow`) |
| `Releases:Token` | Optional GitHub token. Only needed if the repository is private (a fine-grained token with read access to *Contents*); it also raises GitHub's rate limit |
| `Releases:CacheMinutes` | How long the API keeps the release list before asking GitHub again (default 10). If GitHub is unreachable the last known list is used |
| `StockAutomation:Enabled` | Runs the [stock automation](Products-and-ordering#stock-automation) every 15 minutes (default `true`) |
| `Receipt:StoreName`, `Receipt:AddressLines`, `Receipt:VatPercentage`, `Receipt:TimeZone` | What the receipt PDF shows at the top, the VAT it calculates (default 21 %) and the time zone for the date on the receipt (`Europe/Amsterdam`) |

- Every key can be overridden with an environment variable using `__`, for example `JWT__Key` or `Cors__AllowedOrigins__0`. Production secrets go in environment variables, never in `appsettings.json`.
- **Management app:** the API address is `ApiBaseUrl` in `wwwroot/appsettings.json` (`/stockflow/api/`; the Docker image writes this file from the `API_BASE_URL` build argument) and `wwwroot/appsettings.Development.json` (`https://localhost:7037/`, used by the dev server). `PublicSiteUrl` in the same files is the address of the public site, used by the **Public site** button in the product details (`/stockflow/public/`, written by the Docker image from the `PUBLIC_SITE_URL` build argument; `https://jochemkok.nl/stockflow/public/` in development).
- **Cash register:** the API address is `ApiBaseUrl` in `appsettings.json` next to the `.exe` (default `https://localhost:7037/`), read by `RegisterSettings`. The file is not bundled into the single-file exe, so it can be edited after unzipping.
