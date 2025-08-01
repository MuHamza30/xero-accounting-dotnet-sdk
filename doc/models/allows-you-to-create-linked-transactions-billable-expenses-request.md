
# Allows You to Create Linked Transactions Billable Expenses Request

## Structure

`AllowsYouToCreateLinkedTransactionsBillableExpensesRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `SourceTransactionID` | `string` | Required | - |
| `SourceLineItemID` | `string` | Required | - |
| `ContactID` | `string` | Required | - |
| `TargetTransactionID` | `string` | Required | - |
| `TargetLineItemID` | `string` | Required | - |
| `LinkedTransactionID` | `string` | Required | - |
| `Status` | `string` | Required | - |
| `Type` | `string` | Required | - |
| `SourceTransactionTypeCode` | `string` | Required | - |
| `ValidationErrors` | [`List<ValidationError>`](../../doc/models/validation-error.md) | Required | - |

## Example (as JSON)

```json
{
  "SourceTransactionID": "<uuid>",
  "SourceLineItemID": "<uuid>",
  "ContactID": "<uuid>",
  "TargetTransactionID": "<uuid>",
  "TargetLineItemID": "<uuid>",
  "LinkedTransactionID": "<uuid>",
  "Status": "<string>",
  "Type": "<string>",
  "SourceTransactionTypeCode": "<string>",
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

