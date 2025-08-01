
# Allows You to Update a Contact Group Request

## Structure

`AllowsYouToUpdateAContactGroupRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ContactGroups` | [`List<ContactGroup>`](../../doc/models/contact-group.md) | Required | - |

## Example (as JSON)

```json
{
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
  ]
}
```

