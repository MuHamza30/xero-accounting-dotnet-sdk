
# Element

## Structure

`Element`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ValidationErrors` | [`List<ValidationError>`](../../doc/models/validation-error.md) | Required | - |
| `BatchPaymentID` | `string` | Required | - |
| `BankTransactionID` | `string` | Required | - |
| `CreditNoteID` | `string` | Required | - |
| `ContactID` | `string` | Required | - |
| `InvoiceID` | `string` | Required | - |
| `ItemID` | `string` | Required | - |
| `PurchaseOrderID` | `string` | Required | - |

## Example (as JSON)

```json
{
  "ValidationErrors": [
    {
      "Message": "<string>"
    },
    {
      "Message": "<string>"
    }
  ],
  "BatchPaymentID": "urn:uuid:c2fe4223-38c9-184a-916c-58da5aa5d247",
  "BankTransactionID": "20d7ab67-8127-43d9-97a0-4163c5742af3",
  "CreditNoteID": "urn:uuid:d29154ea-3c37-4a6b-fd19-2723fc9b98f3",
  "ContactID": "urn:uuid:dfb0a21b-1371-da59-e162-81bad05ece94",
  "InvoiceID": "urn:uuid:024cfcb1-b9dc-c056-389a-c795010af046",
  "ItemID": "c03c089b-19a0-07d2-a9cc-11f0f5e39ffa",
  "PurchaseOrderID": "57ba6d86-e367-a361-b05b-0bde04b2a389"
}
```

