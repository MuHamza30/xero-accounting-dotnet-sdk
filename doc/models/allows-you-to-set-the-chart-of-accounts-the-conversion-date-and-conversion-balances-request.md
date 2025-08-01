
# Allows You to Set the Chart of Accounts the Conversion Date and Conversion Balances Request

## Structure

`AllowsYouToSetTheChartOfAccountsTheConversionDateAndConversionBalancesRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ConversionDate` | [`ConversionDate`](../../doc/models/conversion-date.md) | Required | - |
| `ConversionBalances` | [`List<ConversionBalance>`](../../doc/models/conversion-balance.md) | Required | - |
| `Accounts` | [`List<Account>`](../../doc/models/account.md) | Required | - |

## Example (as JSON)

```json
{
  "ConversionDate": {
    "Month": "<integer>",
    "Year": "<integer>"
  },
  "ConversionBalances": [
    {
      "AccountCode": "<string>",
      "Balance": "<double>",
      "BalanceDetails": [
        {
          "Balance": "<double>",
          "CurrencyCode": "<string>",
          "CurrencyRate": "<double>"
        },
        {
          "Balance": "<double>",
          "CurrencyCode": "<string>",
          "CurrencyRate": "<double>"
        }
      ]
    },
    {
      "AccountCode": "<string>",
      "Balance": "<double>",
      "BalanceDetails": [
        {
          "Balance": "<double>",
          "CurrencyCode": "<string>",
          "CurrencyRate": "<double>"
        },
        {
          "Balance": "<double>",
          "CurrencyCode": "<string>",
          "CurrencyRate": "<double>"
        }
      ]
    }
  ],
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

