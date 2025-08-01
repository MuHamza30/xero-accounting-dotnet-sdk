# Bank Transfers

```csharp
BankTransfersController bankTransfersController = client.BankTransfersController;
```

## Class Name

`BankTransfersController`

## Methods

* [Allows You to Retrieve All Bank Transfers](../../doc/controllers/bank-transfers.md#allows-you-to-retrieve-all-bank-transfers)
* [Allows You to Create a Bank Transfers](../../doc/controllers/bank-transfers.md#allows-you-to-create-a-bank-transfers)


# Allows You to Retrieve All Bank Transfers

```csharp
AllowsYouToRetrieveAllBankTransfersAsync(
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
    string result = await bankTransfersController.AllowsYouToRetrieveAllBankTransfersAsync(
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
"\"{ \\\"Id\\\": \\\"dfc0d130-9007-4a98-a5ef-6f01700f18e2\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Xero API Partner\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1551311318988)\\\\/\\\", \\\"BankTransfers\\\": [ { \\\"BankTransferID\\\": \\\"6221458a-ef7a-4d5f-9b1c-1b96ce03833c\\\", \\\"CreatedDateUTCString\\\": \\\"2016-10-17T20:46:01\\\", \\\"CreatedDateUTC\\\": \\\"\\\\/Date(1476737161140+0000)\\\\/\\\", \\\"DateString\\\": \\\"2016-11-12T21:10:00\\\", \\\"Date\\\": \\\"\\\\/Date(1478985000000+0000)\\\\/\\\", \\\"FromBankAccount\\\": { \\\"AccountID\\\": \\\"6f7594f2-f059-4d56-9e67-47ac9733bfe9\\\", \\\"Name\\\": \\\"Business Wells Fargo\\\" }, \\\"ToBankAccount\\\": { \\\"AccountID\\\": \\\"7e5e243b-9fcd-4aef-8e3a-c70be1e39bfa\\\", \\\"Name\\\": \\\"My Savings\\\" }, \\\"Amount\\\": 20.00, \\\"FromBankTransactionID\\\": \\\"a3eca480-bc04-4292-9bbd-5c57b8ba12b4\\\", \\\"ToBankTransactionID\\\": \\\"4ca13f40-f3a0-4530-a442-a600f5696118\\\", \\\"HasAttachments\\\": true }, { \\\"BankTransferID\\\": \\\"9f0153d5-617c-4903-887b-3875807aa27a\\\", \\\"CreatedDateUTCString\\\": \\\"2016-10-21T23:28:42\\\", \\\"CreatedDateUTC\\\": \\\"\\\\/Date(1477092522333+0000)\\\\/\\\", \\\"DateString\\\": \\\"2016-10-19T20:10:00\\\", \\\"Date\\\": \\\"\\\\/Date(1476907800000+0000)\\\\/\\\", \\\"FromBankAccount\\\": { \\\"AccountID\\\": \\\"6f7594f2-f059-4d56-9e67-47ac9733bfe9\\\", \\\"Name\\\": \\\"Business Wells Fargo\\\" }, \\\"ToBankAccount\\\": { \\\"AccountID\\\": \\\"7e5e243b-9fcd-4aef-8e3a-c70be1e39bfa\\\", \\\"Name\\\": \\\"My Savings\\\" }, \\\"Amount\\\": 20.00, \\\"FromBankTransactionID\\\": \\\"cb74287e-5682-4973-b354-93e2c7a836d3\\\", \\\"ToBankTransactionID\\\": \\\"4c48ba6c-f318-4405-aee6-b5efa2c70f55\\\", \\\"HasAttachments\\\": false } ] }\""
```


# Allows You to Create a Bank Transfers

```csharp
AllowsYouToCreateABankTransfersAsync(
    string xeroTenantId,
    Models.AllowsYouToCreateABankTransfersRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | [`AllowsYouToCreateABankTransfersRequest`](../../doc/models/allows-you-to-create-a-bank-transfers-request.md) | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
string xeroTenantId = "<string>";
AllowsYouToCreateABankTransfersRequest body = new AllowsYouToCreateABankTransfersRequest
{
    BankTransfers = new List<BankTransfer>
    {
        new BankTransfer
        {
            FromBankAccount = new FromBankAccount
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
            ToBankAccount = new ToBankAccount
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
            Amount = "<double>",
            Date = "<string>",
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
        new BankTransfer
        {
            FromBankAccount = new FromBankAccount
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
            ToBankAccount = new ToBankAccount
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
            Amount = "<double>",
            Date = "<string>",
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
    string result = await bankTransfersController.AllowsYouToCreateABankTransfersAsync(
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
"\"{ \\\"Id\\\": \\\"ae767b68-affd-4e17-bac0-83eaf1854dcd\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Xero API Partner\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1551311317475)\\\\/\\\", \\\"BankTransfers\\\": [ { \\\"BankTransferID\\\": \\\"76eea4b6-f026-464c-b6f3-5fb39a196145\\\", \\\"DateString\\\": \\\"2019-02-27T00:00:00\\\", \\\"Date\\\": \\\"\\\\/Date(1551225600000+0000)\\\\/\\\", \\\"FromBankAccount\\\": { \\\"AccountID\\\": \\\"7e5e243b-9fcd-4aef-8e3a-c70be1e39bfa\\\", \\\"Code\\\": \\\"090\\\", \\\"Name\\\": \\\"My Savings\\\" }, \\\"ToBankAccount\\\": { \\\"AccountID\\\": \\\"6f7594f2-f059-4d56-9e67-47ac9733bfe9\\\", \\\"Code\\\": \\\"088\\\", \\\"Name\\\": \\\"Business Wells Fargo\\\" }, \\\"Amount\\\": 50.00, \\\"FromBankTransactionID\\\": \\\"e4059952-5acb-4a56-b076-53fad85f2930\\\", \\\"ToBankTransactionID\\\": \\\"88e4ac17-293b-4e5a-8d8b-3ce3a0b1ee17\\\", \\\"CurrencyRate\\\": 1.000000, \\\"ValidationErrors\\\": [] } ] }\""
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`AFailedRequestDueToValidationErrorException`](../../doc/models/a-failed-request-due-to-validation-error-exception.md) |

