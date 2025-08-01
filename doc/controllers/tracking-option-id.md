# Tracking Option ID

```csharp
TrackingOptionIDController trackingOptionIDController = client.TrackingOptionIDController;
```

## Class Name

`TrackingOptionIDController`

## Methods

* [Allows You to Update Options for a Specified Tracking Category](../../doc/controllers/tracking-option-id.md#allows-you-to-update-options-for-a-specified-tracking-category)
* [Allows You to Delete a Specified Option for a Specified Tracking Category](../../doc/controllers/tracking-option-id.md#allows-you-to-delete-a-specified-option-for-a-specified-tracking-category)


# Allows You to Update Options for a Specified Tracking Category

```csharp
AllowsYouToUpdateOptionsForASpecifiedTrackingCategoryAsync(
    string trackingCategoryID,
    string trackingOptionID,
    string xeroTenantId,
    Models.AllowsYouToUpdateOptionsForASpecifiedTrackingCategoryRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `trackingCategoryID` | `string` | Template, Required | (Required) Unique identifier for a TrackingCategory |
| `trackingOptionID` | `string` | Template, Required | (Required) Unique identifier for a Tracking Option |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | [`AllowsYouToUpdateOptionsForASpecifiedTrackingCategoryRequest`](../../doc/models/allows-you-to-update-options-for-a-specified-tracking-category-request.md) | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
string trackingCategoryID = "<uuid>";
string trackingOptionID = "<uuid>";
string xeroTenantId = "<string>";
AllowsYouToUpdateOptionsForASpecifiedTrackingCategoryRequest body = new AllowsYouToUpdateOptionsForASpecifiedTrackingCategoryRequest
{
    TrackingOptionID = "<uuid>",
    Name = "<string>",
    Status = "<string>",
    TrackingCategoryID = "<uuid>",
};

try
{
    string result = await trackingOptionIDController.AllowsYouToUpdateOptionsForASpecifiedTrackingCategoryAsync(
        trackingCategoryID,
        trackingOptionID,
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
"\"{ \\\"Id\\\": \\\"923be702-d124-4f5c-a568-760906538d8e\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1555085857061)\\\\/\\\", \\\"Options\\\": [ { \\\"TrackingOptionID\\\": \\\"34669548-b989-487a-979f-0787d04568a2\\\", \\\"Name\\\": \\\"Bar40423\\\", \\\"Status\\\": \\\"ACTIVE\\\", \\\"HasValidationErrors\\\": false, \\\"IsDeleted\\\": false, \\\"IsArchived\\\": false, \\\"IsActive\\\": true } ] }\""
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`AFailedRequestDueToValidationErrorException`](../../doc/models/a-failed-request-due-to-validation-error-exception.md) |


# Allows You to Delete a Specified Option for a Specified Tracking Category

```csharp
AllowsYouToDeleteASpecifiedOptionForASpecifiedTrackingCategoryAsync(
    string trackingCategoryID,
    string trackingOptionID,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `trackingCategoryID` | `string` | Template, Required | (Required) Unique identifier for a TrackingCategory |
| `trackingOptionID` | `string` | Template, Required | (Required) Unique identifier for a Tracking Option |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string trackingCategoryID = "<uuid>";
string trackingOptionID = "<uuid>";
string xeroTenantId = "<string>";
try
{
    string result = await trackingOptionIDController.AllowsYouToDeleteASpecifiedOptionForASpecifiedTrackingCategoryAsync(
        trackingCategoryID,
        trackingOptionID,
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
"\"{ \\\"Id\\\": \\\"d985866e-0831-418f-a07c-4d843ff66d25\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1555085857338)\\\\/\\\", \\\"Options\\\": [ { \\\"TrackingOptionID\\\": \\\"34669548-b989-487a-979f-0787d04568a2\\\", \\\"Name\\\": \\\"Bar40423\\\", \\\"Status\\\": \\\"DELETED\\\", \\\"HasValidationErrors\\\": false, \\\"IsDeleted\\\": true, \\\"IsArchived\\\": false, \\\"IsActive\\\": false } ] }\""
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`AFailedRequestDueToValidationErrorException`](../../doc/models/a-failed-request-due-to-validation-error-exception.md) |

