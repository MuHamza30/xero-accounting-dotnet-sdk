# Misc

```csharp
MiscController miscController = client.MiscController;
```

## Class Name

`MiscController`

## Methods

* [Allows You to Retrieve Invoice Reminder Settings](../../doc/controllers/misc.md#allows-you-to-retrieve-invoice-reminder-settings)
* [Allows You to Set the Chart of Accounts the Conversion Date and Conversion Balances](../../doc/controllers/misc.md#allows-you-to-set-the-chart-of-accounts-the-conversion-date-and-conversion-balances)


# Allows You to Retrieve Invoice Reminder Settings

```csharp
AllowsYouToRetrieveInvoiceReminderSettingsAsync(
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string xeroTenantId = "<string>";
try
{
    string result = await miscController.AllowsYouToRetrieveInvoiceReminderSettingsAsync(xeroTenantId);
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```

## Example Response

```
"\"{ \\\"Id\\\": \\\"c7cd0953-c012-4be8-b618-63ce4c2c3494\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1552331430618)\\\\/\\\", \\\"InvoiceReminders\\\": [ { \\\"Enabled\\\": false } ] }\""
```


# Allows You to Set the Chart of Accounts the Conversion Date and Conversion Balances

```csharp
AllowsYouToSetTheChartOfAccountsTheConversionDateAndConversionBalancesAsync(
    string xeroTenantId,
    Models.AllowsYouToSetTheChartOfAccountsTheConversionDateAndConversionBalancesRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | [`AllowsYouToSetTheChartOfAccountsTheConversionDateAndConversionBalancesRequest`](../../doc/models/allows-you-to-set-the-chart-of-accounts-the-conversion-date-and-conversion-balances-request.md) | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
string xeroTenantId = "<string>";
AllowsYouToSetTheChartOfAccountsTheConversionDateAndConversionBalancesRequest body = new AllowsYouToSetTheChartOfAccountsTheConversionDateAndConversionBalancesRequest
{
    ConversionDate = new ConversionDate
    {
        Month = "<integer>",
        Year = "<integer>",
    },
    ConversionBalances = new List<ConversionBalance>
    {
        new ConversionBalance
        {
            AccountCode = "<string>",
            Balance = "<double>",
            BalanceDetails = new List<BalanceDetail>
            {
                new BalanceDetail
                {
                    Balance = "<double>",
                    CurrencyCode = "<string>",
                    CurrencyRate = "<double>",
                },
                new BalanceDetail
                {
                    Balance = "<double>",
                    CurrencyCode = "<string>",
                    CurrencyRate = "<double>",
                },
            },
        },
        new ConversionBalance
        {
            AccountCode = "<string>",
            Balance = "<double>",
            BalanceDetails = new List<BalanceDetail>
            {
                new BalanceDetail
                {
                    Balance = "<double>",
                    CurrencyCode = "<string>",
                    CurrencyRate = "<double>",
                },
                new BalanceDetail
                {
                    Balance = "<double>",
                    CurrencyCode = "<string>",
                    CurrencyRate = "<double>",
                },
            },
        },
    },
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
    string result = await miscController.AllowsYouToSetTheChartOfAccountsTheConversionDateAndConversionBalancesAsync(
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
"\"{ \\\"Id\\\": \\\"80dcb65b-4d14-4350-84e6-1438a809244a\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Java Public Example\\\", \\\"DateTimeUTC\\\": \\\"/Date(1604457589645)/\\\", \\\"ImportSummary\\\": { \\\"Accounts\\\": { \\\"Total\\\": 17, \\\"New\\\": 0, \\\"Updated\\\": 8, \\\"Deleted\\\": 0, \\\"Locked\\\": 0, \\\"System\\\": 9, \\\"Errored\\\": 0, \\\"Present\\\": true, \\\"NewOrUpdated\\\": 8 }, \\\"Organisation\\\": { \\\"Present\\\": false } } }\""
```

