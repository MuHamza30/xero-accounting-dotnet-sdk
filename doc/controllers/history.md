# History

```csharp
HistoryController historyController = client.HistoryController;
```

## Class Name

`HistoryController`

## Methods

* [Allows You to Retrieve History From a Bank Transactions](../../doc/controllers/history.md#allows-you-to-retrieve-history-from-a-bank-transactions)
* [Allows You to Create History Record for a Bank Transactions](../../doc/controllers/history.md#allows-you-to-create-history-record-for-a-bank-transactions)
* [Allows You to Retrieve History From a Bank Transfers](../../doc/controllers/history.md#allows-you-to-retrieve-history-from-a-bank-transfers)
* [Create Bank Transfer History Record](../../doc/controllers/history.md#create-bank-transfer-history-record)
* [Allows You to Retrieve a History Records of an Contact](../../doc/controllers/history.md#allows-you-to-retrieve-a-history-records-of-an-contact)
* [Allows You to Retrieve a History Records of an Contact 1](../../doc/controllers/history.md#allows-you-to-retrieve-a-history-records-of-an-contact-1)
* [Allows You to Retrieve a History Records of an Credit Note](../../doc/controllers/history.md#allows-you-to-retrieve-a-history-records-of-an-credit-note)
* [Allows You to Retrieve a History Records of an Credit Note 1](../../doc/controllers/history.md#allows-you-to-retrieve-a-history-records-of-an-credit-note-1)
* [Allows You to Retrieve a History Records of an Expense Claim](../../doc/controllers/history.md#allows-you-to-retrieve-a-history-records-of-an-expense-claim)
* [Allows You to Create a History Records of an Expense Claim](../../doc/controllers/history.md#allows-you-to-create-a-history-records-of-an-expense-claim)
* [Allows You to Retrieve a History Records of an Invoice](../../doc/controllers/history.md#allows-you-to-retrieve-a-history-records-of-an-invoice)
* [Allows You to Retrieve a History Records of an Invoice 1](../../doc/controllers/history.md#allows-you-to-retrieve-a-history-records-of-an-invoice-1)
* [Allows You to Retrieve History for Items](../../doc/controllers/history.md#allows-you-to-retrieve-history-for-items)
* [Allows You to Create a History Record for Items](../../doc/controllers/history.md#allows-you-to-create-a-history-record-for-items)
* [Allows You to Retrieve History From a Manual Journal](../../doc/controllers/history.md#allows-you-to-retrieve-history-from-a-manual-journal)
* [Allows You to Create History Record for a Manual Journal](../../doc/controllers/history.md#allows-you-to-create-history-record-for-a-manual-journal)
* [Allows You to Retrieve a History Records of an Overpayment](../../doc/controllers/history.md#allows-you-to-retrieve-a-history-records-of-an-overpayment)
* [Allows You to Create History Records of an Overpayment](../../doc/controllers/history.md#allows-you-to-create-history-records-of-an-overpayment)
* [Allows You to Retrieve History Records of a Payment](../../doc/controllers/history.md#allows-you-to-retrieve-history-records-of-a-payment)
* [Allows You to Create a History Record for a Payment](../../doc/controllers/history.md#allows-you-to-create-a-history-record-for-a-payment)
* [Allows You to Retrieve a History Records of an Prepayment](../../doc/controllers/history.md#allows-you-to-retrieve-a-history-records-of-an-prepayment)
* [Allows You to Create a History Record for an Prepayment](../../doc/controllers/history.md#allows-you-to-create-a-history-record-for-an-prepayment)
* [Allows You to Retrieve History for Purchase Order](../../doc/controllers/history.md#allows-you-to-retrieve-history-for-purchase-order)
* [Allows You to Create History Record for Purchase Orders](../../doc/controllers/history.md#allows-you-to-create-history-record-for-purchase-orders)
* [Allows You to Retrieve a History Records of an Quote](../../doc/controllers/history.md#allows-you-to-retrieve-a-history-records-of-an-quote)
* [Allows You to Retrieve a History Records of an Quote 1](../../doc/controllers/history.md#allows-you-to-retrieve-a-history-records-of-an-quote-1)
* [Allows You to Retrieve a History Records of an Receipt](../../doc/controllers/history.md#allows-you-to-retrieve-a-history-records-of-an-receipt)
* [Allows You to Retrieve a History Records of an Receipt 1](../../doc/controllers/history.md#allows-you-to-retrieve-a-history-records-of-an-receipt-1)
* [Allows You to Retrieve History for a Repeating Invoice](../../doc/controllers/history.md#allows-you-to-retrieve-history-for-a-repeating-invoice)
* [Allows You to Create History for a Repeating Invoice](../../doc/controllers/history.md#allows-you-to-create-history-for-a-repeating-invoice)


# Allows You to Retrieve History From a Bank Transactions

```csharp
AllowsYouToRetrieveHistoryFromABankTransactionsAsync(
    string bankTransactionID,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `bankTransactionID` | `string` | Template, Required | (Required) Xero generated unique identifier for a bank transaction |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string bankTransactionID = "<uuid>";
string xeroTenantId = "<string>";
try
{
    string result = await historyController.AllowsYouToRetrieveHistoryFromABankTransactionsAsync(
        bankTransactionID,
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
"\"{ \\\"Id\\\": \\\"cd54cc7b-b721-4207-b11d-7d13c7902f91\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Xero API Partner\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1551311321819)\\\\/\\\", \\\"HistoryRecords\\\": [ { \\\"Changes\\\": \\\"Attached a file\\\", \\\"DateUTCString\\\": \\\"2018-11-08T15:01:21\\\", \\\"DateUTC\\\": \\\"\\\\/Date(1541689281470+0000)\\\\/\\\", \\\"User\\\": \\\"System Generated\\\", \\\"Details\\\": \\\"Attached the file sample2.jpg through the Xero API using Xero API Partner\\\" }, { \\\"Changes\\\": \\\"Credit Applied\\\", \\\"DateUTCString\\\": \\\"2016-10-17T20:46:01\\\", \\\"DateUTC\\\": \\\"\\\\/Date(1476737161173+0000)\\\\/\\\", \\\"User\\\": \\\"System Generated\\\", \\\"Details\\\": \\\"Bank transfer from Business Wells Fargo to My Savings on November 12, 2016 for 20.00.\\\" } ] }\""
```


# Allows You to Create History Record for a Bank Transactions

```csharp
AllowsYouToCreateHistoryRecordForABankTransactionsAsync(
    string bankTransactionID,
    string xeroTenantId,
    Models.AllowsYouToCreateHistoryRecordForABankTransactionsRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `bankTransactionID` | `string` | Template, Required | (Required) Xero generated unique identifier for a bank transaction |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | [`AllowsYouToCreateHistoryRecordForABankTransactionsRequest`](../../doc/models/allows-you-to-create-history-record-for-a-bank-transactions-request.md) | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
string bankTransactionID = "<uuid>";
string xeroTenantId = "<string>";
AllowsYouToCreateHistoryRecordForABankTransactionsRequest body = new AllowsYouToCreateHistoryRecordForABankTransactionsRequest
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
    string result = await historyController.AllowsYouToCreateHistoryRecordForABankTransactionsAsync(
        bankTransactionID,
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


# Allows You to Retrieve History From a Bank Transfers

```csharp
AllowsYouToRetrieveHistoryFromABankTransfersAsync(
    string bankTransferID,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `bankTransferID` | `string` | Template, Required | (Required) Xero generated unique identifier for a bank transfer |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string bankTransferID = "<uuid>";
string xeroTenantId = "<string>";
try
{
    string result = await historyController.AllowsYouToRetrieveHistoryFromABankTransfersAsync(
        bankTransferID,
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
"\"{ \\\"Id\\\": \\\"cd54cc7b-b721-4207-b11d-7d13c7902f91\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Xero API Partner\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1551311321819)\\\\/\\\", \\\"HistoryRecords\\\": [ { \\\"Changes\\\": \\\"Attached a file\\\", \\\"DateUTCString\\\": \\\"2018-11-08T15:01:21\\\", \\\"DateUTC\\\": \\\"\\\\/Date(1541689281470+0000)\\\\/\\\", \\\"User\\\": \\\"System Generated\\\", \\\"Details\\\": \\\"Attached the file sample2.jpg through the Xero API using Xero API Partner\\\" }, { \\\"Changes\\\": \\\"Credit Applied\\\", \\\"DateUTCString\\\": \\\"2016-10-17T20:46:01\\\", \\\"DateUTC\\\": \\\"\\\\/Date(1476737161173+0000)\\\\/\\\", \\\"User\\\": \\\"System Generated\\\", \\\"Details\\\": \\\"Bank transfer from Business Wells Fargo to My Savings on November 12, 2016 for 20.00.\\\" } ] }\""
```


# Create Bank Transfer History Record

```csharp
CreateBankTransferHistoryRecordAsync(
    string bankTransferID,
    string xeroTenantId,
    Models.CreateBankTransferHistoryRecordRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `bankTransferID` | `string` | Template, Required | (Required) Xero generated unique identifier for a bank transfer |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | [`CreateBankTransferHistoryRecordRequest`](../../doc/models/create-bank-transfer-history-record-request.md) | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
string bankTransferID = "<uuid>";
string xeroTenantId = "<string>";
CreateBankTransferHistoryRecordRequest body = new CreateBankTransferHistoryRecordRequest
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
    string result = await historyController.CreateBankTransferHistoryRecordAsync(
        bankTransferID,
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


# Allows You to Retrieve a History Records of an Contact

```csharp
AllowsYouToRetrieveAHistoryRecordsOfAnContactAsync(
    string contactID,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `contactID` | `string` | Template, Required | (Required) Unique identifier for a Contact |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string contactID = "<uuid>";
string xeroTenantId = "<string>";
try
{
    string result = await historyController.AllowsYouToRetrieveAHistoryRecordsOfAnContactAsync(
        contactID,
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
"\"{ \\\"Id\\\": \\\"cd54cc7b-b721-4207-b11d-7d13c7902f91\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Xero API Partner\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1551311321819)\\\\/\\\", \\\"HistoryRecords\\\": [ { \\\"Changes\\\": \\\"Attached a file\\\", \\\"DateUTCString\\\": \\\"2018-11-08T15:01:21\\\", \\\"DateUTC\\\": \\\"\\\\/Date(1541689281470+0000)\\\\/\\\", \\\"User\\\": \\\"System Generated\\\", \\\"Details\\\": \\\"Attached the file sample2.jpg through the Xero API using Xero API Partner\\\" }, { \\\"Changes\\\": \\\"Credit Applied\\\", \\\"DateUTCString\\\": \\\"2016-10-17T20:46:01\\\", \\\"DateUTC\\\": \\\"\\\\/Date(1476737161173+0000)\\\\/\\\", \\\"User\\\": \\\"System Generated\\\", \\\"Details\\\": \\\"Bank transfer from Business Wells Fargo to My Savings on November 12, 2016 for 20.00.\\\" } ] }\""
```


# Allows You to Retrieve a History Records of an Contact 1

```csharp
AllowsYouToRetrieveAHistoryRecordsOfAnContact1Async(
    string contactID,
    string xeroTenantId,
    Models.AllowsYouToRetrieveAHistoryRecordsOfAnContactRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `contactID` | `string` | Template, Required | (Required) Unique identifier for a Contact |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | [`AllowsYouToRetrieveAHistoryRecordsOfAnContactRequest`](../../doc/models/allows-you-to-retrieve-a-history-records-of-an-contact-request.md) | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
string contactID = "<uuid>";
string xeroTenantId = "<string>";
AllowsYouToRetrieveAHistoryRecordsOfAnContactRequest body = new AllowsYouToRetrieveAHistoryRecordsOfAnContactRequest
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
    string result = await historyController.AllowsYouToRetrieveAHistoryRecordsOfAnContact1Async(
        contactID,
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


# Allows You to Retrieve a History Records of an Credit Note

```csharp
AllowsYouToRetrieveAHistoryRecordsOfAnCreditNoteAsync(
    string creditNoteID,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `creditNoteID` | `string` | Template, Required | (Required) Unique identifier for a Credit Note |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string creditNoteID = "<uuid>";
string xeroTenantId = "<string>";
try
{
    string result = await historyController.AllowsYouToRetrieveAHistoryRecordsOfAnCreditNoteAsync(
        creditNoteID,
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
"\"{ \\\"Id\\\": \\\"cd54cc7b-b721-4207-b11d-7d13c7902f91\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Xero API Partner\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1551311321819)\\\\/\\\", \\\"HistoryRecords\\\": [ { \\\"Changes\\\": \\\"Attached a file\\\", \\\"DateUTCString\\\": \\\"2018-11-08T15:01:21\\\", \\\"DateUTC\\\": \\\"\\\\/Date(1541689281470+0000)\\\\/\\\", \\\"User\\\": \\\"System Generated\\\", \\\"Details\\\": \\\"Attached the file sample2.jpg through the Xero API using Xero API Partner\\\" }, { \\\"Changes\\\": \\\"Credit Applied\\\", \\\"DateUTCString\\\": \\\"2016-10-17T20:46:01\\\", \\\"DateUTC\\\": \\\"\\\\/Date(1476737161173+0000)\\\\/\\\", \\\"User\\\": \\\"System Generated\\\", \\\"Details\\\": \\\"Bank transfer from Business Wells Fargo to My Savings on November 12, 2016 for 20.00.\\\" } ] }\""
```


# Allows You to Retrieve a History Records of an Credit Note 1

```csharp
AllowsYouToRetrieveAHistoryRecordsOfAnCreditNote1Async(
    string creditNoteID,
    string xeroTenantId,
    Models.AllowsYouToRetrieveAHistoryRecordsOfAnCreditNoteRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `creditNoteID` | `string` | Template, Required | (Required) Unique identifier for a Credit Note |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | [`AllowsYouToRetrieveAHistoryRecordsOfAnCreditNoteRequest`](../../doc/models/allows-you-to-retrieve-a-history-records-of-an-credit-note-request.md) | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
string creditNoteID = "<uuid>";
string xeroTenantId = "<string>";
AllowsYouToRetrieveAHistoryRecordsOfAnCreditNoteRequest body = new AllowsYouToRetrieveAHistoryRecordsOfAnCreditNoteRequest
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
    string result = await historyController.AllowsYouToRetrieveAHistoryRecordsOfAnCreditNote1Async(
        creditNoteID,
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


# Allows You to Retrieve a History Records of an Expense Claim

```csharp
AllowsYouToRetrieveAHistoryRecordsOfAnExpenseClaimAsync(
    string expenseClaimID,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `expenseClaimID` | `string` | Template, Required | (Required) Unique identifier for a ExpenseClaim |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string expenseClaimID = "<uuid>";
string xeroTenantId = "<string>";
try
{
    string result = await historyController.AllowsYouToRetrieveAHistoryRecordsOfAnExpenseClaimAsync(
        expenseClaimID,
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
"\"{ \\\"Id\\\": \\\"cd54cc7b-b721-4207-b11d-7d13c7902f91\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Xero API Partner\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1551311321819)\\\\/\\\", \\\"HistoryRecords\\\": [ { \\\"Changes\\\": \\\"Attached a file\\\", \\\"DateUTCString\\\": \\\"2018-11-08T15:01:21\\\", \\\"DateUTC\\\": \\\"\\\\/Date(1541689281470+0000)\\\\/\\\", \\\"User\\\": \\\"System Generated\\\", \\\"Details\\\": \\\"Attached the file sample2.jpg through the Xero API using Xero API Partner\\\" }, { \\\"Changes\\\": \\\"Credit Applied\\\", \\\"DateUTCString\\\": \\\"2016-10-17T20:46:01\\\", \\\"DateUTC\\\": \\\"\\\\/Date(1476737161173+0000)\\\\/\\\", \\\"User\\\": \\\"System Generated\\\", \\\"Details\\\": \\\"Bank transfer from Business Wells Fargo to My Savings on November 12, 2016 for 20.00.\\\" } ] }\""
```


# Allows You to Create a History Records of an Expense Claim

```csharp
AllowsYouToCreateAHistoryRecordsOfAnExpenseClaimAsync(
    string expenseClaimID,
    string xeroTenantId,
    Models.AllowsYouToCreateAHistoryRecordsOfAnExpenseClaimRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `expenseClaimID` | `string` | Template, Required | (Required) Unique identifier for a ExpenseClaim |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | [`AllowsYouToCreateAHistoryRecordsOfAnExpenseClaimRequest`](../../doc/models/allows-you-to-create-a-history-records-of-an-expense-claim-request.md) | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
string expenseClaimID = "<uuid>";
string xeroTenantId = "<string>";
AllowsYouToCreateAHistoryRecordsOfAnExpenseClaimRequest body = new AllowsYouToCreateAHistoryRecordsOfAnExpenseClaimRequest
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
    string result = await historyController.AllowsYouToCreateAHistoryRecordsOfAnExpenseClaimAsync(
        expenseClaimID,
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


# Allows You to Retrieve a History Records of an Invoice

```csharp
AllowsYouToRetrieveAHistoryRecordsOfAnInvoiceAsync(
    string invoiceID,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `invoiceID` | `string` | Template, Required | (Required) Unique identifier for an Invoice |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string invoiceID = "<uuid>";
string xeroTenantId = "<string>";
try
{
    string result = await historyController.AllowsYouToRetrieveAHistoryRecordsOfAnInvoiceAsync(
        invoiceID,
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
"\"{ \\\"Id\\\": \\\"cd54cc7b-b721-4207-b11d-7d13c7902f91\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Xero API Partner\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1551311321819)\\\\/\\\", \\\"HistoryRecords\\\": [ { \\\"Changes\\\": \\\"Attached a file\\\", \\\"DateUTCString\\\": \\\"2018-11-08T15:01:21\\\", \\\"DateUTC\\\": \\\"\\\\/Date(1541689281470+0000)\\\\/\\\", \\\"User\\\": \\\"System Generated\\\", \\\"Details\\\": \\\"Attached the file sample2.jpg through the Xero API using Xero API Partner\\\" }, { \\\"Changes\\\": \\\"Credit Applied\\\", \\\"DateUTCString\\\": \\\"2016-10-17T20:46:01\\\", \\\"DateUTC\\\": \\\"\\\\/Date(1476737161173+0000)\\\\/\\\", \\\"User\\\": \\\"System Generated\\\", \\\"Details\\\": \\\"Bank transfer from Business Wells Fargo to My Savings on November 12, 2016 for 20.00.\\\" } ] }\""
```


# Allows You to Retrieve a History Records of an Invoice 1

```csharp
AllowsYouToRetrieveAHistoryRecordsOfAnInvoice1Async(
    string invoiceID,
    string xeroTenantId,
    Models.AllowsYouToRetrieveAHistoryRecordsOfAnInvoiceRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `invoiceID` | `string` | Template, Required | (Required) Unique identifier for an Invoice |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | [`AllowsYouToRetrieveAHistoryRecordsOfAnInvoiceRequest`](../../doc/models/allows-you-to-retrieve-a-history-records-of-an-invoice-request.md) | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
string invoiceID = "<uuid>";
string xeroTenantId = "<string>";
AllowsYouToRetrieveAHistoryRecordsOfAnInvoiceRequest body = new AllowsYouToRetrieveAHistoryRecordsOfAnInvoiceRequest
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
    string result = await historyController.AllowsYouToRetrieveAHistoryRecordsOfAnInvoice1Async(
        invoiceID,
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


# Allows You to Retrieve History for Items

```csharp
AllowsYouToRetrieveHistoryForItemsAsync(
    string itemID,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `itemID` | `string` | Template, Required | (Required) Unique identifier for an Item |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string itemID = "<uuid>";
string xeroTenantId = "<string>";
try
{
    string result = await historyController.AllowsYouToRetrieveHistoryForItemsAsync(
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
"\"{ \\\"Id\\\": \\\"cd54cc7b-b721-4207-b11d-7d13c7902f91\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Xero API Partner\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1551311321819)\\\\/\\\", \\\"HistoryRecords\\\": [ { \\\"Changes\\\": \\\"Attached a file\\\", \\\"DateUTCString\\\": \\\"2018-11-08T15:01:21\\\", \\\"DateUTC\\\": \\\"\\\\/Date(1541689281470+0000)\\\\/\\\", \\\"User\\\": \\\"System Generated\\\", \\\"Details\\\": \\\"Attached the file sample2.jpg through the Xero API using Xero API Partner\\\" }, { \\\"Changes\\\": \\\"Credit Applied\\\", \\\"DateUTCString\\\": \\\"2016-10-17T20:46:01\\\", \\\"DateUTC\\\": \\\"\\\\/Date(1476737161173+0000)\\\\/\\\", \\\"User\\\": \\\"System Generated\\\", \\\"Details\\\": \\\"Bank transfer from Business Wells Fargo to My Savings on November 12, 2016 for 20.00.\\\" } ] }\""
```


# Allows You to Create a History Record for Items

```csharp
AllowsYouToCreateAHistoryRecordForItemsAsync(
    string itemID,
    string xeroTenantId,
    Models.AllowsYouToCreateAHistoryRecordForItemsRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `itemID` | `string` | Template, Required | (Required) Unique identifier for an Item |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | [`AllowsYouToCreateAHistoryRecordForItemsRequest`](../../doc/models/allows-you-to-create-a-history-record-for-items-request.md) | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
string itemID = "<uuid>";
string xeroTenantId = "<string>";
AllowsYouToCreateAHistoryRecordForItemsRequest body = new AllowsYouToCreateAHistoryRecordForItemsRequest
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
    string result = await historyController.AllowsYouToCreateAHistoryRecordForItemsAsync(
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
"\"{ \\\"Id\\\": \\\"d7525479-3392-44c0-bb37-ff4a0b5df5bd\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Xero API Partner\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1550899400362)\\\\/\\\", \\\"HistoryRecords\\\": [ { \\\"DateUTCString\\\": \\\"2019-02-23T05:23:20\\\", \\\"DateUTC\\\": \\\"\\\\/Date(1550899400362)\\\\/\\\", \\\"Details\\\": \\\"Hello World\\\", \\\"ValidationErrors\\\": [] } ] }\""
```


# Allows You to Retrieve History From a Manual Journal

```csharp
AllowsYouToRetrieveHistoryFromAManualJournalAsync(
    string manualJournalID,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `manualJournalID` | `string` | Template, Required | (Required) Xero generated unique identifier for a manual journal |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string manualJournalID = "<uuid>";
string xeroTenantId = "<string>";
try
{
    string result = await historyController.AllowsYouToRetrieveHistoryFromAManualJournalAsync(
        manualJournalID,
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
"\"{ \\\"Id\\\": \\\"cd54cc7b-b721-4207-b11d-7d13c7902f91\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Xero API Partner\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1551311321819)\\\\/\\\", \\\"HistoryRecords\\\": [ { \\\"Changes\\\": \\\"Attached a file\\\", \\\"DateUTCString\\\": \\\"2018-11-08T15:01:21\\\", \\\"DateUTC\\\": \\\"\\\\/Date(1541689281470+0000)\\\\/\\\", \\\"User\\\": \\\"System Generated\\\", \\\"Details\\\": \\\"Attached the file sample2.jpg through the Xero API using Xero API Partner\\\" }, { \\\"Changes\\\": \\\"Credit Applied\\\", \\\"DateUTCString\\\": \\\"2016-10-17T20:46:01\\\", \\\"DateUTC\\\": \\\"\\\\/Date(1476737161173+0000)\\\\/\\\", \\\"User\\\": \\\"System Generated\\\", \\\"Details\\\": \\\"Bank transfer from Business Wells Fargo to My Savings on November 12, 2016 for 20.00.\\\" } ] }\""
```


# Allows You to Create History Record for a Manual Journal

```csharp
AllowsYouToCreateHistoryRecordForAManualJournalAsync(
    string manualJournalID,
    string xeroTenantId,
    Models.AllowsYouToCreateHistoryRecordForAManualJournalRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `manualJournalID` | `string` | Template, Required | (Required) Xero generated unique identifier for a manual journal |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | [`AllowsYouToCreateHistoryRecordForAManualJournalRequest`](../../doc/models/allows-you-to-create-history-record-for-a-manual-journal-request.md) | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
string manualJournalID = "<uuid>";
string xeroTenantId = "<string>";
AllowsYouToCreateHistoryRecordForAManualJournalRequest body = new AllowsYouToCreateHistoryRecordForAManualJournalRequest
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
    string result = await historyController.AllowsYouToCreateHistoryRecordForAManualJournalAsync(
        manualJournalID,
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


# Allows You to Retrieve a History Records of an Overpayment

```csharp
AllowsYouToRetrieveAHistoryRecordsOfAnOverpaymentAsync(
    string overpaymentID,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `overpaymentID` | `string` | Template, Required | (Required) Unique identifier for a Overpayment |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string overpaymentID = "<uuid>";
string xeroTenantId = "<string>";
try
{
    string result = await historyController.AllowsYouToRetrieveAHistoryRecordsOfAnOverpaymentAsync(
        overpaymentID,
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
"\"{ \\\"Id\\\": \\\"cd54cc7b-b721-4207-b11d-7d13c7902f91\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Xero API Partner\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1551311321819)\\\\/\\\", \\\"HistoryRecords\\\": [ { \\\"Changes\\\": \\\"Attached a file\\\", \\\"DateUTCString\\\": \\\"2018-11-08T15:01:21\\\", \\\"DateUTC\\\": \\\"\\\\/Date(1541689281470+0000)\\\\/\\\", \\\"User\\\": \\\"System Generated\\\", \\\"Details\\\": \\\"Attached the file sample2.jpg through the Xero API using Xero API Partner\\\" }, { \\\"Changes\\\": \\\"Credit Applied\\\", \\\"DateUTCString\\\": \\\"2016-10-17T20:46:01\\\", \\\"DateUTC\\\": \\\"\\\\/Date(1476737161173+0000)\\\\/\\\", \\\"User\\\": \\\"System Generated\\\", \\\"Details\\\": \\\"Bank transfer from Business Wells Fargo to My Savings on November 12, 2016 for 20.00.\\\" } ] }\""
```


# Allows You to Create History Records of an Overpayment

```csharp
AllowsYouToCreateHistoryRecordsOfAnOverpaymentAsync(
    string overpaymentID,
    string xeroTenantId,
    Models.AllowsYouToCreateHistoryRecordsOfAnOverpaymentRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `overpaymentID` | `string` | Template, Required | (Required) Unique identifier for a Overpayment |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | [`AllowsYouToCreateHistoryRecordsOfAnOverpaymentRequest`](../../doc/models/allows-you-to-create-history-records-of-an-overpayment-request.md) | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
string overpaymentID = "<uuid>";
string xeroTenantId = "<string>";
AllowsYouToCreateHistoryRecordsOfAnOverpaymentRequest body = new AllowsYouToCreateHistoryRecordsOfAnOverpaymentRequest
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
    string result = await historyController.AllowsYouToCreateHistoryRecordsOfAnOverpaymentAsync(
        overpaymentID,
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
| 400 | Bad Request | `ApiException` |


# Allows You to Retrieve History Records of a Payment

```csharp
AllowsYouToRetrieveHistoryRecordsOfAPaymentAsync(
    string paymentID,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `paymentID` | `string` | Template, Required | (Required) Unique identifier for a Payment |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string paymentID = "<uuid>";
string xeroTenantId = "<string>";
try
{
    string result = await historyController.AllowsYouToRetrieveHistoryRecordsOfAPaymentAsync(
        paymentID,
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
"\"{ \\\"Id\\\": \\\"cd54cc7b-b721-4207-b11d-7d13c7902f91\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Xero API Partner\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1551311321819)\\\\/\\\", \\\"HistoryRecords\\\": [ { \\\"Changes\\\": \\\"Attached a file\\\", \\\"DateUTCString\\\": \\\"2018-11-08T15:01:21\\\", \\\"DateUTC\\\": \\\"\\\\/Date(1541689281470+0000)\\\\/\\\", \\\"User\\\": \\\"System Generated\\\", \\\"Details\\\": \\\"Attached the file sample2.jpg through the Xero API using Xero API Partner\\\" }, { \\\"Changes\\\": \\\"Credit Applied\\\", \\\"DateUTCString\\\": \\\"2016-10-17T20:46:01\\\", \\\"DateUTC\\\": \\\"\\\\/Date(1476737161173+0000)\\\\/\\\", \\\"User\\\": \\\"System Generated\\\", \\\"Details\\\": \\\"Bank transfer from Business Wells Fargo to My Savings on November 12, 2016 for 20.00.\\\" } ] }\""
```


# Allows You to Create a History Record for a Payment

```csharp
AllowsYouToCreateAHistoryRecordForAPaymentAsync(
    string paymentID,
    string xeroTenantId,
    Models.AllowsYouToCreateAHistoryRecordForAPaymentRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `paymentID` | `string` | Template, Required | (Required) Unique identifier for a Payment |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | [`AllowsYouToCreateAHistoryRecordForAPaymentRequest`](../../doc/models/allows-you-to-create-a-history-record-for-a-payment-request.md) | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
string paymentID = "<uuid>";
string xeroTenantId = "<string>";
AllowsYouToCreateAHistoryRecordForAPaymentRequest body = new AllowsYouToCreateAHistoryRecordForAPaymentRequest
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
    string result = await historyController.AllowsYouToCreateAHistoryRecordForAPaymentAsync(
        paymentID,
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
| 400 | Bad Request | `ApiException` |


# Allows You to Retrieve a History Records of an Prepayment

```csharp
AllowsYouToRetrieveAHistoryRecordsOfAnPrepaymentAsync(
    string prepaymentID,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `prepaymentID` | `string` | Template, Required | (Required) Unique identifier for a PrePayment |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string prepaymentID = "<uuid>";
string xeroTenantId = "<string>";
try
{
    string result = await historyController.AllowsYouToRetrieveAHistoryRecordsOfAnPrepaymentAsync(
        prepaymentID,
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
"\"{ \\\"Id\\\": \\\"cd54cc7b-b721-4207-b11d-7d13c7902f91\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Xero API Partner\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1551311321819)\\\\/\\\", \\\"HistoryRecords\\\": [ { \\\"Changes\\\": \\\"Attached a file\\\", \\\"DateUTCString\\\": \\\"2018-11-08T15:01:21\\\", \\\"DateUTC\\\": \\\"\\\\/Date(1541689281470+0000)\\\\/\\\", \\\"User\\\": \\\"System Generated\\\", \\\"Details\\\": \\\"Attached the file sample2.jpg through the Xero API using Xero API Partner\\\" }, { \\\"Changes\\\": \\\"Credit Applied\\\", \\\"DateUTCString\\\": \\\"2016-10-17T20:46:01\\\", \\\"DateUTC\\\": \\\"\\\\/Date(1476737161173+0000)\\\\/\\\", \\\"User\\\": \\\"System Generated\\\", \\\"Details\\\": \\\"Bank transfer from Business Wells Fargo to My Savings on November 12, 2016 for 20.00.\\\" } ] }\""
```


# Allows You to Create a History Record for an Prepayment

```csharp
AllowsYouToCreateAHistoryRecordForAnPrepaymentAsync(
    string prepaymentID,
    string xeroTenantId,
    Models.AllowsYouToCreateAHistoryRecordForAnPrepaymentRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `prepaymentID` | `string` | Template, Required | (Required) Unique identifier for a PrePayment |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | [`AllowsYouToCreateAHistoryRecordForAnPrepaymentRequest`](../../doc/models/allows-you-to-create-a-history-record-for-an-prepayment-request.md) | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
string prepaymentID = "<uuid>";
string xeroTenantId = "<string>";
AllowsYouToCreateAHistoryRecordForAnPrepaymentRequest body = new AllowsYouToCreateAHistoryRecordForAnPrepaymentRequest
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
    string result = await historyController.AllowsYouToCreateAHistoryRecordForAnPrepaymentAsync(
        prepaymentID,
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
| 400 | Bad Request | `ApiException` |


# Allows You to Retrieve History for Purchase Order

```csharp
AllowsYouToRetrieveHistoryForPurchaseOrderAsync(
    string purchaseOrderID,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `purchaseOrderID` | `string` | Template, Required | (Required) Unique identifier for a PurchaseOrder |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string purchaseOrderID = "<uuid>";
string xeroTenantId = "<string>";
try
{
    string result = await historyController.AllowsYouToRetrieveHistoryForPurchaseOrderAsync(
        purchaseOrderID,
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
"\"{ \\\"Id\\\": \\\"cd54cc7b-b721-4207-b11d-7d13c7902f91\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Xero API Partner\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1551311321819)\\\\/\\\", \\\"HistoryRecords\\\": [ { \\\"Changes\\\": \\\"Attached a file\\\", \\\"DateUTCString\\\": \\\"2018-11-08T15:01:21\\\", \\\"DateUTC\\\": \\\"\\\\/Date(1541689281470+0000)\\\\/\\\", \\\"User\\\": \\\"System Generated\\\", \\\"Details\\\": \\\"Attached the file sample2.jpg through the Xero API using Xero API Partner\\\" }, { \\\"Changes\\\": \\\"Credit Applied\\\", \\\"DateUTCString\\\": \\\"2016-10-17T20:46:01\\\", \\\"DateUTC\\\": \\\"\\\\/Date(1476737161173+0000)\\\\/\\\", \\\"User\\\": \\\"System Generated\\\", \\\"Details\\\": \\\"Bank transfer from Business Wells Fargo to My Savings on November 12, 2016 for 20.00.\\\" } ] }\""
```


# Allows You to Create History Record for Purchase Orders

```csharp
AllowsYouToCreateHistoryRecordForPurchaseOrdersAsync(
    string purchaseOrderID,
    string xeroTenantId,
    Models.AllowsYouToCreateHistoryRecordForPurchaseOrdersRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `purchaseOrderID` | `string` | Template, Required | (Required) Unique identifier for a PurchaseOrder |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | [`AllowsYouToCreateHistoryRecordForPurchaseOrdersRequest`](../../doc/models/allows-you-to-create-history-record-for-purchase-orders-request.md) | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
string purchaseOrderID = "<uuid>";
string xeroTenantId = "<string>";
AllowsYouToCreateHistoryRecordForPurchaseOrdersRequest body = new AllowsYouToCreateHistoryRecordForPurchaseOrdersRequest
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
    string result = await historyController.AllowsYouToCreateHistoryRecordForPurchaseOrdersAsync(
        purchaseOrderID,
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


# Allows You to Retrieve a History Records of an Quote

```csharp
AllowsYouToRetrieveAHistoryRecordsOfAnQuoteAsync(
    string quoteID,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `quoteID` | `string` | Template, Required | (Required) Unique identifier for an Quote |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string quoteID = "<uuid>";
string xeroTenantId = "<string>";
try
{
    string result = await historyController.AllowsYouToRetrieveAHistoryRecordsOfAnQuoteAsync(
        quoteID,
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
"\"{ \\\"Id\\\": \\\"cd54cc7b-b721-4207-b11d-7d13c7902f91\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Xero API Partner\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1551311321819)\\\\/\\\", \\\"HistoryRecords\\\": [ { \\\"Changes\\\": \\\"Attached a file\\\", \\\"DateUTCString\\\": \\\"2018-11-08T15:01:21\\\", \\\"DateUTC\\\": \\\"\\\\/Date(1541689281470+0000)\\\\/\\\", \\\"User\\\": \\\"System Generated\\\", \\\"Details\\\": \\\"Attached the file sample2.jpg through the Xero API using Xero API Partner\\\" }, { \\\"Changes\\\": \\\"Credit Applied\\\", \\\"DateUTCString\\\": \\\"2016-10-17T20:46:01\\\", \\\"DateUTC\\\": \\\"\\\\/Date(1476737161173+0000)\\\\/\\\", \\\"User\\\": \\\"System Generated\\\", \\\"Details\\\": \\\"Bank transfer from Business Wells Fargo to My Savings on November 12, 2016 for 20.00.\\\" } ] }\""
```


# Allows You to Retrieve a History Records of an Quote 1

```csharp
AllowsYouToRetrieveAHistoryRecordsOfAnQuote1Async(
    string quoteID,
    string xeroTenantId,
    Models.AllowsYouToRetrieveAHistoryRecordsOfAnQuoteRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `quoteID` | `string` | Template, Required | (Required) Unique identifier for an Quote |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | [`AllowsYouToRetrieveAHistoryRecordsOfAnQuoteRequest`](../../doc/models/allows-you-to-retrieve-a-history-records-of-an-quote-request.md) | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
string quoteID = "<uuid>";
string xeroTenantId = "<string>";
AllowsYouToRetrieveAHistoryRecordsOfAnQuoteRequest body = new AllowsYouToRetrieveAHistoryRecordsOfAnQuoteRequest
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
    string result = await historyController.AllowsYouToRetrieveAHistoryRecordsOfAnQuote1Async(
        quoteID,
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


# Allows You to Retrieve a History Records of an Receipt

```csharp
AllowsYouToRetrieveAHistoryRecordsOfAnReceiptAsync(
    string receiptID,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `receiptID` | `string` | Template, Required | (Required) Unique identifier for a Receipt |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string receiptID = "<uuid>";
string xeroTenantId = "<string>";
try
{
    string result = await historyController.AllowsYouToRetrieveAHistoryRecordsOfAnReceiptAsync(
        receiptID,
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
"\"{ \\\"Id\\\": \\\"cd54cc7b-b721-4207-b11d-7d13c7902f91\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Xero API Partner\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1551311321819)\\\\/\\\", \\\"HistoryRecords\\\": [ { \\\"Changes\\\": \\\"Attached a file\\\", \\\"DateUTCString\\\": \\\"2018-11-08T15:01:21\\\", \\\"DateUTC\\\": \\\"\\\\/Date(1541689281470+0000)\\\\/\\\", \\\"User\\\": \\\"System Generated\\\", \\\"Details\\\": \\\"Attached the file sample2.jpg through the Xero API using Xero API Partner\\\" }, { \\\"Changes\\\": \\\"Credit Applied\\\", \\\"DateUTCString\\\": \\\"2016-10-17T20:46:01\\\", \\\"DateUTC\\\": \\\"\\\\/Date(1476737161173+0000)\\\\/\\\", \\\"User\\\": \\\"System Generated\\\", \\\"Details\\\": \\\"Bank transfer from Business Wells Fargo to My Savings on November 12, 2016 for 20.00.\\\" } ] }\""
```


# Allows You to Retrieve a History Records of an Receipt 1

```csharp
AllowsYouToRetrieveAHistoryRecordsOfAnReceipt1Async(
    string receiptID,
    string xeroTenantId,
    Models.AllowsYouToRetrieveAHistoryRecordsOfAnReceiptRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `receiptID` | `string` | Template, Required | (Required) Unique identifier for a Receipt |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | [`AllowsYouToRetrieveAHistoryRecordsOfAnReceiptRequest`](../../doc/models/allows-you-to-retrieve-a-history-records-of-an-receipt-request.md) | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
string receiptID = "<uuid>";
string xeroTenantId = "<string>";
AllowsYouToRetrieveAHistoryRecordsOfAnReceiptRequest body = new AllowsYouToRetrieveAHistoryRecordsOfAnReceiptRequest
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
    string result = await historyController.AllowsYouToRetrieveAHistoryRecordsOfAnReceipt1Async(
        receiptID,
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
| 400 | Bad Request | `ApiException` |


# Allows You to Retrieve History for a Repeating Invoice

```csharp
AllowsYouToRetrieveHistoryForARepeatingInvoiceAsync(
    string repeatingInvoiceID,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `repeatingInvoiceID` | `string` | Template, Required | (Required) Unique identifier for a Repeating Invoice |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string repeatingInvoiceID = "<uuid>";
string xeroTenantId = "<string>";
try
{
    string result = await historyController.AllowsYouToRetrieveHistoryForARepeatingInvoiceAsync(
        repeatingInvoiceID,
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
"\"{ \\\"Id\\\": \\\"cd54cc7b-b721-4207-b11d-7d13c7902f91\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Xero API Partner\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1551311321819)\\\\/\\\", \\\"HistoryRecords\\\": [ { \\\"Changes\\\": \\\"Attached a file\\\", \\\"DateUTCString\\\": \\\"2018-11-08T15:01:21\\\", \\\"DateUTC\\\": \\\"\\\\/Date(1541689281470+0000)\\\\/\\\", \\\"User\\\": \\\"System Generated\\\", \\\"Details\\\": \\\"Attached the file sample2.jpg through the Xero API using Xero API Partner\\\" }, { \\\"Changes\\\": \\\"Credit Applied\\\", \\\"DateUTCString\\\": \\\"2016-10-17T20:46:01\\\", \\\"DateUTC\\\": \\\"\\\\/Date(1476737161173+0000)\\\\/\\\", \\\"User\\\": \\\"System Generated\\\", \\\"Details\\\": \\\"Bank transfer from Business Wells Fargo to My Savings on November 12, 2016 for 20.00.\\\" } ] }\""
```


# Allows You to Create History for a Repeating Invoice

```csharp
AllowsYouToCreateHistoryForARepeatingInvoiceAsync(
    string repeatingInvoiceID,
    string xeroTenantId,
    Models.AllowsYouToCreateHistoryForARepeatingInvoiceRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `repeatingInvoiceID` | `string` | Template, Required | (Required) Unique identifier for a Repeating Invoice |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | [`AllowsYouToCreateHistoryForARepeatingInvoiceRequest`](../../doc/models/allows-you-to-create-history-for-a-repeating-invoice-request.md) | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
string repeatingInvoiceID = "<uuid>";
string xeroTenantId = "<string>";
AllowsYouToCreateHistoryForARepeatingInvoiceRequest body = new AllowsYouToCreateHistoryForARepeatingInvoiceRequest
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
    string result = await historyController.AllowsYouToCreateHistoryForARepeatingInvoiceAsync(
        repeatingInvoiceID,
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

