
# Tax Rate

## Structure

`TaxRate`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Name` | `string` | Required | - |
| `TaxType` | `string` | Required | - |
| `TaxComponents` | [`List<TaxComponent>`](../../doc/models/tax-component.md) | Required | - |
| `Status` | `string` | Required | - |
| `ReportTaxType` | `string` | Required | - |

## Example (as JSON)

```json
{
  "Name": "<string>",
  "TaxType": "<string>",
  "TaxComponents": [
    {
      "Name": "<string>",
      "Rate": "<double>",
      "IsCompound": "<boolean>",
      "IsNonRecoverable": "<boolean>"
    },
    {
      "Name": "<string>",
      "Rate": "<double>",
      "IsCompound": "<boolean>",
      "IsNonRecoverable": "<boolean>"
    }
  ],
  "Status": "<string>",
  "ReportTaxType": "<string>"
}
```

