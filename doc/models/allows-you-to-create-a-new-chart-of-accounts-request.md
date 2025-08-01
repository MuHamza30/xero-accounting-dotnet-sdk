
# Allows You to Create a New Chart of Accounts Request

## Structure

`AllowsYouToCreateANewChartOfAccountsRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Code` | `string` | Required | - |
| `Name` | `string` | Required | - |
| `AccountID` | `string` | Required | - |
| `Type` | `string` | Required | - |
| `BankAccountNumber` | `string` | Required | - |
| `Status` | `string` | Required | - |
| `Description` | `string` | Required | - |
| `BankAccountType` | `string` | Required | - |
| `CurrencyCode` | `string` | Required | - |
| `TaxType` | `string` | Required | - |
| `EnablePaymentsToAccount` | `string` | Required | - |
| `ShowInExpenseClaims` | `string` | Required | - |
| `ReportingCode` | `string` | Required | - |
| `AddToWatchlist` | `string` | Required | - |
| `ValidationErrors` | [`List<ValidationError>`](../../doc/models/validation-error.md) | Required | - |

## Example (as JSON)

```json
{
  "Code": "<string>",
  "Name": "<string>",
  "AccountID": "<uuid>",
  "Type": "<string>",
  "BankAccountNumber": "<string>",
  "Status": "<string>",
  "Description": "<string>",
  "BankAccountType": "<string>",
  "CurrencyCode": "<string>",
  "TaxType": "<string>",
  "EnablePaymentsToAccount": "<boolean>",
  "ShowInExpenseClaims": "<boolean>",
  "ReportingCode": "<string>",
  "AddToWatchlist": "<boolean>",
  "ValidationErrors": [
    {
      "Message": "<string>"
    },
    {
      "Message": "<string>"
    }
  ]
}
```

