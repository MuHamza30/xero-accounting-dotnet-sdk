
# Allows You to Create One or More Tax Rates Request

## Structure

`AllowsYouToCreateOneOrMoreTaxRatesRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TaxRates` | [`List<TaxRate>`](../../doc/models/tax-rate.md) | Required | - |

## Example (as JSON)

```json
{
  "TaxRates": [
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
    },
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
  ]
}
```

