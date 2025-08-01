
# Allow for the Creation of New Custom Payment Service for Specified Branding Theme Request

## Structure

`AllowForTheCreationOfNewCustomPaymentServiceForSpecifiedBrandingThemeRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PaymentServiceID` | `string` | Required | - |
| `PaymentServiceName` | `string` | Required | - |
| `PaymentServiceUrl` | `string` | Required | - |
| `PayNowText` | `string` | Required | - |
| `PaymentServiceType` | `string` | Required | - |
| `ValidationErrors` | [`List<ValidationError>`](../../doc/models/validation-error.md) | Required | - |

## Example (as JSON)

```json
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
```

