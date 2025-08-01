
# Allows You to Update a Specified Linked Transactions Billable Expenses Request

## Structure

`AllowsYouToUpdateASpecifiedLinkedTransactionsBillableExpensesRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `LinkedTransactions` | [`List<LinkedTransaction>`](../../doc/models/linked-transaction.md) | Required | - |

## Example (as JSON)

```json
{
  "LinkedTransactions": [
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
    },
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
  ]
}
```

