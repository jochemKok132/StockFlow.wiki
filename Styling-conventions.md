The management app follows a house style (`wwwroot/css/app.css` plus scoped `.razor.css` files):

- Every color is a CSS variable on `:root` (`--TaskbarColor`, `--DashboardColor`, `--AccentColor`, …); no raw colors in component rules.
- Units are `px` and `%` only.
- Corners are at most 4 px (`--RadiusSmall` 2 px, `--RadiusLarge` 4 px).
- No transitions or transforms; flat surfaces with 1 px borders.
- Light color scheme.
- Shared building blocks: `.card`, `.tasks-table`, `.filters-bar`, `.pagination`, `ModalOverlay` (renders `.modal-overlay` / `.modal-box`, `CssClass="drawer"` for the side panel), `.panel-header`, `.char-count` (live character counter).
- Searchable selects live in `Components/`: `SearchableSelect` (one value) and `SearchableMultiSelect` (chips, optional custom values), both fed with `SelectOption(Value, Label, Detail)`. Type to filter on label and detail, arrow keys to move, Enter to pick, Esc to close, Backspace on an empty multi-select removes the last chip.
- `EditItem` picks the control per property: enums always become a `SearchableSelect`; a property listed in its `Lookups` parameter (for example `BrandId`, `ShelfId`) becomes a `SearchableSelect`; string collections (`SalesTags`) become a `SearchableMultiSelect`. Lookup lists are loaded by `ILookupService` (`Services/LookupService.cs`), which pages through the brands, shelves and sales endpoints (100 per page) and skips soft-deleted items.
- Buttons: `.btn-save` (primary), `.btn-cancel` / `.btn-edit` (secondary), `.btn-delete` (destructive), `.btn-icon` (close).

The cash register mirrors the same palette in `Screens/Theme.cs`.

## Logo

The logo is a white stencil **S** on a `#111111` rounded square.

| File | Used for |
|---|---|
| `StockFlow.ManagementApp/wwwroot/logo.svg` | The master file. Sidebar, login page and the browser tab icon |
| `StockFlow.ManagementApp/wwwroot/favicon.png` (32 px), `icon-192.png`, `icon-512.png` | Tab icon for browsers without SVG icons, home screen icon (`apple-touch-icon`) |
| `StockFlow.CashRegister/app.ico` (16 – 256 px) | The `.exe` icon (`<ApplicationIcon>` in the `.csproj`) and the icon of every cash register window (`Theme.ApplyForm`) |

To change the logo, edit `logo.svg` and export the PNG and ICO sizes again from it.
