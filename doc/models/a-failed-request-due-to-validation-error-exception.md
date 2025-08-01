
# A Failed Request Due to Validation Error Exception

## Structure

`AFailedRequestDueToValidationErrorException`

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
  "ErrorNumber": -99063148,
  "Type": "aliquip velit",
  "Message": "nostrud Ut ",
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
      "BatchPaymentID": "7bf1eeed-e86a-79b2-6b54-1fc8f46c3474",
      "BankTransactionID": "b82936b4-c38b-3017-1732-2fd61cd6ffa8",
      "CreditNoteID": "4a4111a0-64b0-4311-87c8-54929764184e",
      "ContactID": "9e1a9747-ddc9-d7b8-b5c1-017db450d882",
      "InvoiceID": "9946e1cc-f553-e30f-7189-32eb6c6464e8",
      "ItemID": "urn:uuid:a184c79d-da43-dadb-e5e6-eae5921d9af6",
      "PurchaseOrderID": "urn:uuid:b8a104b2-e7a9-4a01-7107-543ac5987756"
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
      "BatchPaymentID": "ba01c62d-32a0-979d-b59c-e91e7c25aa62",
      "BankTransactionID": "804e3087-653b-7d90-0b19-b2b1cf0d2a4a",
      "CreditNoteID": "urn:uuid:d76dc943-ca85-5ba2-cca5-42d3a2b1e26a",
      "ContactID": "urn:uuid:7be9e2a3-9665-e3c9-21f4-e9154cec9d7d",
      "InvoiceID": "urn:uuid:a096911c-5aa8-bfd5-9026-a97f96823e50",
      "ItemID": "9883fbd5-cf06-08c7-7c0b-0d19009f9521",
      "PurchaseOrderID": "615a13da-8868-7da5-5071-ed9288d1ca82"
    }
  ]
}
```

