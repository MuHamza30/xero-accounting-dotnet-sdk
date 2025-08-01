
# Allows You to Create a History Record for a Payment Request

## Structure

`AllowsYouToCreateAHistoryRecordForAPaymentRequest`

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

