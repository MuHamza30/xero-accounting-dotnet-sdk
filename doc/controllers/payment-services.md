# Payment Services

```csharp
PaymentServicesController paymentServicesController = client.PaymentServicesController;
```

## Class Name

`PaymentServicesController`

## Methods

* [Allows You to Retrieve the Payment Services for a Branding Theme](../../doc/controllers/payment-services.md#allows-you-to-retrieve-the-payment-services-for-a-branding-theme)
* [Allow for the Creation of New Custom Payment Service for Specified Branding Theme](../../doc/controllers/payment-services.md#allow-for-the-creation-of-new-custom-payment-service-for-specified-branding-theme)
* [Allows You to Retrieve Payment Services](../../doc/controllers/payment-services.md#allows-you-to-retrieve-payment-services)
* [Allows You to Create Payment Services](../../doc/controllers/payment-services.md#allows-you-to-create-payment-services)


# Allows You to Retrieve the Payment Services for a Branding Theme

```csharp
AllowsYouToRetrieveThePaymentServicesForABrandingThemeAsync(
    string brandingThemeID,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `brandingThemeID` | `string` | Template, Required | (Required) Unique identifier for a Branding Theme |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string brandingThemeID = "<uuid>";
string xeroTenantId = "<string>";
try
{
    string result = await paymentServicesController.AllowsYouToRetrieveThePaymentServicesForABrandingThemeAsync(
        brandingThemeID,
        xeroTenantId
    );
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```

## Example Response

```
"\"{ \\\"Id\\\": \\\"bfd5adbe-0e92-48f0-8c5a-39072f6c4ed3\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Xero API Partner\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1551139339419)\\\\/\\\", \\\"PaymentServices\\\": [ { \\\"PaymentServiceID\\\": \\\"8cc53aa4-ae01-45b9-b06c-69c42eeae61f\\\", \\\"PaymentServiceName\\\": \\\"Buzz Lightyear\\\", \\\"PaymentServiceType\\\": \\\"PayPal\\\" }, { \\\"PaymentServiceID\\\": \\\"dede7858-14e3-4a46-bf95-4d4cc491e645\\\", \\\"PaymentServiceName\\\": \\\"ACME Payment\\\", \\\"PaymentServiceUrl\\\": \\\"https://www.payupnow.com/\\\", \\\"PaymentServiceType\\\": \\\"Custom\\\", \\\"PayNowText\\\": \\\"Pay Now\\\" } ] }\""
```


# Allow for the Creation of New Custom Payment Service for Specified Branding Theme

```csharp
AllowForTheCreationOfNewCustomPaymentServiceForSpecifiedBrandingThemeAsync(
    string brandingThemeID,
    string xeroTenantId,
    Models.AllowForTheCreationOfNewCustomPaymentServiceForSpecifiedBrandingThemeRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `brandingThemeID` | `string` | Template, Required | (Required) Unique identifier for a Branding Theme |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | [`AllowForTheCreationOfNewCustomPaymentServiceForSpecifiedBrandingThemeRequest`](../../doc/models/allow-for-the-creation-of-new-custom-payment-service-for-specified-branding-theme-request.md) | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
string brandingThemeID = "<uuid>";
string xeroTenantId = "<string>";
AllowForTheCreationOfNewCustomPaymentServiceForSpecifiedBrandingThemeRequest body = new AllowForTheCreationOfNewCustomPaymentServiceForSpecifiedBrandingThemeRequest
{
    PaymentServiceID = "<uuid>",
    PaymentServiceName = "<string>",
    PaymentServiceUrl = "<string>",
    PayNowText = "<string>",
    PaymentServiceType = "<string>",
    ValidationErrors = new List<ValidationError>
    {
        new ValidationError
        {
            Message = "<string>",
        },
        new ValidationError
        {
            Message = "<string>",
        },
    },
};

try
{
    string result = await paymentServicesController.AllowForTheCreationOfNewCustomPaymentServiceForSpecifiedBrandingThemeAsync(
        brandingThemeID,
        xeroTenantId,
        body
    );
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```

## Example Response

```
"\"{   \\\"Id\\\": \\\"918feecb-067a-4ed9-841b-571c04eaada3\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Xero API Partner\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1551139338915)\\\\/\\\", \\\"PaymentServices\\\": [   {   \\\"PaymentServiceID\\\": \\\"00000000-0000-0000-0000-000000000000\\\", \\\"PaymentServiceName\\\": \\\"ACME Payments\\\", \\\"PaymentServiceUrl\\\": \\\"https://www.payupnow.com/\\\", \\\"PaymentServiceType\\\": \\\"Custom\\\", \\\"PayNowText\\\": \\\"Pay Now\\\" } ] }\""
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`AFailedRequestDueToValidationErrorException`](../../doc/models/a-failed-request-due-to-validation-error-exception.md) |


# Allows You to Retrieve Payment Services

```csharp
AllowsYouToRetrievePaymentServicesAsync(
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string xeroTenantId = "<string>";
try
{
    string result = await paymentServicesController.AllowsYouToRetrievePaymentServicesAsync(xeroTenantId);
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```

## Example Response

```
"\"{ \\\"Id\\\": \\\"ab82a7dd-5070-4e82-b841-0af52909fe04\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1552488713171)\\\\/\\\", \\\"PaymentServices\\\": [ { \\\"PaymentServiceID\\\": \\\"54b3b4f6-0443-4fba-bcd1-61ec0c35ca55\\\", \\\"PaymentServiceName\\\": \\\"PayUpNow\\\", \\\"PaymentServiceUrl\\\": \\\"https://www.payupnow.com/\\\", \\\"PaymentServiceType\\\": \\\"Custom\\\", \\\"PayNowText\\\": \\\"Time To Pay\\\" } ] }\""
```


# Allows You to Create Payment Services

```csharp
AllowsYouToCreatePaymentServicesAsync(
    string xeroTenantId,
    Models.AllowsYouToCreatePaymentServicesRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | [`AllowsYouToCreatePaymentServicesRequest`](../../doc/models/allows-you-to-create-payment-services-request.md) | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
string xeroTenantId = "<string>";
AllowsYouToCreatePaymentServicesRequest body = new AllowsYouToCreatePaymentServicesRequest
{
    PaymentServices = new List<PaymentService>
    {
        new PaymentService
        {
            PaymentServiceID = "<uuid>",
            PaymentServiceName = "<string>",
            PaymentServiceUrl = "<string>",
            PayNowText = "<string>",
            PaymentServiceType = "<string>",
            ValidationErrors = new List<ValidationError>
            {
                new ValidationError
                {
                    Message = "<string>",
                },
                new ValidationError
                {
                    Message = "<string>",
                },
            },
        },
        new PaymentService
        {
            PaymentServiceID = "<uuid>",
            PaymentServiceName = "<string>",
            PaymentServiceUrl = "<string>",
            PayNowText = "<string>",
            PaymentServiceType = "<string>",
            ValidationErrors = new List<ValidationError>
            {
                new ValidationError
                {
                    Message = "<string>",
                },
                new ValidationError
                {
                    Message = "<string>",
                },
            },
        },
    },
};

try
{
    string result = await paymentServicesController.AllowsYouToCreatePaymentServicesAsync(
        xeroTenantId,
        body
    );
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```

## Example Response

```
"\"{ \\\"Id\\\": \\\"7ed8b3c0-2155-49ee-a583-f2dce6607dfb\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1552488712813)\\\\/\\\", \\\"PaymentServices\\\": [ { \\\"PaymentServiceID\\\": \\\"54b3b4f6-0443-4fba-bcd1-61ec0c35ca55\\\", \\\"PaymentServiceName\\\": \\\"PayUpNow\\\", \\\"PaymentServiceUrl\\\": \\\"https://www.payupnow.com/\\\", \\\"PaymentServiceType\\\": \\\"Custom\\\", \\\"PayNowText\\\": \\\"Time To Pay\\\", \\\"ValidationErrors\\\": [ { \\\"Message\\\": \\\"Payment service could not be found\\\" } ] } ] }\""
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`AFailedRequestDueToValidationErrorException`](../../doc/models/a-failed-request-due-to-validation-error-exception.md) |

