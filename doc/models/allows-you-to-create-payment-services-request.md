
# Allows You to Create Payment Services Request

## Structure

`AllowsYouToCreatePaymentServicesRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PaymentServices` | [`List<PaymentService>`](../../doc/models/payment-service.md) | Required | - |

## Example (as JSON)

```json
{
  "PaymentServices": [
    {
      "PaymentServiceID": "<uuid>",
      "PaymentServiceName": "<string>",
      "PaymentServiceUrl": "<string>",
      "PayNowText": "<string>",
      "PaymentServiceType": "<string>",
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
      "PaymentServiceID": "<uuid>",
      "PaymentServiceName": "<string>",
      "PaymentServiceUrl": "<string>",
      "PayNowText": "<string>",
      "PaymentServiceType": "<string>",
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

