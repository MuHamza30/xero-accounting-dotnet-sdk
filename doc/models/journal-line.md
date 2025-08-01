
# Journal Line

## Structure

`JournalLine`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `LineAmount` | `string` | Required | - |
| `AccountCode` | `string` | Required | - |
| `AccountID` | `string` | Required | - |
| `Description` | `string` | Required | - |
| `TaxType` | `string` | Required | - |
| `Tracking` | [`List<Tracking5>`](../../doc/models/tracking-5.md) | Required | - |
| `IsBlank` | `string` | Required | - |

## Example (as JSON)

```json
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
```

