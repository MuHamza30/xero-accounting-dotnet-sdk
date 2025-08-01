
# Purchase Order

## Structure

`PurchaseOrder`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Contact` | [`Contact4`](../../doc/models/contact-4.md) | Required | - |
| `LineItems` | [`List<LineItem4>`](../../doc/models/line-item-4.md) | Required | - |
| `Date` | `string` | Required | - |
| `DeliveryDate` | `string` | Required | - |
| `LineAmountTypes` | `string` | Required | - |
| `PurchaseOrderNumber` | `string` | Required | - |
| `Reference` | `string` | Required | - |
| `BrandingThemeID` | `string` | Required | - |
| `CurrencyCode` | `string` | Required | - |
| `Status` | `string` | Required | - |
| `SentToContact` | `string` | Required | - |
| `DeliveryAddress` | `string` | Required | - |
| `AttentionTo` | `string` | Required | - |
| `Telephone` | `string` | Required | - |
| `DeliveryInstructions` | `string` | Required | - |
| `ExpectedArrivalDate` | `string` | Required | - |
| `PurchaseOrderID` | `string` | Required | - |
| `CurrencyRate` | `string` | Required | - |
| `StatusAttributeString` | `string` | Required | - |
| `ValidationErrors` | [`List<ValidationError>`](../../doc/models/validation-error.md) | Required | - |
| `Warnings` | [`List<Warning3>`](../../doc/models/warning-3.md) | Required | - |
| `Attachments` | [`List<Attachment3>`](../../doc/models/attachment-3.md) | Required | - |

## Example (as JSON)

```json
{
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
  "DeliveryDate": "<string>",
  "LineAmountTypes": "<string>",
  "PurchaseOrderNumber": "<string>",
  "Reference": "<string>",
  "BrandingThemeID": "<uuid>",
  "CurrencyCode": "<string>",
  "Status": "<string>",
  "SentToContact": "<boolean>",
  "DeliveryAddress": "<string>",
  "AttentionTo": "<string>",
  "Telephone": "<string>",
  "DeliveryInstructions": "<string>",
  "ExpectedArrivalDate": "<string>",
  "PurchaseOrderID": "<uuid>",
  "CurrencyRate": "<double>",
  "StatusAttributeString": "<string>",
  "ValidationErrors": [
    {
      "Message": "<string>"
    },
    {
      "Message": "<string>"
    }
  ],
  "Warnings": [
    {
      "Message": "<string>"
    },
    {
      "Message": "<string>"
    }
  ],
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
  ]
}
```

