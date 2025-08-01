# Invoice ID

```csharp
InvoiceIDController invoiceIDController = client.InvoiceIDController;
```

## Class Name

`InvoiceIDController`

## Methods

* [Allows You to Retrieve a Specified Sales Invoice or Purchase Bill](../../doc/controllers/invoice-id.md#allows-you-to-retrieve-a-specified-sales-invoice-or-purchase-bill)
* [Allows You to Update a Specified Sales Invoices or Purchase Bills](../../doc/controllers/invoice-id.md#allows-you-to-update-a-specified-sales-invoices-or-purchase-bills)
* [Allows You to Retrieve Invoices or Purchase Bills as PDF Files](../../doc/controllers/invoice-id.md#allows-you-to-retrieve-invoices-or-purchase-bills-as-pdf-files)
* [Allows You to Retrieve a URL to an Online Invoice](../../doc/controllers/invoice-id.md#allows-you-to-retrieve-a-url-to-an-online-invoice)
* [Allows You to Email a Copy of Invoice to Related Contact](../../doc/controllers/invoice-id.md#allows-you-to-email-a-copy-of-invoice-to-related-contact)


# Allows You to Retrieve a Specified Sales Invoice or Purchase Bill

```csharp
AllowsYouToRetrieveASpecifiedSalesInvoiceOrPurchaseBillAsync(
    string unitdp,
    string invoiceID,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `unitdp` | `string` | Query, Required | e.g. unitdp=4 – (Unit Decimal Places) You can opt in to use four decimal places for unit amounts |
| `invoiceID` | `string` | Template, Required | (Required) Unique identifier for an Invoice |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string unitdp = "<integer>";
string invoiceID = "<uuid>";
string xeroTenantId = "<string>";
try
{
    string result = await invoiceIDController.AllowsYouToRetrieveASpecifiedSalesInvoiceOrPurchaseBillAsync(
        unitdp,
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
"\"{ \\\"Id\\\": \\\"516f400a-b764-4c88-831b-12d2b210fa24\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1551981658323)\\\\/\\\", \\\"Invoices\\\": [ { \\\"Type\\\": \\\"ACCREC\\\", \\\"InvoiceID\\\": \\\"a03ffcd2-5d91-4c7e-b483-318584e9e439\\\", \\\"InvoiceNumber\\\": \\\"INV-0006\\\", \\\"Reference\\\": \\\"Tour\\\", \\\"Payments\\\": [ { \\\"PaymentID\\\": \\\"38928000-e9a0-420c-8884-f624bab2a351\\\", \\\"Date\\\": \\\"\\\\/Date(1552953600000+0000)\\\\/\\\", \\\"Amount\\\": 148062.76, \\\"Reference\\\": \\\"Yahoo\\\", \\\"CurrencyRate\\\": 1.000000, \\\"HasAccount\\\": false, \\\"HasValidationErrors\\\": false } ], \\\"Prepayments\\\": [], \\\"Overpayments\\\": [], \\\"AmountDue\\\": 0.00, \\\"AmountPaid\\\": 148062.76, \\\"SentToContact\\\": false, \\\"CurrencyRate\\\": 1.000000, \\\"HasErrors\\\": false, \\\"IsDiscounted\\\": false, \\\"HasAttachments\\\": true, \\\"Attachments\\\": [ { \\\"AttachmentID\\\": \\\"3a2fe7e0-fac7-4ea2-afb2-31cedaabd294\\\", \\\"FileName\\\": \\\"helo-heros.jpg\\\", \\\"Url\\\": \\\"https://api.xero.com/api.xro/2.0/Invoices/a03ffcd2-5d91-4c7e-b483-318584e9e439/Attachments/helo-heros.jpg\\\", \\\"MimeType\\\": \\\"image/jpeg\\\", \\\"ContentLength\\\": 2878711 } ], \\\"Contact\\\": { \\\"ContactID\\\": \\\"430fa14a-f945-44d3-9f97-5df5e28441b8\\\", \\\"ContactStatus\\\": \\\"ACTIVE\\\", \\\"Name\\\": \\\"Liam Gallagher\\\", \\\"FirstName\\\": \\\"Liam\\\", \\\"LastName\\\": \\\"Gallagher\\\", \\\"EmailAddress\\\": \\\"liam@rockstar.com\\\", \\\"BankAccountDetails\\\": \\\"\\\", \\\"Addresses\\\": [ { \\\"AddressType\\\": \\\"STREET\\\", \\\"City\\\": \\\"\\\", \\\"Region\\\": \\\"\\\", \\\"PostalCode\\\": \\\"\\\", \\\"Country\\\": \\\"\\\", \\\"AttentionTo\\\": \\\"\\\" }, { \\\"AddressType\\\": \\\"POBOX\\\", \\\"City\\\": \\\"Anytown\\\", \\\"Region\\\": \\\"NY\\\", \\\"PostalCode\\\": \\\"10101\\\", \\\"Country\\\": \\\"USA\\\", \\\"AttentionTo\\\": \\\"\\\" } ], \\\"Phones\\\": [ { \\\"PhoneType\\\": \\\"DEFAULT\\\", \\\"PhoneNumber\\\": \\\"222-2222\\\", \\\"PhoneAreaCode\\\": \\\"212\\\", \\\"PhoneCountryCode\\\": \\\"\\\" }, { \\\"PhoneType\\\": \\\"DDI\\\", \\\"PhoneNumber\\\": \\\"\\\", \\\"PhoneAreaCode\\\": \\\"\\\", \\\"PhoneCountryCode\\\": \\\"\\\" }, { \\\"PhoneType\\\": \\\"FAX\\\", \\\"PhoneNumber\\\": \\\"333-2233\\\", \\\"PhoneAreaCode\\\": \\\"212\\\", \\\"PhoneCountryCode\\\": \\\"\\\" }, { \\\"PhoneType\\\": \\\"MOBILE\\\", \\\"PhoneNumber\\\": \\\"444-3433\\\", \\\"PhoneAreaCode\\\": \\\"212\\\", \\\"PhoneCountryCode\\\": \\\"\\\" } ], \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1551747281053+0000)\\\\/\\\", \\\"ContactGroups\\\": [ { \\\"ContactGroupID\\\": \\\"17b44ed7-4389-4162-91cb-3dd5766e4e22\\\", \\\"Name\\\": \\\"Oasis\\\", \\\"Status\\\": \\\"ACTIVE\\\", \\\"Contacts\\\": [], \\\"HasValidationErrors\\\": false } ], \\\"IsSupplier\\\": true, \\\"IsCustomer\\\": true, \\\"SalesTrackingCategories\\\": [], \\\"PurchasesTrackingCategories\\\": [], \\\"ContactPersons\\\": [ { \\\"FirstName\\\": \\\"Debbie\\\", \\\"LastName\\\": \\\"Gwyther\\\", \\\"EmailAddress\\\": \\\"debbie@rockstar.com\\\", \\\"IncludeInEmails\\\": false } ], \\\"HasValidationErrors\\\": false }, \\\"DateString\\\": \\\"2019-03-07T00:00:00\\\", \\\"Date\\\": \\\"\\\\/Date(1551916800000+0000)\\\\/\\\", \\\"DueDateString\\\": \\\"2019-03-13T00:00:00\\\", \\\"DueDate\\\": \\\"\\\\/Date(1552435200000+0000)\\\\/\\\", \\\"Status\\\": \\\"PAID\\\", \\\"LineAmountTypes\\\": \\\"Exclusive\\\", \\\"LineItems\\\": [ { \\\"ItemCode\\\": \\\"123\\\", \\\"Description\\\": \\\"Guitars Fender Strat\\\", \\\"UnitAmount\\\": 148062.76, \\\"TaxType\\\": \\\"NONE\\\", \\\"TaxAmount\\\": 0.00, \\\"LineAmount\\\": 148062.76, \\\"AccountCode\\\": \\\"200\\\", \\\"Tracking\\\": [], \\\"Quantity\\\": 1.0000, \\\"LineItemID\\\": \\\"b18f39d9-7739-4246-9288-72afe939d2d5\\\", \\\"ValidationErrors\\\": [] } ], \\\"SubTotal\\\": 148062.76, \\\"TotalTax\\\": 0.00, \\\"Total\\\": 148062.76, \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1551981568133+0000)\\\\/\\\", \\\"CurrencyCode\\\": \\\"NZD\\\", \\\"FullyPaidOnDate\\\": \\\"\\\\/Date(1552953600000+0000)\\\\/\\\", \\\"StatusAttributeString\\\": \\\"ERROR\\\", \\\"ValidationErrors\\\": [ { \\\"Message\\\": \\\"Invoice # must be unique.\\\" } ] } ] }\""
```


# Allows You to Update a Specified Sales Invoices or Purchase Bills

```csharp
AllowsYouToUpdateASpecifiedSalesInvoicesOrPurchaseBillsAsync(
    string unitdp,
    string invoiceID,
    string xeroTenantId,
    Models.AllowsYouToUpdateASpecifiedSalesInvoicesOrPurchaseBillsRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `unitdp` | `string` | Query, Required | e.g. unitdp=4 – (Unit Decimal Places) You can opt in to use four decimal places for unit amounts |
| `invoiceID` | `string` | Template, Required | (Required) Unique identifier for an Invoice |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | [`AllowsYouToUpdateASpecifiedSalesInvoicesOrPurchaseBillsRequest`](../../doc/models/allows-you-to-update-a-specified-sales-invoices-or-purchase-bills-request.md) | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
string unitdp = "<integer>";
string invoiceID = "<uuid>";
string xeroTenantId = "<string>";
AllowsYouToUpdateASpecifiedSalesInvoicesOrPurchaseBillsRequest body = new AllowsYouToUpdateASpecifiedSalesInvoicesOrPurchaseBillsRequest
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
    string result = await invoiceIDController.AllowsYouToUpdateASpecifiedSalesInvoicesOrPurchaseBillsAsync(
        unitdp,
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
"\"{ \\\"Id\\\": \\\"bd83b60e-9d16-4a3b-9f59-0a2d0ccd35f2\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1552329729002)\\\\/\\\", \\\"Invoices\\\": [ { \\\"Type\\\": \\\"ACCREC\\\", \\\"InvoiceID\\\": \\\"4074292c-09b3-456d-84e7-add864c6c39b\\\", \\\"InvoiceNumber\\\": \\\"INV-0008\\\", \\\"Reference\\\": \\\"My the Force be With You\\\", \\\"Prepayments\\\": [], \\\"Overpayments\\\": [], \\\"AmountDue\\\": 575.00, \\\"AmountPaid\\\": 0.00, \\\"SentToContact\\\": false, \\\"CurrencyRate\\\": 1.000000, \\\"HasErrors\\\": false, \\\"IsDiscounted\\\": false, \\\"Contact\\\": { \\\"ContactID\\\": \\\"be392c72-c121-4f83-9512-03ac71e54c20\\\", \\\"ContactStatus\\\": \\\"ACTIVE\\\", \\\"Name\\\": \\\"Luke Skywalker\\\", \\\"EmailAddress\\\": \\\"\\\", \\\"BankAccountDetails\\\": \\\"\\\", \\\"Addresses\\\": [ { \\\"AddressType\\\": \\\"STREET\\\", \\\"City\\\": \\\"\\\", \\\"Region\\\": \\\"\\\", \\\"PostalCode\\\": \\\"\\\", \\\"Country\\\": \\\"\\\" }, { \\\"AddressType\\\": \\\"POBOX\\\", \\\"City\\\": \\\"\\\", \\\"Region\\\": \\\"\\\", \\\"PostalCode\\\": \\\"\\\", \\\"Country\\\": \\\"\\\" } ], \\\"Phones\\\": [ { \\\"PhoneType\\\": \\\"DEFAULT\\\", \\\"PhoneNumber\\\": \\\"\\\", \\\"PhoneAreaCode\\\": \\\"\\\", \\\"PhoneCountryCode\\\": \\\"\\\" }, { \\\"PhoneType\\\": \\\"DDI\\\", \\\"PhoneNumber\\\": \\\"\\\", \\\"PhoneAreaCode\\\": \\\"\\\", \\\"PhoneCountryCode\\\": \\\"\\\" }, { \\\"PhoneType\\\": \\\"FAX\\\", \\\"PhoneNumber\\\": \\\"\\\", \\\"PhoneAreaCode\\\": \\\"\\\", \\\"PhoneCountryCode\\\": \\\"\\\" }, { \\\"PhoneType\\\": \\\"MOBILE\\\", \\\"PhoneNumber\\\": \\\"\\\", \\\"PhoneAreaCode\\\": \\\"\\\", \\\"PhoneCountryCode\\\": \\\"\\\" } ], \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1552329691573+0000)\\\\/\\\", \\\"ContactGroups\\\": [], \\\"IsSupplier\\\": false, \\\"IsCustomer\\\": true, \\\"DefaultCurrency\\\": \\\"NZD\\\", \\\"SalesTrackingCategories\\\": [], \\\"PurchasesTrackingCategories\\\": [], \\\"ContactPersons\\\": [], \\\"HasValidationErrors\\\": false }, \\\"DateString\\\": \\\"2019-03-11T00:00:00\\\", \\\"Date\\\": \\\"\\\\/Date(1552262400000+0000)\\\\/\\\", \\\"DueDateString\\\": \\\"2019-03-12T00:00:00\\\", \\\"DueDate\\\": \\\"\\\\/Date(1552348800000+0000)\\\\/\\\", \\\"Status\\\": \\\"SUBMITTED\\\", \\\"LineAmountTypes\\\": \\\"Exclusive\\\", \\\"LineItems\\\": [ { \\\"Description\\\": \\\"Light Saber\\\", \\\"UnitAmount\\\": 500.00, \\\"TaxType\\\": \\\"OUTPUT2\\\", \\\"TaxAmount\\\": 75.00, \\\"LineAmount\\\": 500.00, \\\"AccountCode\\\": \\\"200\\\", \\\"Tracking\\\": [], \\\"Quantity\\\": 1.0000, \\\"LineItemID\\\": \\\"6de1bf9f-de95-4c47-9287-37305db758c9\\\", \\\"ValidationErrors\\\": [] } ], \\\"SubTotal\\\": 500.00, \\\"TotalTax\\\": 75.00, \\\"Total\\\": 575.00, \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1552329728987+0000)\\\\/\\\", \\\"CurrencyCode\\\": \\\"NZD\\\" } ] }\""
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`AFailedRequestDueToValidationErrorException`](../../doc/models/a-failed-request-due-to-validation-error-exception.md) |


# Allows You to Retrieve Invoices or Purchase Bills as PDF Files

```csharp
AllowsYouToRetrieveInvoicesOrPurchaseBillsAsPDFFilesAsync(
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
    string result = await invoiceIDController.AllowsYouToRetrieveInvoicesOrPurchaseBillsAsPDFFilesAsync(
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
"ad"
```


# Allows You to Retrieve a URL to an Online Invoice

```csharp
AllowsYouToRetrieveAURLToAnOnlineInvoiceAsync(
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
    string result = await invoiceIDController.AllowsYouToRetrieveAURLToAnOnlineInvoiceAsync(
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
"\"{ \\\"Id\\\": \\\"d20705fb-fe1c-4366-835b-98de7474da3c\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1552331100745)\\\\/\\\", \\\"OnlineInvoices\\\": [ { \\\"OnlineInvoiceUrl\\\": \\\"https://in.xero.com/bCWCCfytGdTXoJam9HENWlQt07G6zcDaj4gQojHu\\\" } ] }\""
```


# Allows You to Email a Copy of Invoice to Related Contact

```csharp
AllowsYouToEmailACopyOfInvoiceToRelatedContactAsync(
    string invoiceID,
    string xeroTenantId,
    Models.AllowsYouToEmailACopyOfInvoiceToRelatedContactRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `invoiceID` | `string` | Template, Required | (Required) Unique identifier for an Invoice |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | [`AllowsYouToEmailACopyOfInvoiceToRelatedContactRequest`](../../doc/models/allows-you-to-email-a-copy-of-invoice-to-related-contact-request.md) | Body, Required | - |

## Response Type

`Task<dynamic>`

## Example Usage

```csharp
string invoiceID = "<uuid>";
string xeroTenantId = "<string>";
AllowsYouToEmailACopyOfInvoiceToRelatedContactRequest body = new AllowsYouToEmailACopyOfInvoiceToRelatedContactRequest
{
    Status = "<string>",
};

try
{
    dynamic result = await invoiceIDController.AllowsYouToEmailACopyOfInvoiceToRelatedContactAsync(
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

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`AFailedRequestDueToValidationErrorException`](../../doc/models/a-failed-request-due-to-validation-error-exception.md) |

