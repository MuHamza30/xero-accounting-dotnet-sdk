# Linked Transactions

```csharp
LinkedTransactionsController linkedTransactionsController = client.LinkedTransactionsController;
```

## Class Name

`LinkedTransactionsController`

## Methods

* [Retrieve Linked Transactions Billable Expenses](../../doc/controllers/linked-transactions.md#retrieve-linked-transactions-billable-expenses)
* [Allows You to Create Linked Transactions Billable Expenses](../../doc/controllers/linked-transactions.md#allows-you-to-create-linked-transactions-billable-expenses)


# Retrieve Linked Transactions Billable Expenses

```csharp
RetrieveLinkedTransactionsBillableExpensesAsync(
    string page,
    string linkedTransactionID,
    string sourceTransactionID,
    string contactID,
    string status,
    string targetTransactionID,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `page` | `string` | Query, Required | Up to 100 linked transactions will be returned in a single API call. Use the page parameter to specify the page to be returned e.g. page=1. |
| `linkedTransactionID` | `string` | Query, Required | The Xero identifier for an Linked Transaction |
| `sourceTransactionID` | `string` | Query, Required | Filter by the SourceTransactionID. Get the linked transactions created from a particular ACCPAY invoice |
| `contactID` | `string` | Query, Required | Filter by the ContactID. Get all the linked transactions that have been assigned to a particular customer. |
| `status` | `string` | Query, Required | Filter by the combination of ContactID and Status. Get  the linked transactions associaed to a  customer and with a status |
| `targetTransactionID` | `string` | Query, Required | Filter by the TargetTransactionID. Get all the linked transactions allocated to a particular ACCREC invoice |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string page = "<integer>";
string linkedTransactionID = "<uuid>";
string sourceTransactionID = "<uuid>";
string contactID = "<uuid>";
string status = "<string>";
string targetTransactionID = "<uuid>";
string xeroTenantId = "<string>";
try
{
    string result = await linkedTransactionsController.RetrieveLinkedTransactionsBillableExpensesAsync(
        page,
        linkedTransactionID,
        sourceTransactionID,
        contactID,
        status,
        targetTransactionID,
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
"\"{ \\\"Id\\\": \\\"516aabd0-e670-48d5-b0eb-10dce4494dd8\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1552348338096)\\\\/\\\", \\\"LinkedTransactions\\\": [ { \\\"LinkedTransactionID\\\": \\\"5cf7d9c0-b9a7-4433-a2dc-ae3c11bba39b\\\", \\\"SourceTransactionID\\\": \\\"aec416dd-38ea-40dc-9f0b-813c8c71f87f\\\", \\\"SourceLineItemID\\\": \\\"77e0b23b-5b79-4f4b-ae20-c9031d41442f\\\", \\\"ContactID\\\": \\\"430fa14a-f945-44d3-9f97-5df5e28441b8\\\", \\\"TargetTransactionID\\\": \\\"83693fc1-5b05-4807-b190-109d4a85dd5f\\\", \\\"TargetLineItemID\\\": \\\"d5128ff1-0f39-4d2a-a6d5-46dfaf5f075c\\\", \\\"Status\\\": \\\"ONDRAFT\\\", \\\"Type\\\": \\\"BILLABLEEXPENSE\\\", \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1552347991000+0000)\\\\/\\\", \\\"SourceTransactionTypeCode\\\": \\\"ACCPAY\\\" } ] }\""
```


# Allows You to Create Linked Transactions Billable Expenses

```csharp
AllowsYouToCreateLinkedTransactionsBillableExpensesAsync(
    string xeroTenantId,
    Models.AllowsYouToCreateLinkedTransactionsBillableExpensesRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | [`AllowsYouToCreateLinkedTransactionsBillableExpensesRequest`](../../doc/models/allows-you-to-create-linked-transactions-billable-expenses-request.md) | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
string xeroTenantId = "<string>";
AllowsYouToCreateLinkedTransactionsBillableExpensesRequest body = new AllowsYouToCreateLinkedTransactionsBillableExpensesRequest
{
    SourceTransactionID = "<uuid>",
    SourceLineItemID = "<uuid>",
    ContactID = "<uuid>",
    TargetTransactionID = "<uuid>",
    TargetLineItemID = "<uuid>",
    LinkedTransactionID = "<uuid>",
    Status = "<string>",
    Type = "<string>",
    SourceTransactionTypeCode = "<string>",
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
    string result = await linkedTransactionsController.AllowsYouToCreateLinkedTransactionsBillableExpensesAsync(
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
"\"{ \\\"Id\\\": \\\"f32b30e5-32d1-42a8-bcc9-5b22828f725c\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1552351054646)\\\\/\\\", \\\"LinkedTransactions\\\": [ { \\\"LinkedTransactionID\\\": \\\"e9684b6c-4df9-45a0-917b-85cc29857008\\\", \\\"SourceTransactionID\\\": \\\"a848644a-f20f-4630-98c3-386bd7505631\\\", \\\"SourceLineItemID\\\": \\\"b0df260d-3cc8-4ced-9bd6-41924f624ed3\\\", \\\"Status\\\": \\\"DRAFT\\\", \\\"Type\\\": \\\"BILLABLEEXPENSE\\\", \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1552351055000+0000)\\\\/\\\", \\\"SourceTransactionTypeCode\\\": \\\"ACCPAY\\\", \\\"ValidationErrors\\\": [ { \\\"Message\\\": \\\"The SourceLineItemID and SourceTransactionID do not match\\\" } ] } ] }\""
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`AFailedRequestDueToValidationErrorException`](../../doc/models/a-failed-request-due-to-validation-error-exception.md) |

