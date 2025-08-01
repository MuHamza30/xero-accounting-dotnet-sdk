# Tracking Category ID

```csharp
TrackingCategoryIDController trackingCategoryIDController = client.TrackingCategoryIDController;
```

## Class Name

`TrackingCategoryIDController`

## Methods

* [Allows You to Retrieve Tracking Categories and Options for Specified Category](../../doc/controllers/tracking-category-id.md#allows-you-to-retrieve-tracking-categories-and-options-for-specified-category)
* [Allows You to Update Tracking Categories](../../doc/controllers/tracking-category-id.md#allows-you-to-update-tracking-categories)
* [Allows You to Delete Tracking Categories](../../doc/controllers/tracking-category-id.md#allows-you-to-delete-tracking-categories)


# Allows You to Retrieve Tracking Categories and Options for Specified Category

```csharp
AllowsYouToRetrieveTrackingCategoriesAndOptionsForSpecifiedCategoryAsync(
    string trackingCategoryID,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `trackingCategoryID` | `string` | Template, Required | (Required) Unique identifier for a TrackingCategory |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string trackingCategoryID = "<uuid>";
string xeroTenantId = "<string>";
try
{
    string result = await trackingCategoryIDController.AllowsYouToRetrieveTrackingCategoriesAndOptionsForSpecifiedCategoryAsync(
        trackingCategoryID,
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
"\"{ \\\"Id\\\": \\\"b75b8862-39c0-45a8-82b8-30ab4831996b\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1555085855442)\\\\/\\\", \\\"TrackingCategories\\\": [ { \\\"Name\\\": \\\"Foo41157\\\", \\\"Status\\\": \\\"DELETED\\\", \\\"TrackingCategoryID\\\": \\\"22f10184-0deb-44ae-a312-b1f6ea70e51f\\\", \\\"Options\\\": [] } ] }\""
```


# Allows You to Update Tracking Categories

```csharp
AllowsYouToUpdateTrackingCategoriesAsync(
    string trackingCategoryID,
    string xeroTenantId,
    Models.AllowsYouToUpdateTrackingCategoriesRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `trackingCategoryID` | `string` | Template, Required | (Required) Unique identifier for a TrackingCategory |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | [`AllowsYouToUpdateTrackingCategoriesRequest`](../../doc/models/allows-you-to-update-tracking-categories-request.md) | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
string trackingCategoryID = "<uuid>";
string xeroTenantId = "<string>";
AllowsYouToUpdateTrackingCategoriesRequest body = new AllowsYouToUpdateTrackingCategoriesRequest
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
    string result = await trackingCategoryIDController.AllowsYouToUpdateTrackingCategoriesAsync(
        trackingCategoryID,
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
"\"{ \\\"Id\\\": \\\"55438774-f87d-4731-b586-799cf0f914ed\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1555085856275)\\\\/\\\", \\\"TrackingCategories\\\": [ { \\\"Name\\\": \\\"BarFoo\\\", \\\"Status\\\": \\\"ACTIVE\\\", \\\"TrackingCategoryID\\\": \\\"b1df776b-b093-4730-b6ea-590cca40e723\\\", \\\"Options\\\": [] } ] }\""
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`AFailedRequestDueToValidationErrorException`](../../doc/models/a-failed-request-due-to-validation-error-exception.md) |


# Allows You to Delete Tracking Categories

```csharp
AllowsYouToDeleteTrackingCategoriesAsync(
    string trackingCategoryID,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `trackingCategoryID` | `string` | Template, Required | (Required) Unique identifier for a TrackingCategory |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string trackingCategoryID = "<uuid>";
string xeroTenantId = "<string>";
try
{
    string result = await trackingCategoryIDController.AllowsYouToDeleteTrackingCategoriesAsync(
        trackingCategoryID,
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
"\"{ \\\"Id\\\": \\\"ca7f8145-c8a5-4366-a2fb-784edc0cfbb7\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1555086457922)\\\\/\\\", \\\"TrackingCategories\\\": [ { \\\"Name\\\": \\\"Foo46189\\\", \\\"Status\\\": \\\"DELETED\\\", \\\"TrackingCategoryID\\\": \\\"0390bdfd-94f2-49d6-b7a0-4a38c46ebf03\\\", \\\"Options\\\": [] } ] }\""
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`AFailedRequestDueToValidationErrorException`](../../doc/models/a-failed-request-due-to-validation-error-exception.md) |

