
# Overpayment

## Structure

`Overpayment`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Type` | `string` | Required | - |
| `Contact` | [`Contact`](../../doc/models/contact.md) | Required | - |
| `Date` | `string` | Required | - |
| `Status` | `string` | Required | - |
| `LineAmountTypes` | [`LineAmountTypes`](../../doc/models/line-amount-types.md) | Required | - |
| `LineItems` | [`List<LineItem>`](../../doc/models/line-item.md) | Required | - |
| `SubTotal` | `string` | Required | - |
| `TotalTax` | `string` | Required | - |
| `Total` | `string` | Required | - |
| `CurrencyCode` | `string` | Required | - |
| `OverpaymentID` | `string` | Required | - |
| `CurrencyRate` | `string` | Required | - |
| `RemainingCredit` | `string` | Required | - |
| `Allocations` | [`List<Allocation>`](../../doc/models/allocation.md) | Required | - |
| `AppliedAmount` | `string` | Required | - |
| `Payments` | [`List<Payment1>`](../../doc/models/payment-1.md) | Required | - |
| `Attachments` | [`List<Attachment>`](../../doc/models/attachment.md) | Required | - |

## Example (as JSON)

```json
{
  "Type": "<string>",
  "Contact": {
    "value": "<Error: Too many levels of nesting to fake this schema>"
  },
  "Date": "<string>",
  "Status": "<string>",
  "LineAmountTypes": {
    "value": "<Error: Too many levels of nesting to fake this schema>"
  },
  "LineItems": [
    {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    },
    {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    }
  ],
  "SubTotal": "<double>",
  "TotalTax": "<double>",
  "Total": "<double>",
  "CurrencyCode": "<string>",
  "OverpaymentID": "<uuid>",
  "CurrencyRate": "<double>",
  "RemainingCredit": "<double>",
  "Allocations": [
    {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    },
    {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    }
  ],
  "AppliedAmount": "<double>",
  "Payments": [
    {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    },
    {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    }
  ],
  "Attachments": [
    {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    },
    {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    }
  ]
}
```

