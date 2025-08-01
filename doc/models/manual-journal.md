
# Manual Journal

## Structure

`ManualJournal`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Narration` | `string` | Required | - |
| `JournalLines` | [`List<JournalLine>`](../../doc/models/journal-line.md) | Required | - |
| `Date` | `string` | Required | - |
| `LineAmountTypes` | `string` | Required | - |
| `Status` | `string` | Required | - |
| `Url` | `string` | Required | - |
| `ShowOnCashBasisReports` | `string` | Required | - |
| `ManualJournalID` | `string` | Required | - |
| `StatusAttributeString` | `string` | Required | - |
| `Warnings` | [`List<Warning3>`](../../doc/models/warning-3.md) | Required | - |
| `ValidationErrors` | [`List<ValidationError>`](../../doc/models/validation-error.md) | Required | - |
| `Attachments` | [`List<Attachment3>`](../../doc/models/attachment-3.md) | Required | - |

## Example (as JSON)

```json
{
  "Narration": "<string>",
  "JournalLines": [
    {
      "LineAmount": "<double>",
      "AccountCode": "<string>",
      "AccountID": "<uuid>",
      "Description": "<string>",
      "TaxType": "<string>",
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
          },
          "Status": {
            "value": "<Error: Too many levels of nesting to fake this schema>"
          },
          "Options": {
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
          },
          "Status": {
            "value": "<Error: Too many levels of nesting to fake this schema>"
          },
          "Options": {
            "value": "<Error: Too many levels of nesting to fake this schema>"
          }
        }
      ],
      "IsBlank": "<boolean>"
    },
    {
      "LineAmount": "<double>",
      "AccountCode": "<string>",
      "AccountID": "<uuid>",
      "Description": "<string>",
      "TaxType": "<string>",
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
          },
          "Status": {
            "value": "<Error: Too many levels of nesting to fake this schema>"
          },
          "Options": {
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
          },
          "Status": {
            "value": "<Error: Too many levels of nesting to fake this schema>"
          },
          "Options": {
            "value": "<Error: Too many levels of nesting to fake this schema>"
          }
        }
      ],
      "IsBlank": "<boolean>"
    }
  ],
  "Date": "<string>",
  "LineAmountTypes": "<string>",
  "Status": "<string>",
  "Url": "<string>",
  "ShowOnCashBasisReports": "<boolean>",
  "ManualJournalID": "<uuid>",
  "StatusAttributeString": "<string>",
  "Warnings": [
    {
      "Message": "<string>"
    },
    {
      "Message": "<string>"
    }
  ],
  "ValidationErrors": [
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

