
# Allows You to Update or Create One or More Credit Notes Request

## Structure

`AllowsYouToUpdateORCreateOneOrMoreCreditNotesRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CreditNotes` | [`List<CreditNote>`](../../doc/models/credit-note.md) | Required | - |

## Example (as JSON)

```json
{
  "CreditNotes": [
    {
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
    {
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
    }
  ]
}
```

