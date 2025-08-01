
# Validation Error Some Data Was Incorrect Returns Response of Type Error Exception

## Structure

`ValidationErrorSomeDataWasIncorrectReturnsResponseOfTypeErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ErrorNumber` | `int` | Required | - |
| `Type` | `string` | Required | - |
| `Message` | `string` | Required | - |
| `Elements` | [`List<Element>`](../../doc/models/element.md) | Required | - |

## Example (as JSON)

```json
{
  "ErrorNumber": 60842756,
  "Type": "fugiat consect",
  "Message": "nulla adipisicing",
  "Elements": [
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
    },
    {
      "ValidationErrors": [
        {
          "Message": "<string>"
        },
        {
          "Message": "<string>"
        }
      ],
      "BatchPaymentID": "90fa0bab-aace-02e5-0975-6cd95434fcce",
      "BankTransactionID": "urn:uuid:c04db133-9874-d828-817e-cd3025102da7",
      "CreditNoteID": "urn:uuid:421b90b1-6353-1c91-112d-d0b34ce69509",
      "ContactID": "ec1e8440-86e0-2e3f-fe2b-50e7ab5fab07",
      "InvoiceID": "43d4b2bd-bc1e-db9d-e0e1-03b6aa6b2a50",
      "ItemID": "urn:uuid:1ad8e67f-e070-b70f-2d94-da8f970e54f7",
      "PurchaseOrderID": "d15684a8-90fb-f026-ba79-c4a2c87fb588"
    }
  ]
}
```

