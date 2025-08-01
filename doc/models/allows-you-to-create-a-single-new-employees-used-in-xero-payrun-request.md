
# Allows You to Create a Single New Employees Used in Xero Payrun Request

## Structure

`AllowsYouToCreateASingleNewEmployeesUsedInXeroPayrunRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Employees` | [`List<Employee>`](../../doc/models/employee.md) | Required | - |

## Example (as JSON)

```json
{
  "Employees": [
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
    },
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
  ]
}
```

