
# Item

## Structure

`Item`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Code` | `string` | Required | - |
| `InventoryAssetAccountCode` | `string` | Required | - |
| `Name` | `string` | Required | - |
| `IsSold` | `string` | Required | - |
| `IsPurchased` | `string` | Required | - |
| `Description` | `string` | Required | - |
| `PurchaseDescription` | `string` | Required | - |
| `PurchaseDetails` | [`PurchaseDetails`](../../doc/models/purchase-details.md) | Required | - |
| `SalesDetails` | [`SalesDetails`](../../doc/models/sales-details.md) | Required | - |
| `IsTrackedAsInventory` | `string` | Required | - |
| `TotalCostPool` | `string` | Required | - |
| `QuantityOnHand` | `string` | Required | - |
| `ItemID` | `string` | Required | - |
| `StatusAttributeString` | `string` | Required | - |
| `ValidationErrors` | [`List<ValidationError>`](../../doc/models/validation-error.md) | Required | - |

## Example (as JSON)

```json
{
  "Code": "<string>",
  "InventoryAssetAccountCode": "<string>",
  "Name": "<string>",
  "IsSold": "<boolean>",
  "IsPurchased": "<boolean>",
  "Description": "<string>",
  "PurchaseDescription": "<string>",
  "PurchaseDetails": {
    "UnitPrice": "<double>",
    "AccountCode": "<string>",
    "COGSAccountCode": "<string>",
    "TaxType": "<string>"
  },
  "SalesDetails": {
    "UnitPrice": "<double>",
    "AccountCode": "<string>",
    "COGSAccountCode": "<string>",
    "TaxType": "<string>"
  },
  "IsTrackedAsInventory": "<boolean>",
  "TotalCostPool": "<double>",
  "QuantityOnHand": "<double>",
  "ItemID": "<uuid>",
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
```

