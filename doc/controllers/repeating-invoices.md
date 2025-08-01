# Repeating Invoices

```csharp
RepeatingInvoicesController repeatingInvoicesController = client.RepeatingInvoicesController;
```

## Class Name

`RepeatingInvoicesController`


# Allows You to Retrieve Any Repeating Invoices

```csharp
AllowsYouToRetrieveAnyRepeatingInvoicesAsync(
    string mWhere,
    string order,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `mWhere` | `string` | Query, Required | Filter by an any element |
| `order` | `string` | Query, Required | Order by an any element |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string mWhere = "<string>";
string order = "<string>";
string xeroTenantId = "<string>";
try
{
    string result = await repeatingInvoicesController.AllowsYouToRetrieveAnyRepeatingInvoicesAsync(
        mWhere,
        order,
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
"\"{ \\\"Id\\\": \\\"b336833d-a3a8-4a67-ab4c-6280b3ad87b0\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1553805183228)\\\\/\\\", \\\"RepeatingInvoices\\\": [ { \\\"Schedule\\\": { \\\"Period\\\": 1, \\\"Unit\\\": \\\"MONTHLY\\\", \\\"DueDate\\\": 10, \\\"DueDateType\\\": \\\"OFFOLLOWINGMONTH\\\", \\\"StartDate\\\": \\\"\\\\/Date(1555286400000+0000)\\\\/\\\", \\\"EndDate\\\": \\\"\\\\/Date(1569801600000+0000)\\\\/\\\", \\\"NextScheduledDate\\\": \\\"\\\\/Date(1555286400000+0000)\\\\/\\\" }, \\\"RepeatingInvoiceID\\\": \\\"428c0d75-909f-4b04-8403-a48dc27283b0\\\", \\\"Type\\\": \\\"ACCREC\\\", \\\"Reference\\\": \\\"[Week]\\\", \\\"HasAttachments\\\": true, \\\"ID\\\": \\\"428c0d75-909f-4b04-8403-a48dc27283b0\\\", \\\"Contact\\\": { \\\"ContactID\\\": \\\"430fa14a-f945-44d3-9f97-5df5e28441b8\\\", \\\"Name\\\": \\\"Liam Gallagher\\\", \\\"Addresses\\\": [], \\\"Phones\\\": [], \\\"ContactGroups\\\": [], \\\"ContactPersons\\\": [], \\\"HasValidationErrors\\\": false }, \\\"Status\\\": \\\"AUTHORISED\\\", \\\"LineAmountTypes\\\": \\\"Exclusive\\\", \\\"LineItems\\\": [ { \\\"Description\\\": \\\"Guitars Fender Strat\\\", \\\"UnitAmount\\\": 5000.00, \\\"TaxType\\\": \\\"OUTPUT2\\\", \\\"TaxAmount\\\": 750.00, \\\"LineAmount\\\": 5000.00, \\\"AccountCode\\\": \\\"200\\\", \\\"Tracking\\\": [], \\\"Quantity\\\": 1.0000, \\\"LineItemID\\\": \\\"13a8353c-d2af-4d5b-920c-438449f08900\\\", \\\"DiscountEnteredAsPercent\\\": true } ], \\\"SubTotal\\\": 5000.00, \\\"TotalTax\\\": 750.00, \\\"Total\\\": 5750.00, \\\"CurrencyCode\\\": \\\"NZD\\\" } ] }\""
```

