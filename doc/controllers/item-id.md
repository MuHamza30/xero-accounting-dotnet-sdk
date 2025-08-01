# Item ID

```csharp
ItemIDController itemIDController = client.ItemIDController;
```

## Class Name

`ItemIDController`

## Methods

* [Allows You to Retrieve a Specified Item](../../doc/controllers/item-id.md#allows-you-to-retrieve-a-specified-item)
* [Allows You to Update a Specified Item](../../doc/controllers/item-id.md#allows-you-to-update-a-specified-item)
* [Allows You to Delete a Specified Item](../../doc/controllers/item-id.md#allows-you-to-delete-a-specified-item)


# Allows You to Retrieve a Specified Item

```csharp
AllowsYouToRetrieveASpecifiedItemAsync(
    string unitdp,
    string itemID,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `unitdp` | `string` | Query, Required | e.g. unitdp=4 – (Unit Decimal Places) You can opt in to use four decimal places for unit amounts |
| `itemID` | `string` | Template, Required | (Required) Unique identifier for an Item |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string unitdp = "<integer>";
string itemID = "<uuid>";
string xeroTenantId = "<string>";
try
{
    string result = await itemIDController.AllowsYouToRetrieveASpecifiedItemAsync(
        unitdp,
        itemID,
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
"\"{ \\\"Id\\\": \\\"0bbd8a92-9ba7-4711-8040-8d6a609ca7e8\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1552333420160)\\\\/\\\", \\\"Items\\\": [ { \\\"ItemID\\\": \\\"c8c54d65-f3f2-452d-926e-bf450b12fb07\\\", \\\"Code\\\": \\\"123\\\", \\\"Description\\\": \\\"Guitars Fender Strat\\\", \\\"PurchaseDescription\\\": \\\"Brand new Fender Strats\\\", \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1552333309387+0000)\\\\/\\\", \\\"PurchaseDetails\\\": { \\\"UnitPrice\\\": 2500.0000, \\\"COGSAccountCode\\\": \\\"310\\\", \\\"TaxType\\\": \\\"INPUT2\\\" }, \\\"SalesDetails\\\": { \\\"UnitPrice\\\": 5000.0000, \\\"AccountCode\\\": \\\"200\\\", \\\"TaxType\\\": \\\"OUTPUT2\\\" }, \\\"Name\\\": \\\"Guitars\\\", \\\"IsTrackedAsInventory\\\": true, \\\"InventoryAssetAccountCode\\\": \\\"630\\\", \\\"TotalCostPool\\\": 25000.00, \\\"QuantityOnHand\\\": 10.0000, \\\"IsSold\\\": true, \\\"IsPurchased\\\": true, \\\"ValidationErrors\\\": [] } ] }\""
```


# Allows You to Update a Specified Item

```csharp
AllowsYouToUpdateASpecifiedItemAsync(
    string unitdp,
    string itemID,
    string xeroTenantId,
    Models.AllowsYouToUpdateASpecifiedItemRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `unitdp` | `string` | Query, Required | e.g. unitdp=4 – (Unit Decimal Places) You can opt in to use four decimal places for unit amounts |
| `itemID` | `string` | Template, Required | (Required) Unique identifier for an Item |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | [`AllowsYouToUpdateASpecifiedItemRequest`](../../doc/models/allows-you-to-update-a-specified-item-request.md) | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
string unitdp = "<integer>";
string itemID = "<uuid>";
string xeroTenantId = "<string>";
AllowsYouToUpdateASpecifiedItemRequest body = new AllowsYouToUpdateASpecifiedItemRequest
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
    string result = await itemIDController.AllowsYouToUpdateASpecifiedItemAsync(
        unitdp,
        itemID,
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
"\"{ \\\"Id\\\": \\\"24feb629-6b14-499e-9aa1-fc2c596c0280\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1552332558975)\\\\/\\\", \\\"Items\\\": [ { \\\"ItemID\\\": \\\"a7e87086-e0ae-4df2-83d7-e26e9a6b7786\\\", \\\"Code\\\": \\\"abc38306\\\", \\\"Description\\\": \\\"Hello Xero\\\", \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1552332558924)\\\\/\\\", \\\"PurchaseDetails\\\": {}, \\\"SalesDetails\\\": {}, \\\"Name\\\": \\\"Hello8746\\\", \\\"IsTrackedAsInventory\\\": false, \\\"IsSold\\\": true, \\\"IsPurchased\\\": true, \\\"ValidationErrors\\\": [] } ] }\""
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`AFailedRequestDueToValidationErrorException`](../../doc/models/a-failed-request-due-to-validation-error-exception.md) |


# Allows You to Delete a Specified Item

```csharp
AllowsYouToDeleteASpecifiedItemAsync(
    string itemID,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `itemID` | `string` | Template, Required | (Required) Unique identifier for an Item |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<dynamic>`

## Example Usage

```csharp
string itemID = "<uuid>";
string xeroTenantId = "<string>";
try
{
    dynamic result = await itemIDController.AllowsYouToDeleteASpecifiedItemAsync(
        itemID,
        xeroTenantId
    );
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`AFailedRequestDueToValidationErrorException`](../../doc/models/a-failed-request-due-to-validation-error-exception.md) |

