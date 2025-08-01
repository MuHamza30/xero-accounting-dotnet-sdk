# Linked Transaction ID

```csharp
LinkedTransactionIDController linkedTransactionIDController = client.LinkedTransactionIDController;
```

## Class Name

`LinkedTransactionIDController`

## Methods

* [Allows You to Retrieve a Specified Linked Transactions Billable Expenses](../../doc/controllers/linked-transaction-id.md#allows-you-to-retrieve-a-specified-linked-transactions-billable-expenses)
* [Allows You to Update a Specified Linked Transactions Billable Expenses](../../doc/controllers/linked-transaction-id.md#allows-you-to-update-a-specified-linked-transactions-billable-expenses)
* [Allows You to Delete a Specified Linked Transactions Billable Expenses](../../doc/controllers/linked-transaction-id.md#allows-you-to-delete-a-specified-linked-transactions-billable-expenses)


# Allows You to Retrieve a Specified Linked Transactions Billable Expenses

```csharp
AllowsYouToRetrieveASpecifiedLinkedTransactionsBillableExpensesAsync(
    string linkedTransactionID,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `linkedTransactionID` | `string` | Template, Required | (Required) Unique identifier for a LinkedTransaction |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string linkedTransactionID = "<uuid>";
string xeroTenantId = "<string>";
try
{
    string result = await linkedTransactionIDController.AllowsYouToRetrieveASpecifiedLinkedTransactionsBillableExpensesAsync(
        linkedTransactionID,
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
"\"{ \\\"Id\\\": \\\"171ca542-874d-44e2-8930-db9bccd7d88b\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1552348339875)\\\\/\\\", \\\"LinkedTransactions\\\": [ { \\\"LinkedTransactionID\\\": \\\"5cf7d9c0-b9a7-4433-a2dc-ae3c11bba39b\\\", \\\"SourceTransactionID\\\": \\\"aec416dd-38ea-40dc-9f0b-813c8c71f87f\\\", \\\"SourceLineItemID\\\": \\\"77e0b23b-5b79-4f4b-ae20-c9031d41442f\\\", \\\"ContactID\\\": \\\"430fa14a-f945-44d3-9f97-5df5e28441b8\\\", \\\"TargetTransactionID\\\": \\\"83693fc1-5b05-4807-b190-109d4a85dd5f\\\", \\\"TargetLineItemID\\\": \\\"d5128ff1-0f39-4d2a-a6d5-46dfaf5f075c\\\", \\\"Status\\\": \\\"ONDRAFT\\\", \\\"Type\\\": \\\"BILLABLEEXPENSE\\\", \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1552347991000+0000)\\\\/\\\", \\\"SourceTransactionTypeCode\\\": \\\"ACCPAY\\\" } ] }\""
```


# Allows You to Update a Specified Linked Transactions Billable Expenses

```csharp
AllowsYouToUpdateASpecifiedLinkedTransactionsBillableExpensesAsync(
    string linkedTransactionID,
    string xeroTenantId,
    Models.AllowsYouToUpdateASpecifiedLinkedTransactionsBillableExpensesRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `linkedTransactionID` | `string` | Template, Required | (Required) Unique identifier for a LinkedTransaction |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | [`AllowsYouToUpdateASpecifiedLinkedTransactionsBillableExpensesRequest`](../../doc/models/allows-you-to-update-a-specified-linked-transactions-billable-expenses-request.md) | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
string linkedTransactionID = "<uuid>";
string xeroTenantId = "<string>";
AllowsYouToUpdateASpecifiedLinkedTransactionsBillableExpensesRequest body = new AllowsYouToUpdateASpecifiedLinkedTransactionsBillableExpensesRequest
{
    LinkedTransactions = new List<LinkedTransaction>
    {
        new LinkedTransaction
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
        },
        new LinkedTransaction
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
        },
    },
};

try
{
    string result = await linkedTransactionIDController.AllowsYouToUpdateASpecifiedLinkedTransactionsBillableExpensesAsync(
        linkedTransactionID,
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
"\"{ \\\"Id\\\": \\\"bd364af7-08f0-432b-81db-c1e5ba05f3dd\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1552351488159)\\\\/\\\", \\\"LinkedTransactions\\\": [ { \\\"LinkedTransactionID\\\": \\\"e9684b6c-4df9-45a0-917b-85cc29857008\\\", \\\"SourceTransactionID\\\": \\\"a848644a-f20f-4630-98c3-386bd7505631\\\", \\\"SourceLineItemID\\\": \\\"b0df260d-3cc8-4ced-9bd6-41924f624ed3\\\", \\\"ContactID\\\": \\\"4e1753b9-018a-4775-b6aa-1bc7871cfee3\\\", \\\"Status\\\": \\\"DRAFT\\\", \\\"Type\\\": \\\"BILLABLEEXPENSE\\\", \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1552351055000+0000)\\\\/\\\", \\\"SourceTransactionTypeCode\\\": \\\"ACCPAY\\\" } ] }\""
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | `ApiException` |


# Allows You to Delete a Specified Linked Transactions Billable Expenses

```csharp
AllowsYouToDeleteASpecifiedLinkedTransactionsBillableExpensesAsync(
    string linkedTransactionID,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `linkedTransactionID` | `string` | Template, Required | (Required) Unique identifier for a LinkedTransaction |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<dynamic>`

## Example Usage

```csharp
string linkedTransactionID = "<uuid>";
string xeroTenantId = "<string>";
try
{
    dynamic result = await linkedTransactionIDController.AllowsYouToDeleteASpecifiedLinkedTransactionsBillableExpensesAsync(
        linkedTransactionID,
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

