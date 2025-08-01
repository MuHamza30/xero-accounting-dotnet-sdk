
# Contact 4

## Structure

`Contact4`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ContactID` | `string` | Required | - |
| `ContactNumber` | `string` | Required | - |
| `AccountNumber` | `string` | Required | - |
| `ContactStatus` | `string` | Required | - |
| `Name` | `string` | Required | - |
| `FirstName` | `string` | Required | - |
| `LastName` | `string` | Required | - |
| `EmailAddress` | `string` | Required | - |
| `SkypeUserName` | `string` | Required | - |
| `ContactPersons` | [`List<ContactPerson>`](../../doc/models/contact-person.md) | Required | - |
| `BankAccountDetails` | `string` | Required | - |
| `TaxNumber` | `string` | Required | - |
| `AccountsReceivableTaxType` | `string` | Required | - |
| `AccountsPayableTaxType` | `string` | Required | - |
| `Addresses` | [`List<Address>`](../../doc/models/address.md) | Required | - |
| `Phones` | [`List<Phone>`](../../doc/models/phone.md) | Required | - |
| `IsSupplier` | `string` | Required | - |
| `IsCustomer` | `string` | Required | - |
| `DefaultCurrency` | `string` | Required | - |
| `XeroNetworkKey` | `string` | Required | - |
| `SalesDefaultAccountCode` | `string` | Required | - |
| `PurchasesDefaultAccountCode` | `string` | Required | - |
| `SalesTrackingCategories` | [`List<SalesTrackingCategory>`](../../doc/models/sales-tracking-category.md) | Required | - |
| `PurchasesTrackingCategories` | [`List<PurchasesTrackingCategory>`](../../doc/models/purchases-tracking-category.md) | Required | - |
| `TrackingCategoryName` | `string` | Required | - |
| `TrackingCategoryOption` | `string` | Required | - |
| `PaymentTerms` | [`PaymentTerms`](../../doc/models/payment-terms.md) | Required | - |
| `ContactGroups` | [`List<ContactGroup>`](../../doc/models/contact-group.md) | Required | - |
| `BrandingTheme` | [`BrandingTheme`](../../doc/models/branding-theme.md) | Required | - |
| `BatchPayments` | [`BatchPayments`](../../doc/models/batch-payments.md) | Required | - |
| `Balances` | [`Balances`](../../doc/models/balances.md) | Required | - |
| `Attachments` | [`List<Attachment3>`](../../doc/models/attachment-3.md) | Required | - |
| `HasAttachments` | `string` | Required | - |
| `ValidationErrors` | [`List<ValidationError>`](../../doc/models/validation-error.md) | Required | - |
| `HasValidationErrors` | `string` | Required | - |
| `StatusAttributeString` | `string` | Required | - |

## Example (as JSON)

```json
{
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
}
```

