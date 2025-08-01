# Accounts

```csharp
AccountsController accountsController = client.AccountsController;
```

## Class Name

`AccountsController`

## Methods

* [Allows You to Retrieve the Full Chart of Accounts](../../doc/controllers/accounts.md#allows-you-to-retrieve-the-full-chart-of-accounts)
* [Allows You to Create a New Chart of Accounts](../../doc/controllers/accounts.md#allows-you-to-create-a-new-chart-of-accounts)


# Allows You to Retrieve the Full Chart of Accounts

```csharp
AllowsYouToRetrieveTheFullChartOfAccountsAsync(
    string mWhere,
    string order,
    string ifModifiedSince,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `mWhere` | `string` | Query, Required | Filter by an any element |
| `order` | `string` | Query, Required | Order by an any element |
| `ifModifiedSince` | `string` | Header, Required | Only records created or modified since this timestamp will be returned |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string mWhere = "<string>";
string order = "<string>";
string ifModifiedSince = "<dateTime>";
string xeroTenantId = "<string>";
try
{
    string result = await accountsController.AllowsYouToRetrieveTheFullChartOfAccountsAsync(
        mWhere,
        order,
        ifModifiedSince,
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
"\"{ \\\"Accounts\\\": [{ \\\"AccountID\\\": \\\"ebd06280-af70-4bed-97c6-7451a454ad85\\\", \\\"Code\\\": \\\"091\\\", \\\"Name\\\": \\\"Business Savings Account\\\", \\\"Type\\\": \\\"BANK\\\", \\\"TaxType\\\": \\\"NONE\\\", \\\"EnablePaymentsToAccount\\\": false, \\\"BankAccountNumber\\\": \\\"0209087654321050\\\", \\\"BankAccountType\\\": \\\"BANK\\\", \\\"CurrencyCode\\\": \\\"NZD\\\" },{ \\\"AccountID\\\": \\\"7d05a53d-613d-4eb2-a2fc-dcb6adb80b80\\\", \\\"Code\\\": \\\"200\\\", \\\"Name\\\": \\\"Sales\\\", \\\"Type\\\": \\\"REVENUE\\\", \\\"TaxType\\\": \\\"OUTPUT2\\\", \\\"Description\\\": \\\"Income from any normal business activity\\\", \\\"EnablePaymentsToAccount\\\": false }] }\""
```


# Allows You to Create a New Chart of Accounts

```csharp
AllowsYouToCreateANewChartOfAccountsAsync(
    string xeroTenantId,
    Models.AllowsYouToCreateANewChartOfAccountsRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | [`AllowsYouToCreateANewChartOfAccountsRequest`](../../doc/models/allows-you-to-create-a-new-chart-of-accounts-request.md) | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
string xeroTenantId = "<string>";
AllowsYouToCreateANewChartOfAccountsRequest body = new AllowsYouToCreateANewChartOfAccountsRequest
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
};

try
{
    string result = await accountsController.AllowsYouToCreateANewChartOfAccountsAsync(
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
"\"{ \\\"Id\\\": \\\"11814c9d-3b5e-492e-93b0-fad16bf3244f\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Xero API Partner\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1550793549392)\\\\/\\\", \\\"Accounts\\\": [ { \\\"AccountID\\\": \\\"66b262e2-561e-423e-8937-47d558f13442\\\", \\\"Code\\\": \\\"123456\\\", \\\"Name\\\": \\\"Foobar\\\", \\\"Status\\\": \\\"ACTIVE\\\", \\\"Type\\\": \\\"EXPENSE\\\", \\\"TaxType\\\": \\\"INPUT\\\", \\\"Description\\\": \\\"Hello World\\\", \\\"Class\\\": \\\"EXPENSE\\\", \\\"EnablePaymentsToAccount\\\": false, \\\"ShowInExpenseClaims\\\": false, \\\"ReportingCode\\\": \\\"EXP\\\", \\\"ReportingCodeName\\\": \\\"Expense\\\", \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1550793549320+0000)\\\\/\\\" } ] }\""
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | `ApiException` |

