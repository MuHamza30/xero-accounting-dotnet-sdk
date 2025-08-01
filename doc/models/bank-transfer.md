
# Bank Transfer

## Structure

`BankTransfer`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `FromBankAccount` | [`FromBankAccount`](../../doc/models/from-bank-account.md) | Required | - |
| `ToBankAccount` | [`ToBankAccount`](../../doc/models/to-bank-account.md) | Required | - |
| `Amount` | `string` | Required | - |
| `Date` | `string` | Required | - |
| `ValidationErrors` | [`List<ValidationError>`](../../doc/models/validation-error.md) | Required | - |

## Example (as JSON)

```json
{
  "FromBankAccount": {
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
  },
  "ToBankAccount": {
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
  },
  "Amount": "<double>",
  "Date": "<string>",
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

