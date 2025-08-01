
# Quote

## Structure

`Quote`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `QuoteID` | `string` | Required | - |
| `QuoteNumber` | `string` | Required | - |
| `Reference` | `string` | Required | - |
| `Terms` | `string` | Required | - |
| `Contact` | [`Contact4`](../../doc/models/contact-4.md) | Required | - |
| `LineItems` | [`List<LineItem4>`](../../doc/models/line-item-4.md) | Required | - |
| `Date` | `string` | Required | - |
| `DateString` | `string` | Required | - |
| `ExpiryDate` | `string` | Required | - |
| `ExpiryDateString` | `string` | Required | - |
| `Status` | `string` | Required | - |
| `CurrencyCode` | `string` | Required | - |
| `CurrencyRate` | `string` | Required | - |
| `Title` | `string` | Required | - |
| `Summary` | `string` | Required | - |
| `BrandingThemeID` | `string` | Required | - |
| `LineAmountTypes` | `string` | Required | - |
| `StatusAttributeString` | `string` | Required | - |
| `ValidationErrors` | [`List<ValidationError>`](../../doc/models/validation-error.md) | Required | - |

## Example (as JSON)

```json
{
  "QuoteID": "<uuid>",
  "QuoteNumber": "<string>",
  "Reference": "<string>",
  "Terms": "<string>",
  "Contact": {
    "ContactID": "<uuid>",
    "ContactNumber": "<string>",
    "AccountNumber": "<string>",
    "ContactStatus": "<string>",
    "Name": "<string>",
    "FirstName": "<string>",
    "LastName": "<string>",
    "EmailAddress": "<string>",
    "SkypeUserName": "<string>",
    "ContactPersons": [
      {
        "FirstName": "<string>",
        "LastName": "<string>",
        "EmailAddress": "<string>",
        "IncludeInEmails": "<boolean>"
      },
      {
        "FirstName": "<string>",
        "LastName": "<string>",
        "EmailAddress": "<string>",
        "IncludeInEmails": "<boolean>"
      }
    ],
    "BankAccountDetails": "<string>",
    "TaxNumber": "<string>",
    "AccountsReceivableTaxType": "<string>",
    "AccountsPayableTaxType": "<string>",
    "Addresses": [
      {
        "AddressType": "<string>",
        "AddressLine1": "<string>",
        "AddressLine2": "<string>",
        "AddressLine3": "<string>",
        "AddressLine4": "<string>",
        "City": "<string>",
        "Region": "<string>",
        "PostalCode": "<string>",
        "Country": "<string>",
        "AttentionTo": "<string>"
      },
      {
        "AddressType": "<string>",
        "AddressLine1": "<string>",
        "AddressLine2": "<string>",
        "AddressLine3": "<string>",
        "AddressLine4": "<string>",
        "City": "<string>",
        "Region": "<string>",
        "PostalCode": "<string>",
        "Country": "<string>",
        "AttentionTo": "<string>"
      }
    ],
    "Phones": [
      {
        "PhoneType": "<string>",
        "PhoneNumber": "<string>",
        "PhoneAreaCode": "<string>",
        "PhoneCountryCode": "<string>"
      },
      {
        "PhoneType": "<string>",
        "PhoneNumber": "<string>",
        "PhoneAreaCode": "<string>",
        "PhoneCountryCode": "<string>"
      }
    ],
    "IsSupplier": "<boolean>",
    "IsCustomer": "<boolean>",
    "DefaultCurrency": "<string>",
    "XeroNetworkKey": "<string>",
    "SalesDefaultAccountCode": "<string>",
    "PurchasesDefaultAccountCode": "<string>",
    "SalesTrackingCategories": [
      {
        "TrackingCategoryName": "<string>",
        "TrackingOptionName": "<string>"
      },
      {
        "TrackingCategoryName": "<string>",
        "TrackingOptionName": "<string>"
      }
    ],
    "PurchasesTrackingCategories": [
      {
        "TrackingCategoryName": "<string>",
        "TrackingOptionName": "<string>"
      },
      {
        "TrackingCategoryName": "<string>",
        "TrackingOptionName": "<string>"
      }
    ],
    "TrackingCategoryName": "<string>",
    "TrackingCategoryOption": "<string>",
    "PaymentTerms": {
      "Bills": {
        "Day": {
          "value": "<Error: Too many levels of nesting to fake this schema>"
        },
        "Type": {
          "value": "<Error: Too many levels of nesting to fake this schema>"
        }
      },
      "Sales": {
        "Day": {
          "value": "<Error: Too many levels of nesting to fake this schema>"
        },
        "Type": {
          "value": "<Error: Too many levels of nesting to fake this schema>"
        }
      }
    },
    "ContactGroups": [
      {
        "Name": "<string>",
        "Status": "<string>",
        "ContactGroupID": "<uuid>",
        "Contacts": [
          {
            "value": "<Error: Too many levels of nesting to fake this schema>"
          },
          {
            "value": "<Error: Too many levels of nesting to fake this schema>"
          }
        ]
      },
      {
        "Name": "<string>",
        "Status": "<string>",
        "ContactGroupID": "<uuid>",
        "Contacts": [
          {
            "value": "<Error: Too many levels of nesting to fake this schema>"
          },
          {
            "value": "<Error: Too many levels of nesting to fake this schema>"
          }
        ]
      }
    ],
    "BrandingTheme": {
      "BrandingThemeID": "<uuid>",
      "Name": "<string>",
      "LogoUrl": "<string>",
      "Type": "<string>",
      "SortOrder": "<integer>"
    },
    "BatchPayments": {
      "BankAccountNumber": "<string>",
      "BankAccountName": "<string>",
      "Details": "<string>",
      "Code": "<string>",
      "Reference": "<string>"
    },
    "Balances": {
      "AccountsReceivable": {
        "Outstanding": {
          "value": "<Error: Too many levels of nesting to fake this schema>"
        },
        "Overdue": {
          "value": "<Error: Too many levels of nesting to fake this schema>"
        }
      },
      "AccountsPayable": {
        "Outstanding": {
          "value": "<Error: Too many levels of nesting to fake this schema>"
        },
        "Overdue": {
          "value": "<Error: Too many levels of nesting to fake this schema>"
        }
      }
    },
    "Attachments": [
      {
        "AttachmentID": "<uuid>",
        "FileName": "<string>",
        "Url": "<string>",
        "MimeType": "<string>",
        "ContentLength": "<integer>",
        "IncludeOnline": "<boolean>"
      },
      {
        "AttachmentID": "<uuid>",
        "FileName": "<string>",
        "Url": "<string>",
        "MimeType": "<string>",
        "ContentLength": "<integer>",
        "IncludeOnline": "<boolean>"
      }
    ],
    "HasAttachments": "false",
    "ValidationErrors": [
      {
        "Message": "<string>"
      },
      {
        "Message": "<string>"
      }
    ],
    "HasValidationErrors": "false",
    "StatusAttributeString": "<string>"
  },
  "LineItems": [
    {
      "LineItemID": "<uuid>",
      "Description": "<string>",
      "Quantity": "<double>",
      "UnitAmount": "<double>",
      "ItemCode": "<string>",
      "AccountCode": "<string>",
      "TaxType": "<string>",
      "TaxAmount": "<double>",
      "LineAmount": "<double>",
      "Tracking": [
        {
          "TrackingCategoryID": {
            "value": "<Error: Too many levels of nesting to fake this schema>"
          },
          "TrackingOptionID": {
            "value": "<Error: Too many levels of nesting to fake this schema>"
          },
          "Name": {
            "value": "<Error: Too many levels of nesting to fake this schema>"
          },
          "Option": {
            "value": "<Error: Too many levels of nesting to fake this schema>"
          }
        },
        {
          "TrackingCategoryID": {
            "value": "<Error: Too many levels of nesting to fake this schema>"
          },
          "TrackingOptionID": {
            "value": "<Error: Too many levels of nesting to fake this schema>"
          },
          "Name": {
            "value": "<Error: Too many levels of nesting to fake this schema>"
          },
          "Option": {
            "value": "<Error: Too many levels of nesting to fake this schema>"
          }
        }
      ],
      "DiscountRate": "<double>",
      "DiscountAmount": "<double>",
      "RepeatingInvoiceID": "<uuid>"
    },
    {
      "LineItemID": "<uuid>",
      "Description": "<string>",
      "Quantity": "<double>",
      "UnitAmount": "<double>",
      "ItemCode": "<string>",
      "AccountCode": "<string>",
      "TaxType": "<string>",
      "TaxAmount": "<double>",
      "LineAmount": "<double>",
      "Tracking": [
        {
          "TrackingCategoryID": {
            "value": "<Error: Too many levels of nesting to fake this schema>"
          },
          "TrackingOptionID": {
            "value": "<Error: Too many levels of nesting to fake this schema>"
          },
          "Name": {
            "value": "<Error: Too many levels of nesting to fake this schema>"
          },
          "Option": {
            "value": "<Error: Too many levels of nesting to fake this schema>"
          }
        },
        {
          "TrackingCategoryID": {
            "value": "<Error: Too many levels of nesting to fake this schema>"
          },
          "TrackingOptionID": {
            "value": "<Error: Too many levels of nesting to fake this schema>"
          },
          "Name": {
            "value": "<Error: Too many levels of nesting to fake this schema>"
          },
          "Option": {
            "value": "<Error: Too many levels of nesting to fake this schema>"
          }
        }
      ],
      "DiscountRate": "<double>",
      "DiscountAmount": "<double>",
      "RepeatingInvoiceID": "<uuid>"
    }
  ],
  "Date": "<string>",
  "DateString": "<string>",
  "ExpiryDate": "<string>",
  "ExpiryDateString": "<string>",
  "Status": "<string>",
  "CurrencyCode": "<string>",
  "CurrencyRate": "<double>",
  "Title": "<string>",
  "Summary": "<string>",
  "BrandingThemeID": "<uuid>",
  "LineAmountTypes": "<string>",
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

