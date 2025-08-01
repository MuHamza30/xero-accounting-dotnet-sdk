# Tax Rates

```csharp
TaxRatesController taxRatesController = client.TaxRatesController;
```

## Class Name

`TaxRatesController`

## Methods

* [Allows You to Retrieve Tax Rates](../../doc/controllers/tax-rates.md#allows-you-to-retrieve-tax-rates)
* [Allows You to Create One or More Tax Rates](../../doc/controllers/tax-rates.md#allows-you-to-create-one-or-more-tax-rates)
* [Allows You to Update Tax Rates](../../doc/controllers/tax-rates.md#allows-you-to-update-tax-rates)


# Allows You to Retrieve Tax Rates

```csharp
AllowsYouToRetrieveTaxRatesAsync(
    string mWhere,
    string order,
    string taxType,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `mWhere` | `string` | Query, Required | Filter by an any element |
| `order` | `string` | Query, Required | Order by an any element |
| `taxType` | `string` | Query, Required | Filter by tax type |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string mWhere = "<string>";
string order = "<string>";
string taxType = "<string>";
string xeroTenantId = "<string>";
try
{
    string result = await taxRatesController.AllowsYouToRetrieveTaxRatesAsync(
        mWhere,
        order,
        taxType,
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
"\"{ \\\"Id\\\": \\\"455d494d-9706-465b-b584-7086ca406b27\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1555086839841)\\\\/\\\", \\\"TaxRates\\\": [ { \\\"Name\\\": \\\"15% GST on Expenses\\\", \\\"TaxType\\\": \\\"INPUT2\\\", \\\"ReportTaxType\\\": \\\"INPUT\\\", \\\"CanApplyToAssets\\\": true, \\\"CanApplyToEquity\\\": true, \\\"CanApplyToExpenses\\\": true, \\\"CanApplyToLiabilities\\\": true, \\\"CanApplyToRevenue\\\": false, \\\"DisplayTaxRate\\\": 15.0000, \\\"EffectiveRate\\\": 15.0000, \\\"Status\\\": \\\"ACTIVE\\\", \\\"TaxComponents\\\": [ { \\\"Name\\\": \\\"GST\\\", \\\"Rate\\\": 15.0000, \\\"IsCompound\\\": false, \\\"IsNonRecoverable\\\": false } ] }, { \\\"Name\\\": \\\"15% GST on Income\\\", \\\"TaxType\\\": \\\"OUTPUT2\\\", \\\"ReportTaxType\\\": \\\"OUTPUT\\\", \\\"CanApplyToAssets\\\": true, \\\"CanApplyToEquity\\\": true, \\\"CanApplyToExpenses\\\": false, \\\"CanApplyToLiabilities\\\": true, \\\"CanApplyToRevenue\\\": true, \\\"DisplayTaxRate\\\": 15.0000, \\\"EffectiveRate\\\": 15.0000, \\\"Status\\\": \\\"ACTIVE\\\", \\\"TaxComponents\\\": [ { \\\"Name\\\": \\\"GST\\\", \\\"Rate\\\": 15.0000, \\\"IsCompound\\\": false, \\\"IsNonRecoverable\\\": false } ] }, { \\\"Name\\\": \\\"GST on Imports\\\", \\\"TaxType\\\": \\\"GSTONIMPORTS\\\", \\\"ReportTaxType\\\": \\\"GSTONIMPORTS\\\", \\\"CanApplyToAssets\\\": false, \\\"CanApplyToEquity\\\": false, \\\"CanApplyToExpenses\\\": false, \\\"CanApplyToLiabilities\\\": true, \\\"CanApplyToRevenue\\\": false, \\\"DisplayTaxRate\\\": 0.0000, \\\"EffectiveRate\\\": 0.0000, \\\"Status\\\": \\\"ACTIVE\\\", \\\"TaxComponents\\\": [ { \\\"Name\\\": \\\"GST\\\", \\\"Rate\\\": 0.0000, \\\"IsCompound\\\": false, \\\"IsNonRecoverable\\\": false } ] }, { \\\"Name\\\": \\\"No GST\\\", \\\"TaxType\\\": \\\"NONE\\\", \\\"ReportTaxType\\\": \\\"NONE\\\", \\\"CanApplyToAssets\\\": true, \\\"CanApplyToEquity\\\": true, \\\"CanApplyToExpenses\\\": true, \\\"CanApplyToLiabilities\\\": true, \\\"CanApplyToRevenue\\\": true, \\\"DisplayTaxRate\\\": 0.0000, \\\"EffectiveRate\\\": 0.0000, \\\"Status\\\": \\\"ACTIVE\\\", \\\"TaxComponents\\\": [ { \\\"Name\\\": \\\"GST\\\", \\\"Rate\\\": 0.0000, \\\"IsCompound\\\": false, \\\"IsNonRecoverable\\\": false } ] }, { \\\"Name\\\": \\\"Zero Rated\\\", \\\"TaxType\\\": \\\"ZERORATED\\\", \\\"ReportTaxType\\\": \\\"OUTPUT\\\", \\\"CanApplyToAssets\\\": false, \\\"CanApplyToEquity\\\": false, \\\"CanApplyToExpenses\\\": false, \\\"CanApplyToLiabilities\\\": true, \\\"CanApplyToRevenue\\\": true, \\\"DisplayTaxRate\\\": 0.0000, \\\"EffectiveRate\\\": 0.0000, \\\"Status\\\": \\\"ACTIVE\\\", \\\"TaxComponents\\\": [ { \\\"Name\\\": \\\"GST\\\", \\\"Rate\\\": 0.0000, \\\"IsCompound\\\": false, \\\"IsNonRecoverable\\\": false } ] } ] }\""
```


# Allows You to Create One or More Tax Rates

```csharp
AllowsYouToCreateOneOrMoreTaxRatesAsync(
    string xeroTenantId,
    Models.AllowsYouToCreateOneOrMoreTaxRatesRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | [`AllowsYouToCreateOneOrMoreTaxRatesRequest`](../../doc/models/allows-you-to-create-one-or-more-tax-rates-request.md) | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
string xeroTenantId = "<string>";
AllowsYouToCreateOneOrMoreTaxRatesRequest body = new AllowsYouToCreateOneOrMoreTaxRatesRequest
{
    TaxRates = new List<TaxRate>
    {
        new TaxRate
        {
            Name = "<string>",
            TaxType = "<string>",
            TaxComponents = new List<TaxComponent>
            {
                new TaxComponent
                {
                    Name = "<string>",
                    Rate = "<double>",
                    IsCompound = "<boolean>",
                    IsNonRecoverable = "<boolean>",
                },
                new TaxComponent
                {
                    Name = "<string>",
                    Rate = "<double>",
                    IsCompound = "<boolean>",
                    IsNonRecoverable = "<boolean>",
                },
            },
            Status = "<string>",
            ReportTaxType = "<string>",
        },
        new TaxRate
        {
            Name = "<string>",
            TaxType = "<string>",
            TaxComponents = new List<TaxComponent>
            {
                new TaxComponent
                {
                    Name = "<string>",
                    Rate = "<double>",
                    IsCompound = "<boolean>",
                    IsNonRecoverable = "<boolean>",
                },
                new TaxComponent
                {
                    Name = "<string>",
                    Rate = "<double>",
                    IsCompound = "<boolean>",
                    IsNonRecoverable = "<boolean>",
                },
            },
            Status = "<string>",
            ReportTaxType = "<string>",
        },
    },
};

try
{
    string result = await taxRatesController.AllowsYouToCreateOneOrMoreTaxRatesAsync(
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
"\"{ \\\"Id\\\": \\\"9d2c5e56-fab4-450b-a5ff-d47409508eab\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1555086839080)\\\\/\\\", \\\"TaxRates\\\": [ { \\\"Name\\\": \\\"SDKTax29067\\\", \\\"TaxType\\\": \\\"TAX002\\\", \\\"ReportTaxType\\\": \\\"INPUT\\\", \\\"CanApplyToAssets\\\": true, \\\"CanApplyToEquity\\\": true, \\\"CanApplyToExpenses\\\": true, \\\"CanApplyToLiabilities\\\": true, \\\"CanApplyToRevenue\\\": false, \\\"DisplayTaxRate\\\": 2.2500, \\\"EffectiveRate\\\": 2.2500, \\\"Status\\\": \\\"ACTIVE\\\", \\\"TaxComponents\\\": [ { \\\"Name\\\": \\\"State Tax\\\", \\\"Rate\\\": 2.2500, \\\"IsCompound\\\": false, \\\"IsNonRecoverable\\\": false } ] } ] }\""
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`AFailedRequestDueToValidationErrorException`](../../doc/models/a-failed-request-due-to-validation-error-exception.md) |


# Allows You to Update Tax Rates

```csharp
AllowsYouToUpdateTaxRatesAsync(
    string xeroTenantId,
    Models.AllowsYouToUpdateTaxRatesRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | [`AllowsYouToUpdateTaxRatesRequest`](../../doc/models/allows-you-to-update-tax-rates-request.md) | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
string xeroTenantId = "<string>";
AllowsYouToUpdateTaxRatesRequest body = new AllowsYouToUpdateTaxRatesRequest
{
    TaxRates = new List<TaxRate>
    {
        new TaxRate
        {
            Name = "<string>",
            TaxType = "<string>",
            TaxComponents = new List<TaxComponent>
            {
                new TaxComponent
                {
                    Name = "<string>",
                    Rate = "<double>",
                    IsCompound = "<boolean>",
                    IsNonRecoverable = "<boolean>",
                },
                new TaxComponent
                {
                    Name = "<string>",
                    Rate = "<double>",
                    IsCompound = "<boolean>",
                    IsNonRecoverable = "<boolean>",
                },
            },
            Status = "<string>",
            ReportTaxType = "<string>",
        },
        new TaxRate
        {
            Name = "<string>",
            TaxType = "<string>",
            TaxComponents = new List<TaxComponent>
            {
                new TaxComponent
                {
                    Name = "<string>",
                    Rate = "<double>",
                    IsCompound = "<boolean>",
                    IsNonRecoverable = "<boolean>",
                },
                new TaxComponent
                {
                    Name = "<string>",
                    Rate = "<double>",
                    IsCompound = "<boolean>",
                    IsNonRecoverable = "<boolean>",
                },
            },
            Status = "<string>",
            ReportTaxType = "<string>",
        },
    },
};

try
{
    string result = await taxRatesController.AllowsYouToUpdateTaxRatesAsync(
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
"\"{ \\\"Id\\\": \\\"12f4c453-2e25-41aa-a52f-6faaf6c05832\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1555086839658)\\\\/\\\", \\\"TaxRates\\\": [ { \\\"Name\\\": \\\"SDKTax29067\\\", \\\"TaxType\\\": \\\"TAX002\\\", \\\"ReportTaxType\\\": \\\"INPUT\\\", \\\"CanApplyToAssets\\\": true, \\\"CanApplyToEquity\\\": true, \\\"CanApplyToExpenses\\\": true, \\\"CanApplyToLiabilities\\\": true, \\\"CanApplyToRevenue\\\": false, \\\"DisplayTaxRate\\\": 2.2500, \\\"EffectiveRate\\\": 2.2500, \\\"Status\\\": \\\"DELETED\\\", \\\"TaxComponents\\\": [ { \\\"Name\\\": \\\"State Tax\\\", \\\"Rate\\\": 2.2500, \\\"IsCompound\\\": false, \\\"IsNonRecoverable\\\": false } ] } ] }\""
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`AFailedRequestDueToValidationErrorException`](../../doc/models/a-failed-request-due-to-validation-error-exception.md) |

