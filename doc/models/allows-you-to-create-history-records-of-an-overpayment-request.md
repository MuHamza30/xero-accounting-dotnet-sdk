
# Allows You to Create History Records of an Overpayment Request

## Structure

`AllowsYouToCreateHistoryRecordsOfAnOverpaymentRequest`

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

