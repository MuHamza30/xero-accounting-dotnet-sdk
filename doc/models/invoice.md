
# Invoice

## Structure

`Invoice`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Type` | `string` | Required | - |
| `Contact` | [`Contact`](../../doc/models/contact.md) | Required | - |
| `LineItems` | [`List<LineItem>`](../../doc/models/line-item.md) | Required | - |
| `Date` | `string` | Required | - |
| `DueDate` | `string` | Required | - |
| `LineAmountTypes` | [`LineAmountTypes`](../../doc/models/line-amount-types.md) | Required | - |
| `InvoiceNumber` | `string` | Required | - |
| `Reference` | `string` | Required | - |
| `BrandingThemeID` | `string` | Required | - |
| `Url` | `string` | Required | - |
| `CurrencyCode` | `string` | Required | - |
| `CurrencyRate` | `string` | Required | - |
| `Status` | `string` | Required | - |
| `SentToContact` | `string` | Required | - |
| `ExpectedPaymentDate` | `string` | Required | - |
| `PlannedPaymentDate` | `string` | Required | - |
| `InvoiceID` | `string` | Required | - |
| `RepeatingInvoiceID` | `string` | Required | - |
| `Attachments` | [`List<Attachment>`](../../doc/models/attachment.md) | Required | - |
| `HasErrors` | `string` | Required | - |
| `StatusAttributeString` | `string` | Required | - |
| `ValidationErrors` | [`List<ValidationError9>`](../../doc/models/validation-error-9.md) | Required | - |
| `Warnings` | [`List<Warning>`](../../doc/models/warning.md) | Required | - |

## Example (as JSON)

```json
{
  "Type": "<string>",
  "Contact": {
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
  "Date": "<string>",
  "DueDate": "<string>",
  "LineAmountTypes": {
    "value": "<Error: Too many levels of nesting to fake this schema>"
  },
  "InvoiceNumber": "<string>",
  "Reference": "<string>",
  "BrandingThemeID": "<uuid>",
  "Url": "<string>",
  "CurrencyCode": "<string>",
  "CurrencyRate": "<double>",
  "Status": "<string>",
  "SentToContact": "<boolean>",
  "ExpectedPaymentDate": "<string>",
  "PlannedPaymentDate": "<string>",
  "InvoiceID": "<uuid>",
  "RepeatingInvoiceID": "<uuid>",
  "Attachments": [
    {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    },
    {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    }
  ],
  "HasErrors": "false",
  "StatusAttributeString": "<string>",
  "ValidationErrors": [
    {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    },
    {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    }
  ],
  "Warnings": [
    {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    },
    {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    }
  ]
}
```

