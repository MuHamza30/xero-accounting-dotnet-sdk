
# Line Item 4

## Structure

`LineItem4`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `LineItemID` | `string` | Required | - |
| `Description` | `string` | Required | - |
| `Quantity` | `string` | Required | - |
| `UnitAmount` | `string` | Required | - |
| `ItemCode` | `string` | Required | - |
| `AccountCode` | `string` | Required | - |
| `TaxType` | `string` | Required | - |
| `TaxAmount` | `string` | Required | - |
| `LineAmount` | `string` | Required | - |
| `Tracking` | [`List<Tracking>`](../../doc/models/tracking.md) | Required | - |
| `DiscountRate` | `string` | Required | - |
| `DiscountAmount` | `string` | Required | - |
| `RepeatingInvoiceID` | `string` | Required | - |

## Example (as JSON)

```json
{
  "LineItemID": "<uuid>",
  "Description": "<string>",
  "Quantity": "<double>",
  "UnitAmount": "<double>",
  "ItemCode": "<string>",
  "AccountCode": "<string>",
  "TaxType": "<string>",
  "TaxAmount": "<double>",
  "LineAmount": "<double>",
  "Tracking": [
    {
      "TrackingCategoryID": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "TrackingOptionID": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "Name": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "Option": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      }
    },
    {
      "TrackingCategoryID": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "TrackingOptionID": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "Name": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "Option": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      }
    }
  ],
  "DiscountRate": "<double>",
  "DiscountAmount": "<double>",
  "RepeatingInvoiceID": "<uuid>"
}
```

