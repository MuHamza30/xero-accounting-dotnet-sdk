
# Allocation 4

## Structure

`Allocation4`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Amount` | `string` | Required | - |
| `Invoice` | [`Invoice`](../../doc/models/invoice.md) | Required | - |
| `Date` | `string` | Required | - |
| `Overpayment` | [`Overpayment`](../../doc/models/overpayment.md) | Required | - |
| `Prepayment` | [`Prepayment`](../../doc/models/prepayment.md) | Required | - |
| `CreditNote` | [`CreditNote`](../../doc/models/credit-note.md) | Required | - |
| `StatusAttributeString` | `string` | Required | - |
| `ValidationErrors` | [`List<ValidationError>`](../../doc/models/validation-error.md) | Required | - |

## Example (as JSON)

```json
{
  "Amount": "<double>",
  "Invoice": {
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
  },
  "Date": "<string>",
  "Overpayment": {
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
  },
  "Prepayment": {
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
  },
  "CreditNote": {
    "Type": "<string>",
    "Contact": {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    },
    "Date": "<string>",
    "DueDate": "<string>",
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
    "FullyPaidOnDate": "<string>",
    "CreditNoteID": "<uuid>",
    "CreditNoteNumber": "<string>",
    "Reference": "<string>",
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
    "BrandingThemeID": "<uuid>",
    "StatusAttributeString": "<string>",
    "HasAttachments": "false",
    "HasErrors": "false",
    "ValidationErrors": [
      {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      }
    ]
  },
  "StatusAttributeString": "<string>",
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

