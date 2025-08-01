# Tracking Categories

```csharp
TrackingCategoriesController trackingCategoriesController = client.TrackingCategoriesController;
```

## Class Name

`TrackingCategoriesController`

## Methods

* [Allows You to Retrieve Tracking Categories and Options](../../doc/controllers/tracking-categories.md#allows-you-to-retrieve-tracking-categories-and-options)
* [Allows You to Create Tracking Categories](../../doc/controllers/tracking-categories.md#allows-you-to-create-tracking-categories)


# Allows You to Retrieve Tracking Categories and Options

```csharp
AllowsYouToRetrieveTrackingCategoriesAndOptionsAsync(
    string mWhere,
    string order,
    string includeArchived,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `mWhere` | `string` | Query, Required | Filter by an any element |
| `order` | `string` | Query, Required | Order by an any element |
| `includeArchived` | `string` | Query, Required | e.g. includeArchived=true - Categories and options with a status of ARCHIVED will be included in the response |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string mWhere = "<string>";
string order = "<string>";
string includeArchived = "<boolean>";
string xeroTenantId = "<string>";
try
{
    string result = await trackingCategoriesController.AllowsYouToRetrieveTrackingCategoriesAndOptionsAsync(
        mWhere,
        order,
        includeArchived,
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
"\"{ \\\"Id\\\": \\\"cec55068-8061-48e5-ac83-c77e7c54cf3d\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1555085855047)\\\\/\\\", \\\"TrackingCategories\\\": [ { \\\"Name\\\": \\\"BarFoo\\\", \\\"Status\\\": \\\"ACTIVE\\\", \\\"TrackingCategoryID\\\": \\\"22f10184-0deb-44ae-a312-b1f6ea70e51f\\\", \\\"Options\\\": [] }, { \\\"Name\\\": \\\"HelloWorld\\\", \\\"Status\\\": \\\"ACTIVE\\\", \\\"TrackingCategoryID\\\": \\\"0c9fce3e-a111-4d99-803a-62cf3f40e633\\\", \\\"Options\\\": [] } ] }\""
```


# Allows You to Create Tracking Categories

```csharp
AllowsYouToCreateTrackingCategoriesAsync(
    string xeroTenantId,
    Models.AllowsYouToCreateTrackingCategoriesRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | [`AllowsYouToCreateTrackingCategoriesRequest`](../../doc/models/allows-you-to-create-tracking-categories-request.md) | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
string xeroTenantId = "<string>";
AllowsYouToCreateTrackingCategoriesRequest body = new AllowsYouToCreateTrackingCategoriesRequest
{
    TrackingCategoryID = "<uuid>",
    TrackingOptionID = "<uuid>",
    Name = "<string>",
    Option = "<string>",
    Status = "<string>",
    Options = new List<Options3>
    {
        new Options3
        {
            TrackingOptionID = "<uuid>",
            Name = "<string>",
            Status = "<string>",
            TrackingCategoryID = "<uuid>",
        },
        new Options3
        {
            TrackingOptionID = "<uuid>",
            Name = "<string>",
            Status = "<string>",
            TrackingCategoryID = "<uuid>",
        },
    },
};

try
{
    string result = await trackingCategoriesController.AllowsYouToCreateTrackingCategoriesAsync(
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
"\"{ \\\"Id\\\": \\\"1a9f8e03-9916-4a42-93a9-e8fa4902d49c\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1555085855988)\\\\/\\\", \\\"TrackingCategories\\\": [ { \\\"Name\\\": \\\"FooBar\\\", \\\"Status\\\": \\\"ACTIVE\\\", \\\"TrackingCategoryID\\\": \\\"b1df776b-b093-4730-b6ea-590cca40e723\\\", \\\"Options\\\": [] } ] }\""
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`AFailedRequestDueToValidationErrorException`](../../doc/models/a-failed-request-due-to-validation-error-exception.md) |

