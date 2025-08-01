# Options

```csharp
OptionsController optionsController = client.OptionsController;
```

## Class Name

`OptionsController`


# Allows You to Create Options for a Specified Tracking Category

```csharp
AllowsYouToCreateOptionsForASpecifiedTrackingCategoryAsync(
    string trackingCategoryID,
    string xeroTenantId,
    Models.AllowsYouToCreateOptionsForASpecifiedTrackingCategoryRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `trackingCategoryID` | `string` | Template, Required | (Required) Unique identifier for a TrackingCategory |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | [`AllowsYouToCreateOptionsForASpecifiedTrackingCategoryRequest`](../../doc/models/allows-you-to-create-options-for-a-specified-tracking-category-request.md) | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
string trackingCategoryID = "<uuid>";
string xeroTenantId = "<string>";
AllowsYouToCreateOptionsForASpecifiedTrackingCategoryRequest body = new AllowsYouToCreateOptionsForASpecifiedTrackingCategoryRequest
{
    TrackingOptionID = "<uuid>",
    Name = "<string>",
    Status = "<string>",
    TrackingCategoryID = "<uuid>",
};

try
{
    string result = await optionsController.AllowsYouToCreateOptionsForASpecifiedTrackingCategoryAsync(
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
"\"{ \\\"Id\\\": \\\"923be702-d124-4f5c-a568-760906538d8e\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1555085857061)\\\\/\\\", \\\"Options\\\": [ { \\\"TrackingOptionID\\\": \\\"34669548-b989-487a-979f-0787d04568a2\\\", \\\"Name\\\": \\\"Bar40423\\\", \\\"Status\\\": \\\"ACTIVE\\\", \\\"HasValidationErrors\\\": false, \\\"IsDeleted\\\": false, \\\"IsArchived\\\": false, \\\"IsActive\\\": true } ] }\""
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`AFailedRequestDueToValidationErrorException`](../../doc/models/a-failed-request-due-to-validation-error-exception.md) |

