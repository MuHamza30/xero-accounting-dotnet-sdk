# Account ID

```csharp
AccountIDController accountIDController = client.AccountIDController;
```

## Class Name

`AccountIDController`

## Methods

* [Allows You to Retrieve a Single Chart of Accounts](../../doc/controllers/account-id.md#allows-you-to-retrieve-a-single-chart-of-accounts)
* [Allows You to Update a Chart of Accounts](../../doc/controllers/account-id.md#allows-you-to-update-a-chart-of-accounts)
* [Allows You to Delete a Chart of Accounts](../../doc/controllers/account-id.md#allows-you-to-delete-a-chart-of-accounts)


# Allows You to Retrieve a Single Chart of Accounts

```csharp
AllowsYouToRetrieveASingleChartOfAccountsAsync(
    string accountID,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accountID` | `string` | Template, Required | (Required) Unique identifier for retrieving single object |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string accountID = "<uuid>";
string xeroTenantId = "<string>";
try
{
    string result = await accountIDController.AllowsYouToRetrieveASingleChartOfAccountsAsync(
        accountID,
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
"\"{ \\\"Id\\\": \\\"323455cc-9511-4451-a873-248d2983f38e\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Xero API Partner\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1550797359081)\\\\/\\\", \\\"Accounts\\\": [ { \\\"AccountID\\\": \\\"99ce6032-0678-4aa0-8148-240c75fee33a\\\", \\\"Code\\\": \\\"123456\\\", \\\"Name\\\": \\\"FooBar\\\", \\\"Status\\\": \\\"ACTIVE\\\", \\\"Type\\\": \\\"EXPENSE\\\", \\\"TaxType\\\": \\\"INPUT\\\", \\\"Description\\\": \\\"Hello World\\\", \\\"Class\\\": \\\"EXPENSE\\\", \\\"EnablePaymentsToAccount\\\": false, \\\"ShowInExpenseClaims\\\": false, \\\"ReportingCode\\\": \\\"EXP\\\", \\\"ReportingCodeName\\\": \\\"Expense\\\", \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1550797359120+0000)\\\\/\\\" } ] }\""
```


# Allows You to Update a Chart of Accounts

```csharp
AllowsYouToUpdateAChartOfAccountsAsync(
    string accountID,
    string xeroTenantId,
    Models.AllowsYouToUpdateAChartOfAccountsRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accountID` | `string` | Template, Required | (Required) Unique identifier for retrieving single object |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | [`AllowsYouToUpdateAChartOfAccountsRequest`](../../doc/models/allows-you-to-update-a-chart-of-accounts-request.md) | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
string accountID = "<uuid>";
string xeroTenantId = "<string>";
AllowsYouToUpdateAChartOfAccountsRequest body = new AllowsYouToUpdateAChartOfAccountsRequest
{
    Accounts = new List<Account>
    {
        new Account
        {
            Code = "<string>",
            Name = "<string>",
            AccountID = "<uuid>",
            Type = "<string>",
            BankAccountNumber = "<string>",
            Status = "<string>",
            Description = "<string>",
            BankAccountType = "<string>",
            CurrencyCode = "<string>",
            TaxType = "<string>",
            EnablePaymentsToAccount = "<boolean>",
            ShowInExpenseClaims = "<boolean>",
            ReportingCode = "<string>",
            AddToWatchlist = "<boolean>",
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
        new Account
        {
            Code = "<string>",
            Name = "<string>",
            AccountID = "<uuid>",
            Type = "<string>",
            BankAccountNumber = "<string>",
            Status = "<string>",
            Description = "<string>",
            BankAccountType = "<string>",
            CurrencyCode = "<string>",
            TaxType = "<string>",
            EnablePaymentsToAccount = "<boolean>",
            ShowInExpenseClaims = "<boolean>",
            ReportingCode = "<string>",
            AddToWatchlist = "<boolean>",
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
    string result = await accountIDController.AllowsYouToUpdateAChartOfAccountsAsync(
        accountID,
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
"\"{ \\\"Id\\\": \\\"9012e75c-ec08-40a9-ae15-153fc1f35c4d\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Xero API Partner\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1550795389340)\\\\/\\\", \\\"Accounts\\\": [ { \\\"AccountID\\\": \\\"99ce6032-0678-4aa0-8148-240c75fee33a\\\", \\\"Code\\\": \\\"654321\\\", \\\"Name\\\": \\\"BarFoo\\\", \\\"Status\\\": \\\"ACTIVE\\\", \\\"Type\\\": \\\"EXPENSE\\\", \\\"TaxType\\\": \\\"INPUT\\\", \\\"Description\\\": \\\"Good Bye World\\\", \\\"Class\\\": \\\"EXPENSE\\\", \\\"EnablePaymentsToAccount\\\": false, \\\"ShowInExpenseClaims\\\": false, \\\"ReportingCode\\\": \\\"EXP\\\", \\\"ReportingCodeName\\\": \\\"Expense\\\", \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1550795389333+0000)\\\\/\\\" } ] }\""
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | `ApiException` |


# Allows You to Delete a Chart of Accounts

```csharp
AllowsYouToDeleteAChartOfAccountsAsync(
    string accountID,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accountID` | `string` | Template, Required | (Required) Unique identifier for retrieving single object |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string accountID = "<uuid>";
string xeroTenantId = "<string>";
try
{
    string result = await accountIDController.AllowsYouToDeleteAChartOfAccountsAsync(
        accountID,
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
"\"{ \\\"Id\\\": \\\"76bb0543-8efe-4acc-b7f6-67dfcdec37b4\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Xero API Partner\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1550798217216)\\\\/\\\", \\\"Accounts\\\": [ { \\\"AccountID\\\": \\\"7f3c0bec-f3e7-4073-b4d6-cc56dd027ef1\\\", \\\"Code\\\": \\\"123456\\\", \\\"Name\\\": \\\"FooBar\\\", \\\"Status\\\": \\\"DELETED\\\", \\\"Type\\\": \\\"EXPENSE\\\", \\\"TaxType\\\": \\\"INPUT\\\", \\\"Description\\\": \\\"Hello World\\\", \\\"Class\\\": \\\"EXPENSE\\\", \\\"EnablePaymentsToAccount\\\": false, \\\"ShowInExpenseClaims\\\": false, \\\"ReportingCode\\\": \\\"EXP\\\", \\\"ReportingCodeName\\\": \\\"Expense\\\", \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1550798217210+0000)\\\\/\\\" } ] }\""
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | `ApiException` |

