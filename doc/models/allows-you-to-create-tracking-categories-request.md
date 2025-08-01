
# Allows You to Create Tracking Categories Request

## Structure

`AllowsYouToCreateTrackingCategoriesRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TrackingCategoryID` | `string` | Required | - |
| `TrackingOptionID` | `string` | Required | - |
| `Name` | `string` | Required | - |
| `Option` | `string` | Required | - |
| `Status` | `string` | Required | - |
| `Options` | [`List<Options3>`](../../doc/models/options-3.md) | Required | - |

## Example (as JSON)

```json
{
  "TrackingCategoryID": "<uuid>",
  "TrackingOptionID": "<uuid>",
  "Name": "<string>",
  "Option": "<string>",
  "Status": "<string>",
  "Options": [
    {
      "TrackingOptionID": "<uuid>",
      "Name": "<string>",
      "Status": "<string>",
      "TrackingCategoryID": "<uuid>"
    },
    {
      "TrackingOptionID": "<uuid>",
      "Name": "<string>",
      "Status": "<string>",
      "TrackingCategoryID": "<uuid>"
    }
  ]
}
```

