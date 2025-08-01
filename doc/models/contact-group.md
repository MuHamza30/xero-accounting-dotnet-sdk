
# Contact Group

## Structure

`ContactGroup`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Name` | `string` | Required | - |
| `Status` | `string` | Required | - |
| `ContactGroupID` | `string` | Required | - |
| `Contacts` | [`List<Contact>`](../../doc/models/contact.md) | Required | - |

## Example (as JSON)

```json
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
```

