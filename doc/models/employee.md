
# Employee

## Structure

`Employee`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `EmployeeID` | `string` | Required | - |
| `Status` | `string` | Required | - |
| `FirstName` | `string` | Required | - |
| `LastName` | `string` | Required | - |
| `ExternalLink` | [`ExternalLink`](../../doc/models/external-link.md) | Required | - |
| `StatusAttributeString` | `string` | Required | - |
| `ValidationErrors` | [`List<ValidationError>`](../../doc/models/validation-error.md) | Required | - |

## Example (as JSON)

```json
{
  "EmployeeID": "<uuid>",
  "Status": "<string>",
  "FirstName": "<string>",
  "LastName": "<string>",
  "ExternalLink": {
    "LinkType": "<string>",
    "Url": "<string>",
    "Description": "<string>"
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

