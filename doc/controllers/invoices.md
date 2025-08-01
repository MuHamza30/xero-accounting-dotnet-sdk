# Invoices

```csharp
InvoicesController invoicesController = client.InvoicesController;
```

## Class Name

`InvoicesController`

## Methods

* [Allows You to Retrieve Any Sales Invoices or Purchase Bills](../../doc/controllers/invoices.md#allows-you-to-retrieve-any-sales-invoices-or-purchase-bills)
* [Allows You to Create One or More Sales Invoices or Purchase Bills](../../doc/controllers/invoices.md#allows-you-to-create-one-or-more-sales-invoices-or-purchase-bills)
* [Allows You to Update or Create One or More Sales Invoices or Purchase Bills](../../doc/controllers/invoices.md#allows-you-to-update-or-create-one-or-more-sales-invoices-or-purchase-bills)


# Allows You to Retrieve Any Sales Invoices or Purchase Bills

```csharp
AllowsYouToRetrieveAnySalesInvoicesOrPurchaseBillsAsync(
    string mWhere,
    string order,
    string iDs,
    string invoiceNumbers,
    string contactIDs,
    string statuses,
    string page,
    string includeArchived,
    string createdByMyApp,
    string unitdp,
    string ifModifiedSince,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `mWhere` | `string` | Query, Required | Filter by an any element |
| `order` | `string` | Query, Required | Order by an any element |
| `iDs` | `string` | Query, Required | Filter by a comma-separated list of InvoicesIDs. |
| `invoiceNumbers` | `string` | Query, Required | Filter by a comma-separated list of InvoiceNumbers. |
| `contactIDs` | `string` | Query, Required | Filter by a comma-separated list of ContactIDs. |
| `statuses` | `string` | Query, Required | Filter by a comma-separated list Statuses. For faster response times we recommend using these explicit parameters instead of passing OR conditions into the Where filter. |
| `page` | `string` | Query, Required | e.g. page=1 – Up to 100 invoices will be returned in a single API call with line items shown for each invoice |
| `includeArchived` | `string` | Query, Required | e.g. includeArchived=true - Contacts with a status of ARCHIVED will be included in the response |
| `createdByMyApp` | `string` | Query, Required | When set to true you'll only retrieve Invoices created by your app |
| `unitdp` | `string` | Query, Required | e.g. unitdp=4 – (Unit Decimal Places) You can opt in to use four decimal places for unit amounts |
| `ifModifiedSince` | `string` | Header, Required | Only records created or modified since this timestamp will be returned |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string mWhere = "<string>";
string order = "<string>";
string iDs = "<uuid>,<uuid>";
string invoiceNumbers = "<string>,<string>";
string contactIDs = "<uuid>,<uuid>";
string statuses = "<string>,<string>";
string page = "<integer>";
string includeArchived = "<boolean>";
string createdByMyApp = "<boolean>";
string unitdp = "<integer>";
string ifModifiedSince = "<dateTime>";
string xeroTenantId = "<string>";
try
{
    string result = await invoicesController.AllowsYouToRetrieveAnySalesInvoicesOrPurchaseBillsAsync(
        mWhere,
        order,
        iDs,
        invoiceNumbers,
        contactIDs,
        statuses,
        page,
        includeArchived,
        createdByMyApp,
        unitdp,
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
"\"{ \\\"Id\\\": \\\"900c500b-e83c-4ce2-902a-b8ba04751748\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1552326816230)\\\\/\\\", \\\"Invoices\\\": [ { \\\"Type\\\": \\\"ACCREC\\\", \\\"InvoiceID\\\": \\\"d4956132-ed94-4dd7-9eaa-aa22dfdf06f2\\\", \\\"InvoiceNumber\\\": \\\"INV-0001\\\", \\\"Reference\\\": \\\"Red Fish, Blue Fish\\\", \\\"Payments\\\": [], \\\"CreditNotes\\\": [], \\\"Prepayments\\\": [], \\\"Overpayments\\\": [], \\\"AmountDue\\\": 0.00, \\\"AmountPaid\\\": 0.00, \\\"AmountCredited\\\": 0.00, \\\"SentToContact\\\": true, \\\"CurrencyRate\\\": 1.000000, \\\"HasErrors\\\": false, \\\"IsDiscounted\\\": false, \\\"HasAttachments\\\": false, \\\"RepeatingInvoiceID\\\": \\\"428c0d75-909f-4b04-8403-a48dc27283b0\\\", \\\"Contact\\\": { \\\"ContactID\\\": \\\"a3675fc4-f8dd-4f03-ba5b-f1870566bcd7\\\", \\\"Name\\\": \\\"Barney Rubble-83203\\\", \\\"Addresses\\\": [], \\\"Phones\\\": [], \\\"ContactGroups\\\": [], \\\"ContactPersons\\\": [], \\\"HasValidationErrors\\\": false }, \\\"DateString\\\": \\\"2018-10-20T00:00:00\\\", \\\"Date\\\": \\\"\\\\/Date(1539993600000+0000)\\\\/\\\", \\\"DueDateString\\\": \\\"2018-12-30T00:00:00\\\", \\\"DueDate\\\": \\\"\\\\/Date(1546128000000+0000)\\\\/\\\", \\\"Status\\\": \\\"VOIDED\\\", \\\"LineAmountTypes\\\": \\\"Exclusive\\\", \\\"LineItems\\\": [], \\\"SubTotal\\\": 40.00, \\\"TotalTax\\\": 0.00, \\\"Total\\\": 40.00, \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1541176290160+0000)\\\\/\\\", \\\"CurrencyCode\\\": \\\"NZD\\\" }, { \\\"Type\\\": \\\"ACCREC\\\", \\\"InvoiceID\\\": \\\"046d8a6d-1ae1-4b4d-9340-5601bdf41b87\\\", \\\"InvoiceNumber\\\": \\\"INV-0002\\\", \\\"Reference\\\": \\\"Red Fish, Blue Fish\\\", \\\"Payments\\\": [ { \\\"PaymentID\\\": \\\"99ea7f6b-c513-4066-bc27-b7c65dcd76c2\\\", \\\"Date\\\": \\\"\\\\/Date(1543449600000+0000)\\\\/\\\", \\\"Amount\\\": 46.00, \\\"CurrencyRate\\\": 1.000000, \\\"HasAccount\\\": false, \\\"HasValidationErrors\\\": false } ], \\\"CreditNotes\\\": [], \\\"Prepayments\\\": [], \\\"Overpayments\\\": [], \\\"AmountDue\\\": 0.00, \\\"AmountPaid\\\": 46.00, \\\"AmountCredited\\\": 0.00, \\\"SentToContact\\\": true, \\\"CurrencyRate\\\": 1.000000, \\\"HasErrors\\\": false, \\\"IsDiscounted\\\": false, \\\"HasAttachments\\\": false, \\\"Contact\\\": { \\\"ContactID\\\": \\\"a3675fc4-f8dd-4f03-ba5b-f1870566bcd7\\\", \\\"Name\\\": \\\"Barney Rubble-83203\\\", \\\"Addresses\\\": [], \\\"Phones\\\": [], \\\"ContactGroups\\\": [], \\\"ContactPersons\\\": [], \\\"HasValidationErrors\\\": false }, \\\"DateString\\\": \\\"2018-10-20T00:00:00\\\", \\\"Date\\\": \\\"\\\\/Date(1539993600000+0000)\\\\/\\\", \\\"DueDateString\\\": \\\"2018-12-30T00:00:00\\\", \\\"DueDate\\\": \\\"\\\\/Date(1546128000000+0000)\\\\/\\\", \\\"Status\\\": \\\"PAID\\\", \\\"LineAmountTypes\\\": \\\"Exclusive\\\", \\\"LineItems\\\": [], \\\"SubTotal\\\": 40.00, \\\"TotalTax\\\": 6.00, \\\"Total\\\": 46.00, \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1541176592690+0000)\\\\/\\\", \\\"CurrencyCode\\\": \\\"NZD\\\", \\\"FullyPaidOnDate\\\": \\\"\\\\/Date(1543449600000+0000)\\\\/\\\" }, { \\\"Type\\\": \\\"ACCREC\\\", \\\"InvoiceID\\\": \\\"7ef31b20-de17-4312-8382-412f869b1510\\\", \\\"InvoiceNumber\\\": \\\"INV-0003\\\", \\\"Reference\\\": \\\"\\\", \\\"Payments\\\": [], \\\"CreditNotes\\\": [], \\\"Prepayments\\\": [], \\\"Overpayments\\\": [], \\\"AmountDue\\\": 115.00, \\\"AmountPaid\\\": 0.00, \\\"AmountCredited\\\": 0.00, \\\"CurrencyRate\\\": 1.000000, \\\"HasErrors\\\": false, \\\"IsDiscounted\\\": false, \\\"HasAttachments\\\": false, \\\"Contact\\\": { \\\"ContactID\\\": \\\"a3675fc4-f8dd-4f03-ba5b-f1870566bcd7\\\", \\\"Name\\\": \\\"Barney Rubble-83203\\\", \\\"Addresses\\\": [], \\\"Phones\\\": [], \\\"ContactGroups\\\": [], \\\"ContactPersons\\\": [], \\\"HasValidationErrors\\\": false }, \\\"DateString\\\": \\\"2018-11-02T00:00:00\\\", \\\"Date\\\": \\\"\\\\/Date(1541116800000+0000)\\\\/\\\", \\\"DueDateString\\\": \\\"2018-11-07T00:00:00\\\", \\\"DueDate\\\": \\\"\\\\/Date(1541548800000+0000)\\\\/\\\", \\\"Status\\\": \\\"AUTHORISED\\\", \\\"LineAmountTypes\\\": \\\"Exclusive\\\", \\\"LineItems\\\": [], \\\"SubTotal\\\": 100.00, \\\"TotalTax\\\": 15.00, \\\"Total\\\": 115.00, \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1541176648927+0000)\\\\/\\\", \\\"CurrencyCode\\\": \\\"NZD\\\" } ] }\""
```


# Allows You to Create One or More Sales Invoices or Purchase Bills

```csharp
AllowsYouToCreateOneOrMoreSalesInvoicesOrPurchaseBillsAsync(
    bool summarizeErrors,
    string unitdp,
    string xeroTenantId,
    Models.AllowsYouToCreateOneOrMoreSalesInvoicesOrPurchaseBillsRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `summarizeErrors` | `bool` | Query, Required | If false return 200 OK and mix of successfully created objects and any with validation errors |
| `unitdp` | `string` | Query, Required | e.g. unitdp=4 – (Unit Decimal Places) You can opt in to use four decimal places for unit amounts |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | [`AllowsYouToCreateOneOrMoreSalesInvoicesOrPurchaseBillsRequest`](../../doc/models/allows-you-to-create-one-or-more-sales-invoices-or-purchase-bills-request.md) | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
bool summarizeErrors = false;
string unitdp = "<integer>";
string xeroTenantId = "<string>";
AllowsYouToCreateOneOrMoreSalesInvoicesOrPurchaseBillsRequest body = new AllowsYouToCreateOneOrMoreSalesInvoicesOrPurchaseBillsRequest
{
    Invoices = new List<Invoice>
    {
        new Invoice
        {
            Type = "<string>",
            Contact = new Contact
            {
                MValue = "<Error: Too many levels of nesting to fake this schema>",
            },
            LineItems = new List<LineItem>
            {
                new LineItem
                {
                    MValue = "<Error: Too many levels of nesting to fake this schema>",
                },
                new LineItem
                {
                    MValue = "<Error: Too many levels of nesting to fake this schema>",
                },
            },
            Date = "<string>",
            DueDate = "<string>",
            LineAmountTypes = new LineAmountTypes
            {
                MValue = "<Error: Too many levels of nesting to fake this schema>",
            },
            InvoiceNumber = "<string>",
            Reference = "<string>",
            BrandingThemeID = "<uuid>",
            Url = "<string>",
            CurrencyCode = "<string>",
            CurrencyRate = "<double>",
            Status = "<string>",
            SentToContact = "<boolean>",
            ExpectedPaymentDate = "<string>",
            PlannedPaymentDate = "<string>",
            InvoiceID = "<uuid>",
            RepeatingInvoiceID = "<uuid>",
            Attachments = new List<Attachment>
            {
                new Attachment
                {
                    MValue = "<Error: Too many levels of nesting to fake this schema>",
                },
                new Attachment
                {
                    MValue = "<Error: Too many levels of nesting to fake this schema>",
                },
            },
            HasErrors = "false",
            StatusAttributeString = "<string>",
            ValidationErrors = new List<ValidationError9>
            {
                new ValidationError9
                {
                    MValue = "<Error: Too many levels of nesting to fake this schema>",
                },
                new ValidationError9
                {
                    MValue = "<Error: Too many levels of nesting to fake this schema>",
                },
            },
            Warnings = new List<Warning>
            {
                new Warning
                {
                    MValue = "<Error: Too many levels of nesting to fake this schema>",
                },
                new Warning
                {
                    MValue = "<Error: Too many levels of nesting to fake this schema>",
                },
            },
        },
        new Invoice
        {
            Type = "<string>",
            Contact = new Contact
            {
                MValue = "<Error: Too many levels of nesting to fake this schema>",
            },
            LineItems = new List<LineItem>
            {
                new LineItem
                {
                    MValue = "<Error: Too many levels of nesting to fake this schema>",
                },
                new LineItem
                {
                    MValue = "<Error: Too many levels of nesting to fake this schema>",
                },
            },
            Date = "<string>",
            DueDate = "<string>",
            LineAmountTypes = new LineAmountTypes
            {
                MValue = "<Error: Too many levels of nesting to fake this schema>",
            },
            InvoiceNumber = "<string>",
            Reference = "<string>",
            BrandingThemeID = "<uuid>",
            Url = "<string>",
            CurrencyCode = "<string>",
            CurrencyRate = "<double>",
            Status = "<string>",
            SentToContact = "<boolean>",
            ExpectedPaymentDate = "<string>",
            PlannedPaymentDate = "<string>",
            InvoiceID = "<uuid>",
            RepeatingInvoiceID = "<uuid>",
            Attachments = new List<Attachment>
            {
                new Attachment
                {
                    MValue = "<Error: Too many levels of nesting to fake this schema>",
                },
                new Attachment
                {
                    MValue = "<Error: Too many levels of nesting to fake this schema>",
                },
            },
            HasErrors = "false",
            StatusAttributeString = "<string>",
            ValidationErrors = new List<ValidationError9>
            {
                new ValidationError9
                {
                    MValue = "<Error: Too many levels of nesting to fake this schema>",
                },
                new ValidationError9
                {
                    MValue = "<Error: Too many levels of nesting to fake this schema>",
                },
            },
            Warnings = new List<Warning>
            {
                new Warning
                {
                    MValue = "<Error: Too many levels of nesting to fake this schema>",
                },
                new Warning
                {
                    MValue = "<Error: Too many levels of nesting to fake this schema>",
                },
            },
        },
    },
};

try
{
    string result = await invoicesController.AllowsYouToCreateOneOrMoreSalesInvoicesOrPurchaseBillsAsync(
        summarizeErrors,
        unitdp,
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
"\"{ \\\"Id\\\": \\\"ccece84a-075c-4fcd-9073-149d4f7a91cf\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1552327126164)\\\\/\\\", \\\"Invoices\\\": [ { \\\"Type\\\": \\\"ACCREC\\\", \\\"InvoiceID\\\": \\\"ed255415-e141-4150-aab7-89c3bbbb851c\\\", \\\"InvoiceNumber\\\": \\\"INV-0007\\\", \\\"Reference\\\": \\\"Website Design\\\", \\\"Prepayments\\\": [], \\\"Overpayments\\\": [], \\\"AmountDue\\\": 40.00, \\\"AmountPaid\\\": 0.00, \\\"SentToContact\\\": false, \\\"CurrencyRate\\\": 1.000000, \\\"HasErrors\\\": false, \\\"IsDiscounted\\\": false, \\\"Contact\\\": { \\\"ContactID\\\": \\\"430fa14a-f945-44d3-9f97-5df5e28441b8\\\", \\\"ContactStatus\\\": \\\"ACTIVE\\\", \\\"Name\\\": \\\"Liam Gallagher\\\", \\\"FirstName\\\": \\\"Liam\\\", \\\"LastName\\\": \\\"Gallagher\\\", \\\"EmailAddress\\\": \\\"liam@rockstar.com\\\", \\\"BankAccountDetails\\\": \\\"\\\", \\\"Addresses\\\": [ { \\\"AddressType\\\": \\\"STREET\\\", \\\"City\\\": \\\"\\\", \\\"Region\\\": \\\"\\\", \\\"PostalCode\\\": \\\"\\\", \\\"Country\\\": \\\"\\\", \\\"AttentionTo\\\": \\\"\\\" }, { \\\"AddressType\\\": \\\"POBOX\\\", \\\"City\\\": \\\"Anytown\\\", \\\"Region\\\": \\\"NY\\\", \\\"PostalCode\\\": \\\"10101\\\", \\\"Country\\\": \\\"USA\\\", \\\"AttentionTo\\\": \\\"\\\" } ], \\\"Phones\\\": [ { \\\"PhoneType\\\": \\\"DEFAULT\\\", \\\"PhoneNumber\\\": \\\"222-2222\\\", \\\"PhoneAreaCode\\\": \\\"212\\\", \\\"PhoneCountryCode\\\": \\\"\\\" }, { \\\"PhoneType\\\": \\\"DDI\\\", \\\"PhoneNumber\\\": \\\"\\\", \\\"PhoneAreaCode\\\": \\\"\\\", \\\"PhoneCountryCode\\\": \\\"\\\" }, { \\\"PhoneType\\\": \\\"FAX\\\", \\\"PhoneNumber\\\": \\\"333-2233\\\", \\\"PhoneAreaCode\\\": \\\"212\\\", \\\"PhoneCountryCode\\\": \\\"\\\" }, { \\\"PhoneType\\\": \\\"MOBILE\\\", \\\"PhoneNumber\\\": \\\"444-3433\\\", \\\"PhoneAreaCode\\\": \\\"212\\\", \\\"PhoneCountryCode\\\": \\\"\\\" } ], \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1551747281053+0000)\\\\/\\\", \\\"ContactGroups\\\": [ { \\\"ContactGroupID\\\": \\\"17b44ed7-4389-4162-91cb-3dd5766e4e22\\\", \\\"Name\\\": \\\"Oasis\\\", \\\"Status\\\": \\\"ACTIVE\\\", \\\"Contacts\\\": [], \\\"HasValidationErrors\\\": false } ], \\\"IsSupplier\\\": true, \\\"IsCustomer\\\": true, \\\"SalesTrackingCategories\\\": [], \\\"PurchasesTrackingCategories\\\": [], \\\"ContactPersons\\\": [ { \\\"FirstName\\\": \\\"Debbie\\\", \\\"LastName\\\": \\\"Gwyther\\\", \\\"EmailAddress\\\": \\\"debbie@rockstar.com\\\", \\\"IncludeInEmails\\\": false } ], \\\"HasValidationErrors\\\": false }, \\\"DateString\\\": \\\"2019-03-11T00:00:00\\\", \\\"Date\\\": \\\"\\\\/Date(1552262400000+0000)\\\\/\\\", \\\"DueDateString\\\": \\\"2018-12-10T00:00:00\\\", \\\"DueDate\\\": \\\"\\\\/Date(1544400000000+0000)\\\\/\\\", \\\"Status\\\": \\\"AUTHORISED\\\", \\\"LineAmountTypes\\\": \\\"Exclusive\\\", \\\"LineItems\\\": [ { \\\"Description\\\": \\\"Acme Tires\\\", \\\"UnitAmount\\\": 20.00, \\\"TaxType\\\": \\\"NONE\\\", \\\"TaxAmount\\\": 0.00, \\\"LineAmount\\\": 40.00, \\\"AccountCode\\\": \\\"200\\\", \\\"Tracking\\\": [], \\\"Quantity\\\": 2.0000, \\\"LineItemID\\\": \\\"5f7a612b-fdcc-4d33-90fa-a9f6bc6db32f\\\", \\\"ValidationErrors\\\": [] } ], \\\"SubTotal\\\": 40.00, \\\"TotalTax\\\": 0.00, \\\"Total\\\": 40.00, \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1552327126117+0000)\\\\/\\\", \\\"CurrencyCode\\\": \\\"NZD\\\", \\\"StatusAttributeString\\\": \\\"OK\\\" } ] }\""
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`AFailedRequestDueToValidationErrorException`](../../doc/models/a-failed-request-due-to-validation-error-exception.md) |


# Allows You to Update or Create One or More Sales Invoices or Purchase Bills

```csharp
AllowsYouToUpdateORCreateOneOrMoreSalesInvoicesOrPurchaseBillsAsync(
    bool summarizeErrors,
    string unitdp,
    string xeroTenantId,
    Models.AllowsYouToUpdateORCreateOneOrMoreSalesInvoicesOrPurchaseBillsRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `summarizeErrors` | `bool` | Query, Required | If false return 200 OK and mix of successfully created objects and any with validation errors |
| `unitdp` | `string` | Query, Required | e.g. unitdp=4 – (Unit Decimal Places) You can opt in to use four decimal places for unit amounts |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | [`AllowsYouToUpdateORCreateOneOrMoreSalesInvoicesOrPurchaseBillsRequest`](../../doc/models/allows-you-to-update-or-create-one-or-more-sales-invoices-or-purchase-bills-request.md) | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
bool summarizeErrors = false;
string unitdp = "<integer>";
string xeroTenantId = "<string>";
AllowsYouToUpdateORCreateOneOrMoreSalesInvoicesOrPurchaseBillsRequest body = new AllowsYouToUpdateORCreateOneOrMoreSalesInvoicesOrPurchaseBillsRequest
{
    Invoices = new List<Invoice>
    {
        new Invoice
        {
            Type = "<string>",
            Contact = new Contact
            {
                MValue = "<Error: Too many levels of nesting to fake this schema>",
            },
            LineItems = new List<LineItem>
            {
                new LineItem
                {
                    MValue = "<Error: Too many levels of nesting to fake this schema>",
                },
                new LineItem
                {
                    MValue = "<Error: Too many levels of nesting to fake this schema>",
                },
            },
            Date = "<string>",
            DueDate = "<string>",
            LineAmountTypes = new LineAmountTypes
            {
                MValue = "<Error: Too many levels of nesting to fake this schema>",
            },
            InvoiceNumber = "<string>",
            Reference = "<string>",
            BrandingThemeID = "<uuid>",
            Url = "<string>",
            CurrencyCode = "<string>",
            CurrencyRate = "<double>",
            Status = "<string>",
            SentToContact = "<boolean>",
            ExpectedPaymentDate = "<string>",
            PlannedPaymentDate = "<string>",
            InvoiceID = "<uuid>",
            RepeatingInvoiceID = "<uuid>",
            Attachments = new List<Attachment>
            {
                new Attachment
                {
                    MValue = "<Error: Too many levels of nesting to fake this schema>",
                },
                new Attachment
                {
                    MValue = "<Error: Too many levels of nesting to fake this schema>",
                },
            },
            HasErrors = "false",
            StatusAttributeString = "<string>",
            ValidationErrors = new List<ValidationError9>
            {
                new ValidationError9
                {
                    MValue = "<Error: Too many levels of nesting to fake this schema>",
                },
                new ValidationError9
                {
                    MValue = "<Error: Too many levels of nesting to fake this schema>",
                },
            },
            Warnings = new List<Warning>
            {
                new Warning
                {
                    MValue = "<Error: Too many levels of nesting to fake this schema>",
                },
                new Warning
                {
                    MValue = "<Error: Too many levels of nesting to fake this schema>",
                },
            },
        },
        new Invoice
        {
            Type = "<string>",
            Contact = new Contact
            {
                MValue = "<Error: Too many levels of nesting to fake this schema>",
            },
            LineItems = new List<LineItem>
            {
                new LineItem
                {
                    MValue = "<Error: Too many levels of nesting to fake this schema>",
                },
                new LineItem
                {
                    MValue = "<Error: Too many levels of nesting to fake this schema>",
                },
            },
            Date = "<string>",
            DueDate = "<string>",
            LineAmountTypes = new LineAmountTypes
            {
                MValue = "<Error: Too many levels of nesting to fake this schema>",
            },
            InvoiceNumber = "<string>",
            Reference = "<string>",
            BrandingThemeID = "<uuid>",
            Url = "<string>",
            CurrencyCode = "<string>",
            CurrencyRate = "<double>",
            Status = "<string>",
            SentToContact = "<boolean>",
            ExpectedPaymentDate = "<string>",
            PlannedPaymentDate = "<string>",
            InvoiceID = "<uuid>",
            RepeatingInvoiceID = "<uuid>",
            Attachments = new List<Attachment>
            {
                new Attachment
                {
                    MValue = "<Error: Too many levels of nesting to fake this schema>",
                },
                new Attachment
                {
                    MValue = "<Error: Too many levels of nesting to fake this schema>",
                },
            },
            HasErrors = "false",
            StatusAttributeString = "<string>",
            ValidationErrors = new List<ValidationError9>
            {
                new ValidationError9
                {
                    MValue = "<Error: Too many levels of nesting to fake this schema>",
                },
                new ValidationError9
                {
                    MValue = "<Error: Too many levels of nesting to fake this schema>",
                },
            },
            Warnings = new List<Warning>
            {
                new Warning
                {
                    MValue = "<Error: Too many levels of nesting to fake this schema>",
                },
                new Warning
                {
                    MValue = "<Error: Too many levels of nesting to fake this schema>",
                },
            },
        },
    },
};

try
{
    string result = await invoicesController.AllowsYouToUpdateORCreateOneOrMoreSalesInvoicesOrPurchaseBillsAsync(
        summarizeErrors,
        unitdp,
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
"\"{ \\\"Id\\\": \\\"ccece84a-075c-4fcd-9073-149d4f7a91cf\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1552327126164)\\\\/\\\", \\\"Invoices\\\": [ { \\\"Type\\\": \\\"ACCREC\\\", \\\"InvoiceID\\\": \\\"ed255415-e141-4150-aab7-89c3bbbb851c\\\", \\\"InvoiceNumber\\\": \\\"INV-0007\\\", \\\"Reference\\\": \\\"Website Design\\\", \\\"Prepayments\\\": [], \\\"Overpayments\\\": [], \\\"AmountDue\\\": 40.00, \\\"AmountPaid\\\": 0.00, \\\"SentToContact\\\": false, \\\"CurrencyRate\\\": 1.000000, \\\"HasErrors\\\": false, \\\"IsDiscounted\\\": false, \\\"Contact\\\": { \\\"ContactID\\\": \\\"430fa14a-f945-44d3-9f97-5df5e28441b8\\\", \\\"ContactStatus\\\": \\\"ACTIVE\\\", \\\"Name\\\": \\\"Liam Gallagher\\\", \\\"FirstName\\\": \\\"Liam\\\", \\\"LastName\\\": \\\"Gallagher\\\", \\\"EmailAddress\\\": \\\"liam@rockstar.com\\\", \\\"BankAccountDetails\\\": \\\"\\\", \\\"Addresses\\\": [ { \\\"AddressType\\\": \\\"STREET\\\", \\\"City\\\": \\\"\\\", \\\"Region\\\": \\\"\\\", \\\"PostalCode\\\": \\\"\\\", \\\"Country\\\": \\\"\\\", \\\"AttentionTo\\\": \\\"\\\" }, { \\\"AddressType\\\": \\\"POBOX\\\", \\\"City\\\": \\\"Anytown\\\", \\\"Region\\\": \\\"NY\\\", \\\"PostalCode\\\": \\\"10101\\\", \\\"Country\\\": \\\"USA\\\", \\\"AttentionTo\\\": \\\"\\\" } ], \\\"Phones\\\": [ { \\\"PhoneType\\\": \\\"DEFAULT\\\", \\\"PhoneNumber\\\": \\\"222-2222\\\", \\\"PhoneAreaCode\\\": \\\"212\\\", \\\"PhoneCountryCode\\\": \\\"\\\" }, { \\\"PhoneType\\\": \\\"DDI\\\", \\\"PhoneNumber\\\": \\\"\\\", \\\"PhoneAreaCode\\\": \\\"\\\", \\\"PhoneCountryCode\\\": \\\"\\\" }, { \\\"PhoneType\\\": \\\"FAX\\\", \\\"PhoneNumber\\\": \\\"333-2233\\\", \\\"PhoneAreaCode\\\": \\\"212\\\", \\\"PhoneCountryCode\\\": \\\"\\\" }, { \\\"PhoneType\\\": \\\"MOBILE\\\", \\\"PhoneNumber\\\": \\\"444-3433\\\", \\\"PhoneAreaCode\\\": \\\"212\\\", \\\"PhoneCountryCode\\\": \\\"\\\" } ], \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1551747281053+0000)\\\\/\\\", \\\"ContactGroups\\\": [ { \\\"ContactGroupID\\\": \\\"17b44ed7-4389-4162-91cb-3dd5766e4e22\\\", \\\"Name\\\": \\\"Oasis\\\", \\\"Status\\\": \\\"ACTIVE\\\", \\\"Contacts\\\": [], \\\"HasValidationErrors\\\": false } ], \\\"IsSupplier\\\": true, \\\"IsCustomer\\\": true, \\\"SalesTrackingCategories\\\": [], \\\"PurchasesTrackingCategories\\\": [], \\\"ContactPersons\\\": [ { \\\"FirstName\\\": \\\"Debbie\\\", \\\"LastName\\\": \\\"Gwyther\\\", \\\"EmailAddress\\\": \\\"debbie@rockstar.com\\\", \\\"IncludeInEmails\\\": false } ], \\\"HasValidationErrors\\\": false }, \\\"DateString\\\": \\\"2019-03-11T00:00:00\\\", \\\"Date\\\": \\\"\\\\/Date(1552262400000+0000)\\\\/\\\", \\\"DueDateString\\\": \\\"2018-12-10T00:00:00\\\", \\\"DueDate\\\": \\\"\\\\/Date(1544400000000+0000)\\\\/\\\", \\\"Status\\\": \\\"AUTHORISED\\\", \\\"LineAmountTypes\\\": \\\"Exclusive\\\", \\\"LineItems\\\": [ { \\\"Description\\\": \\\"Acme Tires\\\", \\\"UnitAmount\\\": 20.00, \\\"TaxType\\\": \\\"NONE\\\", \\\"TaxAmount\\\": 0.00, \\\"LineAmount\\\": 40.00, \\\"AccountCode\\\": \\\"200\\\", \\\"Tracking\\\": [], \\\"Quantity\\\": 2.0000, \\\"LineItemID\\\": \\\"5f7a612b-fdcc-4d33-90fa-a9f6bc6db32f\\\", \\\"ValidationErrors\\\": [] } ], \\\"SubTotal\\\": 40.00, \\\"TotalTax\\\": 0.00, \\\"Total\\\": 40.00, \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1552327126117+0000)\\\\/\\\", \\\"CurrencyCode\\\": \\\"NZD\\\", \\\"StatusAttributeString\\\": \\\"OK\\\" } ] }\""
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`AFailedRequestDueToValidationErrorException`](../../doc/models/a-failed-request-due-to-validation-error-exception.md) |

