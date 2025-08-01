
# Allows You to Update a Chart of Accounts Request

## Structure

`AllowsYouToUpdateAChartOfAccountsRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Accounts` | [`List<Account>`](../../doc/models/account.md) | Required | - |

## Example (as JSON)

```json
{
  "Accounts": [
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
    },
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
  ]
}
```

