
# Allows You to Create a Bank Transfers Request

## Structure

`AllowsYouToCreateABankTransfersRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `BankTransfers` | [`List<BankTransfer>`](../../doc/models/bank-transfer.md) | Required | - |

## Example (as JSON)

```json
{
  "BankTransfers": [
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
    },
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
  ]
}
```

