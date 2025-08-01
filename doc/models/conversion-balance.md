
# Conversion Balance

## Structure

`ConversionBalance`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccountCode` | `string` | Required | - |
| `Balance` | `string` | Required | - |
| `BalanceDetails` | [`List<BalanceDetail>`](../../doc/models/balance-detail.md) | Required | - |

## Example (as JSON)

```json
{
  "AccountCode": "<string>",
  "Balance": "<double>",
  "BalanceDetails": [
    {
      "Balance": "<double>",
      "CurrencyCode": "<string>",
      "CurrencyRate": "<double>"
    },
    {
      "Balance": "<double>",
      "CurrencyCode": "<string>",
      "CurrencyRate": "<double>"
    }
  ]
}
```

