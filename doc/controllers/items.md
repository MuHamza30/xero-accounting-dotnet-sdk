# Items

```csharp
ItemsController itemsController = client.ItemsController;
```

## Class Name

`ItemsController`

## Methods

* [Allows You to Retrieve Any Items](../../doc/controllers/items.md#allows-you-to-retrieve-any-items)
* [Allows You to Create One or More Items](../../doc/controllers/items.md#allows-you-to-create-one-or-more-items)
* [Allows You to Update or Create One or More Items](../../doc/controllers/items.md#allows-you-to-update-or-create-one-or-more-items)


# Allows You to Retrieve Any Items

```csharp
AllowsYouToRetrieveAnyItemsAsync(
    string mWhere,
    string order,
    string unitdp,
    string ifModifiedSince,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `mWhere` | `string` | Query, Required | Filter by an any element |
| `order` | `string` | Query, Required | Order by an any element |
| `unitdp` | `string` | Query, Required | e.g. unitdp=4 – (Unit Decimal Places) You can opt in to use four decimal places for unit amounts |
| `ifModifiedSince` | `string` | Header, Required | Only records created or modified since this timestamp will be returned |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string mWhere = "<string>";
string order = "<string>";
string unitdp = "<integer>";
string ifModifiedSince = "<dateTime>";
string xeroTenantId = "<string>";
try
{
    string result = await itemsController.AllowsYouToRetrieveAnyItemsAsync(
        mWhere,
        order,
        unitdp,
        ifModifiedSince,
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
"\"{ \\\"Id\\\": \\\"8487e8d7-5fb3-4f02-b949-dec8f1e38182\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1552331874897)\\\\/\\\", \\\"Items\\\": [ { \\\"ItemID\\\": \\\"c8c54d65-f3f2-452d-926e-bf450b12fb07\\\", \\\"Code\\\": \\\"123\\\", \\\"Description\\\": \\\"Guitars Fender Strat\\\", \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1551981476267+0000)\\\\/\\\", \\\"PurchaseDetails\\\": {}, \\\"SalesDetails\\\": { \\\"UnitPrice\\\": 5000.0000, \\\"AccountCode\\\": \\\"200\\\", \\\"TaxType\\\": \\\"OUTPUT2\\\" }, \\\"Name\\\": \\\"Guitars\\\", \\\"IsTrackedAsInventory\\\": false, \\\"IsSold\\\": true, \\\"IsPurchased\\\": false }, { \\\"ItemID\\\": \\\"a4544d51-48f6-441f-a623-99ecbced6ab7\\\", \\\"Code\\\": \\\"abc65591\\\", \\\"Description\\\": \\\"Barfoo\\\", \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1552331873580+0000)\\\\/\\\", \\\"PurchaseDetails\\\": {}, \\\"SalesDetails\\\": {}, \\\"Name\\\": \\\"Hello11350\\\", \\\"IsTrackedAsInventory\\\": false, \\\"IsSold\\\": true, \\\"IsPurchased\\\": true } ] }\""
```


# Allows You to Create One or More Items

```csharp
AllowsYouToCreateOneOrMoreItemsAsync(
    bool summarizeErrors,
    string unitdp,
    string xeroTenantId,
    Models.AllowsYouToCreateOneOrMoreItemsRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `summarizeErrors` | `bool` | Query, Required | If false return 200 OK and mix of successfully created objects and any with validation errors |
| `unitdp` | `string` | Query, Required | e.g. unitdp=4 – (Unit Decimal Places) You can opt in to use four decimal places for unit amounts |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | [`AllowsYouToCreateOneOrMoreItemsRequest`](../../doc/models/allows-you-to-create-one-or-more-items-request.md) | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
bool summarizeErrors = false;
string unitdp = "<integer>";
string xeroTenantId = "<string>";
AllowsYouToCreateOneOrMoreItemsRequest body = new AllowsYouToCreateOneOrMoreItemsRequest
{
    Items = new List<Item>
    {
        new Item
        {
            Code = "<string>",
            InventoryAssetAccountCode = "<string>",
            Name = "<string>",
            IsSold = "<boolean>",
            IsPurchased = "<boolean>",
            Description = "<string>",
            PurchaseDescription = "<string>",
            PurchaseDetails = new PurchaseDetails
            {
                UnitPrice = "<double>",
                AccountCode = "<string>",
                COGSAccountCode = "<string>",
                TaxType = "<string>",
            },
            SalesDetails = new SalesDetails
            {
                UnitPrice = "<double>",
                AccountCode = "<string>",
                COGSAccountCode = "<string>",
                TaxType = "<string>",
            },
            IsTrackedAsInventory = "<boolean>",
            TotalCostPool = "<double>",
            QuantityOnHand = "<double>",
            ItemID = "<uuid>",
            StatusAttributeString = "<string>",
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
        new Item
        {
            Code = "<string>",
            InventoryAssetAccountCode = "<string>",
            Name = "<string>",
            IsSold = "<boolean>",
            IsPurchased = "<boolean>",
            Description = "<string>",
            PurchaseDescription = "<string>",
            PurchaseDetails = new PurchaseDetails
            {
                UnitPrice = "<double>",
                AccountCode = "<string>",
                COGSAccountCode = "<string>",
                TaxType = "<string>",
            },
            SalesDetails = new SalesDetails
            {
                UnitPrice = "<double>",
                AccountCode = "<string>",
                COGSAccountCode = "<string>",
                TaxType = "<string>",
            },
            IsTrackedAsInventory = "<boolean>",
            TotalCostPool = "<double>",
            QuantityOnHand = "<double>",
            ItemID = "<uuid>",
            StatusAttributeString = "<string>",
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
    string result = await itemsController.AllowsYouToCreateOneOrMoreItemsAsync(
        summarizeErrors,
        unitdp,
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
"\"{ \\\"Id\\\": \\\"ae7ef7c8-9024-4d42-8d59-5f26ed3f508b\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1552331871904)\\\\/\\\", \\\"Items\\\": [ { \\\"ItemID\\\": \\\"a4544d51-48f6-441f-a623-99ecbced6ab7\\\", \\\"Code\\\": \\\"abc65591\\\", \\\"Description\\\": \\\"foobar\\\", \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1552331871707)\\\\/\\\", \\\"PurchaseDetails\\\": {}, \\\"SalesDetails\\\": {}, \\\"Name\\\": \\\"Hello11350\\\", \\\"IsTrackedAsInventory\\\": false, \\\"IsSold\\\": true, \\\"IsPurchased\\\": true, \\\"ValidationErrors\\\": [ { \\\"Message\\\": \\\"Price List Item with Code 'abc' already exists\\\" } ] } ] }\""
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`AFailedRequestDueToValidationErrorException`](../../doc/models/a-failed-request-due-to-validation-error-exception.md) |


# Allows You to Update or Create One or More Items

```csharp
AllowsYouToUpdateOrCreateOneOrMoreItemsAsync(
    bool summarizeErrors,
    string unitdp,
    string xeroTenantId,
    Models.AllowsYouToUpdateOrCreateOneOrMoreItemsRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `summarizeErrors` | `bool` | Query, Required | If false return 200 OK and mix of successfully created objects and any with validation errors |
| `unitdp` | `string` | Query, Required | e.g. unitdp=4 – (Unit Decimal Places) You can opt in to use four decimal places for unit amounts |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | [`AllowsYouToUpdateOrCreateOneOrMoreItemsRequest`](../../doc/models/allows-you-to-update-or-create-one-or-more-items-request.md) | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
bool summarizeErrors = false;
string unitdp = "<integer>";
string xeroTenantId = "<string>";
AllowsYouToUpdateOrCreateOneOrMoreItemsRequest body = new AllowsYouToUpdateOrCreateOneOrMoreItemsRequest
{
    Items = new List<Item>
    {
        new Item
        {
            Code = "<string>",
            InventoryAssetAccountCode = "<string>",
            Name = "<string>",
            IsSold = "<boolean>",
            IsPurchased = "<boolean>",
            Description = "<string>",
            PurchaseDescription = "<string>",
            PurchaseDetails = new PurchaseDetails
            {
                UnitPrice = "<double>",
                AccountCode = "<string>",
                COGSAccountCode = "<string>",
                TaxType = "<string>",
            },
            SalesDetails = new SalesDetails
            {
                UnitPrice = "<double>",
                AccountCode = "<string>",
                COGSAccountCode = "<string>",
                TaxType = "<string>",
            },
            IsTrackedAsInventory = "<boolean>",
            TotalCostPool = "<double>",
            QuantityOnHand = "<double>",
            ItemID = "<uuid>",
            StatusAttributeString = "<string>",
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
        new Item
        {
            Code = "<string>",
            InventoryAssetAccountCode = "<string>",
            Name = "<string>",
            IsSold = "<boolean>",
            IsPurchased = "<boolean>",
            Description = "<string>",
            PurchaseDescription = "<string>",
            PurchaseDetails = new PurchaseDetails
            {
                UnitPrice = "<double>",
                AccountCode = "<string>",
                COGSAccountCode = "<string>",
                TaxType = "<string>",
            },
            SalesDetails = new SalesDetails
            {
                UnitPrice = "<double>",
                AccountCode = "<string>",
                COGSAccountCode = "<string>",
                TaxType = "<string>",
            },
            IsTrackedAsInventory = "<boolean>",
            TotalCostPool = "<double>",
            QuantityOnHand = "<double>",
            ItemID = "<uuid>",
            StatusAttributeString = "<string>",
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
    string result = await itemsController.AllowsYouToUpdateOrCreateOneOrMoreItemsAsync(
        summarizeErrors,
        unitdp,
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
"\"{ \\\"Id\\\": \\\"ae7ef7c8-9024-4d42-8d59-5f26ed3f508b\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1552331871904)\\\\/\\\", \\\"Items\\\": [ { \\\"ItemID\\\": \\\"a4544d51-48f6-441f-a623-99ecbced6ab7\\\", \\\"Code\\\": \\\"abc65591\\\", \\\"Description\\\": \\\"foobar\\\", \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1552331871707)\\\\/\\\", \\\"PurchaseDetails\\\": {}, \\\"SalesDetails\\\": {}, \\\"Name\\\": \\\"Hello11350\\\", \\\"IsTrackedAsInventory\\\": false, \\\"IsSold\\\": true, \\\"IsPurchased\\\": true, \\\"ValidationErrors\\\": [ { \\\"Message\\\": \\\"Price List Item with Code 'abc' already exists\\\" } ] } ] }\""
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`AFailedRequestDueToValidationErrorException`](../../doc/models/a-failed-request-due-to-validation-error-exception.md) |

