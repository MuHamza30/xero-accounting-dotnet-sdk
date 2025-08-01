
# Prepayment

## Structure

`Prepayment`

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
| `PrepaymentID` | `string` | Required | - |
| `CurrencyRate` | `string` | Required | - |
| `RemainingCredit` | `string` | Required | - |
| `Allocations` | [`List<Allocation>`](../../doc/models/allocation.md) | Required | - |
| `AppliedAmount` | `string` | Required | - |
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
  "PrepaymentID": "<uuid>",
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

