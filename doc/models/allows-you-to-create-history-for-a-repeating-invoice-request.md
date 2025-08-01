
# Allows You to Create History for a Repeating Invoice Request

## Structure

`AllowsYouToCreateHistoryForARepeatingInvoiceRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `HistoryRecords` | [`List<HistoryRecord>`](../../doc/models/history-record.md) | Required | - |

## Example (as JSON)

```json
{
  "HistoryRecords": [
    {
      "Details": "<string>",
      "Changes": "<string>",
      "User": "<string>"
    },
    {
      "Details": "<string>",
      "Changes": "<string>",
      "User": "<string>"
    }
  ]
}
```

