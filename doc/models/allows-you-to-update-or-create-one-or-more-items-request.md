
# Allows You to Update or Create One or More Items Request

## Structure

`AllowsYouToUpdateOrCreateOneOrMoreItemsRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Items` | [`List<Item>`](../../doc/models/item.md) | Required | - |

## Example (as JSON)

```json
{
  "Items": [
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
    },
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
  ]
}
```

