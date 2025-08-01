# Batch Payment ID History

```csharp
BatchPaymentIDHistoryController batchPaymentIDHistoryController = client.BatchPaymentIDHistoryController;
```

## Class Name

`BatchPaymentIDHistoryController`

## Methods

* [Allows You to Retrieve History From a Batch Payment](../../doc/controllers/batch-payment-id-history.md#allows-you-to-retrieve-history-from-a-batch-payment)
* [Allows You to Create a History Record for a Batch Payment](../../doc/controllers/batch-payment-id-history.md#allows-you-to-create-a-history-record-for-a-batch-payment)


# Allows You to Retrieve History From a Batch Payment

```csharp
AllowsYouToRetrieveHistoryFromABatchPaymentAsync(
    string batchPaymentID,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `batchPaymentID` | `string` | Template, Required | (Required) Unique identifier for BatchPayment |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string batchPaymentID = "<uuid>";
string xeroTenantId = "<string>";
try
{
    string result = await batchPaymentIDHistoryController.AllowsYouToRetrieveHistoryFromABatchPaymentAsync(
        batchPaymentID,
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
"\"{ \\\"Id\\\": \\\"c58e2f9c-baad-42a4-8bb7-f32b6f88fa04\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Xero API Partner\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1550898452503)\\\\/\\\", \\\"HistoryRecords\\\": [ { \\\"Changes\\\": \\\"Approved\\\", \\\"DateUTCString\\\": \\\"2017-11-28T18:29:52\\\", \\\"DateUTC\\\": \\\"\\\\/Date(1511893792813+0000)\\\\/\\\", \\\"User\\\": \\\"Buzz Lightyear\\\", \\\"Details\\\": \\\"\\\" } ] }\""
```


# Allows You to Create a History Record for a Batch Payment

```csharp
AllowsYouToCreateAHistoryRecordForABatchPaymentAsync(
    string batchPaymentID,
    string xeroTenantId,
    Models.AllowsYouToCreateAHistoryRecordForABatchPaymentRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `batchPaymentID` | `string` | Template, Required | (Required) Unique identifier for BatchPayment |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | [`AllowsYouToCreateAHistoryRecordForABatchPaymentRequest`](../../doc/models/allows-you-to-create-a-history-record-for-a-batch-payment-request.md) | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
string batchPaymentID = "<uuid>";
string xeroTenantId = "<string>";
AllowsYouToCreateAHistoryRecordForABatchPaymentRequest body = new AllowsYouToCreateAHistoryRecordForABatchPaymentRequest
{
    HistoryRecords = new List<HistoryRecord>
    {
        new HistoryRecord
        {
            Details = "<string>",
            Changes = "<string>",
            User = "<string>",
        },
        new HistoryRecord
        {
            Details = "<string>",
            Changes = "<string>",
            User = "<string>",
        },
    },
};

try
{
    string result = await batchPaymentIDHistoryController.AllowsYouToCreateAHistoryRecordForABatchPaymentAsync(
        batchPaymentID,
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
"\"{ \\\"Id\\\": \\\"d7525479-3392-44c0-bb37-ff4a0b5df5bd\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Xero API Partner\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1550899400362)\\\\/\\\", \\\"HistoryRecords\\\": [ { \\\"DateUTCString\\\": \\\"2019-02-23T05:23:20\\\", \\\"DateUTC\\\": \\\"\\\\/Date(1550899400362)\\\\/\\\", \\\"Details\\\": \\\"Hello World\\\", \\\"ValidationErrors\\\": [] } ] }\""
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`AFailedRequestDueToValidationErrorException`](../../doc/models/a-failed-request-due-to-validation-error-exception.md) |

