Base URL `https://localhost:7037`, Swagger at `/api`. All endpoints except the logins and `Customer/Register` require a JWT (`Authorization: Bearer <token>`).

## Response format

Every response, including errors, uses the same envelope (`StockFlow.Shared/Common/ApiResponse.cs`):

```json
{
  "value": { },
  "succeeded": true,
  "message": "Shelf created."
}
```

| Situation | Status | Body |
|---|---|---|
| Success | 200 | `ApiResponse<T>.Ok(value, message)` |
| Validation error (`ArgumentException`) | 400 | `Fail(message)` |
| Invalid body / query (model binding) | 400 | `Fail(first validation message)` |
| Not found (`KeyNotFoundException`) | 404 | `Fail(message)` |
| Not logged in / wrong login | 401 | `Fail("You are not logged in.")` or a login error |
| Wrong role | 403 | `Fail("You don't have access to this function.")` |
| Change with a Tester token | 403 | `Fail("This is a view-only account. Nothing was saved.")` via `ViewOnlyGuard` |
| Unhandled exception | 500 | `Fail("An unexpected error occurred.")` via `ErrorController` (`/error`) |

Both clients read this envelope in their `HttpService.ReadAnswer`.

## Endpoints

| Controller | Endpoints |
|---|---|
| `Product` | `GET GetAll` (filters `brandId`, `onSale`, `saleId`, `status`, `supplierId`, `belowMinimum`), `GET GetById/{id}`, `POST Create`, `PUT Update`, `DELETE SoftDelete/{id}`, `POST WriteOff` (returns the new stock), `POST Price` (plan or change a price), `DELETE {id}/Price/{priceId}` (cancel a planned price), `POST Recall`, `DELETE {id}/Recall`, `POST OrderBlock`, `DELETE {id}/OrderBlock` |
| `Supplier` | `GET GetAll`, `POST Create`, `PUT Update`, `DELETE SoftDelete/{id}` |
| `Order` | `GET GetAll?status=&supplierId=`, `GET {orderNumber}`, `GET Suggestions`, `POST AddLine`, `PUT {orderNumber}/Line`, `POST {orderNumber}/Cancel`, `POST {orderNumber}/Receive` |
| `CustomerOrder` | `GET GetAll?status=`, `GET {orderNumber}`, `POST Create`, `POST {orderNumber}/Cancel` |
| `StockCount` | `GET GetAll?status=`, `GET {countNumber}`, `POST Create`, `POST {countNumber}/Complete`, `POST {countNumber}/Cancel` |
| `ProductBrand` | `GET GetAll`, `POST Create`, `PUT Update`, `DELETE SoftDelete/{id}` |
| `Sales` | `GET GetAll` (filter `status`: Scheduled / Active / Ended), `POST Create`, `PUT Update`, `DELETE SoftDelete/{id}` |
| `Shelf` | `GET GetAll`, `POST Create`, `PUT Update`, `DELETE SoftDelete/{id}` |
| `Employee` | `GET GetAll`, `GET GetById/{id}`, `GET GetByEmployeeId/{employeeId}`, `POST Create`, `PUT Update`, `POST Login` |
| `Customer` | `GET GetAll`, `GET GetById/{id}`, `GET GetByEmail/{email}`, `GET Me`, `PUT Update`, `POST ChangePassword`, `POST Login`, `POST Register`, `POST MovingSale` (customer: request), `GET MovingSaleRequests`, `POST MovingSale/{id}/Approve`, `POST MovingSale/{id}/Reject` |
| `CashRegister` | `GET {barcode}` (refuses recalled, draft and disabled products), `GET CustomerOrder/{orderNumber}`, `GET Customer/{customerId}`, `GET Customer/Search?postalCode=&houseNumber=`, `GET Receipt/{receiptId}`, `POST Purchase` (returns the receipt id), `POST Return` (returns receipt id, items returned, refund amount and points deducted) |
| `StockLogs` | `GET GetAll`, `GET ProductHistory/{barcode}?pageNumber=&pageSize=&stockOnly=` (one page of the history plus totals over all of it), `POST Create` |
| `Schedule` | `GET Weeks` (current week and the next 4 with status), `GET Week/{yyyy-MM-dd}` (draft shifts hidden for employees), `GET Mine` (own confirmed shifts), `GET Colleagues` (same role, with their upcoming shifts), `POST Week/{weekStart}/Generate`, `POST Week/{weekStart}/Confirm`, `POST Shift`, `PUT Shift/{id}`, `DELETE Shift/{id}`, `GET`/`POST Templates`, `PUT`/`DELETE Templates/{id}`, `GET Staff`, `PUT Staff/{employeeId}`, `GET Requests?status=`, `POST Requests`, `POST Requests/{id}/Cancel`, `POST Requests/{id}/Approve`, `POST Requests/{id}/Reject` |
| `ReturnLogs` | `GET GetAll` (filters `receiptId`, `employeeId`, `customerId`; order by `CreatedAt`, `RefundAmount` or `ReceiptId`) |
| `CashRegisterLogs` | `GET GetAll` (filters include `receiptId`), `GET Receipt/{receiptId}/Pdf` (the receipt as a PDF file), `POST Create` (returns the receipt id) |
| `Statistics` | `GET Overview?from=&to=`, `GET Product/{productId}?from=&to=` (units sold and revenue per day) |
| `Ticket` | `POST Create`, `GET Mine`, `GET Support?status=`, `GET Feedback?status=`, `PUT Support/{ticketNumber}`, `PUT Feedback/{ticketNumber}` |
| `DeletedItems` | `GET GetAll?type=`, `POST Restore/{type}/{id}` |
| `CustomerLogs` | `GET GetAll`, `POST Create` |
| `EmployeeLogs` | `GET GetAll`, `POST Create` |
| `Releases` | `GET` (employees: all GitHub releases with notes and assets), `GET Latest` (anonymous: newest non-pre-release, used by the cash register's update check), `GET Version` (anonymous: the running API version) |

List endpoints take paging via the query string: `pageNumber`, `pageSize`, `orderBy`, `orderType` plus the filters of that list (for example `customerId`, `customerName`, `email`).

## Sessions

- A login (`Employee/Login`, `Customer/Login`, `Customer/Register`) returns a JWT (`jwt`) that is valid for `JWT:ExpiryMinutes` (default 30 minutes). After that you have to log in again.
- **Management app:** when the token expires, or the API answers `401` to a request that had a token, it logs out and goes to the **login page automatically**, wherever you were.
- **Cash register:** when the API answers `401` (the token expired) it shows *Je sessie is verlopen. Log opnieuw in.* and returns to the login screen.
