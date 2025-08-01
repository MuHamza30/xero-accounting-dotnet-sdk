# Credit Note ID

```csharp
CreditNoteIDController creditNoteIDController = client.CreditNoteIDController;
```

## Class Name

`CreditNoteIDController`

## Methods

* [Allows You to Retrieve a Specific Credit Note](../../doc/controllers/credit-note-id.md#allows-you-to-retrieve-a-specific-credit-note)
* [Allows You to Update a Specific Credit Note](../../doc/controllers/credit-note-id.md#allows-you-to-update-a-specific-credit-note)
* [Allows You to Retrieve Credit Note as PDF Files](../../doc/controllers/credit-note-id.md#allows-you-to-retrieve-credit-note-as-pdf-files)
* [Allows You to Create Allocation on Credit Note](../../doc/controllers/credit-note-id.md#allows-you-to-create-allocation-on-credit-note)


# Allows You to Retrieve a Specific Credit Note

```csharp
AllowsYouToRetrieveASpecificCreditNoteAsync(
    string unitdp,
    string creditNoteID,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `unitdp` | `string` | Query, Required | e.g. unitdp=4 – (Unit Decimal Places) You can opt in to use four decimal places for unit amounts |
| `creditNoteID` | `string` | Template, Required | (Required) Unique identifier for a Credit Note |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string unitdp = "<integer>";
string creditNoteID = "<uuid>";
string xeroTenantId = "<string>";
try
{
    string result = await creditNoteIDController.AllowsYouToRetrieveASpecificCreditNoteAsync(
        unitdp,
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
"\"{ \\\"Id\\\": \\\"dd5c5da7-08ab-486a-ac34-aea295f1614b\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1551812703811)\\\\/\\\", \\\"CreditNotes\\\": [ { \\\"CreditNoteID\\\": \\\"249f15fa-f2a7-4acc-8769-0984103f2225\\\", \\\"CreditNoteNumber\\\": \\\"CN-0005\\\", \\\"Payments\\\": [ { \\\"PaymentID\\\": \\\"6b037c9b-2e5d-4905-84d3-eabfb3438242\\\", \\\"Date\\\": \\\"\\\\/Date(1552521600000+0000)\\\\/\\\", \\\"Amount\\\": 2.00, \\\"Reference\\\": \\\"Too much\\\", \\\"CurrencyRate\\\": 1.000000, \\\"HasAccount\\\": false, \\\"HasValidationErrors\\\": false } ], \\\"ID\\\": \\\"249f15fa-f2a7-4acc-8769-0984103f2225\\\", \\\"CurrencyRate\\\": 1.000000, \\\"Type\\\": \\\"ACCRECCREDIT\\\", \\\"Reference\\\": \\\"US Tour\\\", \\\"RemainingCredit\\\": 32.50, \\\"Allocations\\\": [], \\\"HasAttachments\\\": true, \\\"Attachments\\\": [ { \\\"AttachmentID\\\": \\\"9b9c9b62-069e-4f5a-a172-183195f084bb\\\", \\\"FileName\\\": \\\"Screen Shot 2019-03-04 at 9.00.06 AM.png\\\", \\\"Url\\\": \\\"https://api.xero.com/api.xro/2.0/creditnotes/249f15fa-f2a7-4acc-8769-0984103f2225/Attachments/Screen%20Shot%202019-03-04%20at%209.00.06%20AM.png\\\", \\\"MimeType\\\": \\\"image/png\\\", \\\"ContentLength\\\": 82334 } ], \\\"Contact\\\": { \\\"ContactID\\\": \\\"430fa14a-f945-44d3-9f97-5df5e28441b8\\\", \\\"ContactStatus\\\": \\\"ACTIVE\\\", \\\"Name\\\": \\\"Liam Gallagher\\\", \\\"FirstName\\\": \\\"Liam\\\", \\\"LastName\\\": \\\"Gallagher\\\", \\\"EmailAddress\\\": \\\"liam@rockstar.com\\\", \\\"BankAccountDetails\\\": \\\"\\\", \\\"Addresses\\\": [ { \\\"AddressType\\\": \\\"STREET\\\", \\\"City\\\": \\\"\\\", \\\"Region\\\": \\\"\\\", \\\"PostalCode\\\": \\\"\\\", \\\"Country\\\": \\\"\\\", \\\"AttentionTo\\\": \\\"\\\" }, { \\\"AddressType\\\": \\\"POBOX\\\", \\\"City\\\": \\\"Anytown\\\", \\\"Region\\\": \\\"NY\\\", \\\"PostalCode\\\": \\\"10101\\\", \\\"Country\\\": \\\"USA\\\", \\\"AttentionTo\\\": \\\"\\\" } ], \\\"Phones\\\": [ { \\\"PhoneType\\\": \\\"DEFAULT\\\", \\\"PhoneNumber\\\": \\\"222-2222\\\", \\\"PhoneAreaCode\\\": \\\"212\\\", \\\"PhoneCountryCode\\\": \\\"\\\" }, { \\\"PhoneType\\\": \\\"DDI\\\", \\\"PhoneNumber\\\": \\\"\\\", \\\"PhoneAreaCode\\\": \\\"\\\", \\\"PhoneCountryCode\\\": \\\"\\\" }, { \\\"PhoneType\\\": \\\"FAX\\\", \\\"PhoneNumber\\\": \\\"333-2233\\\", \\\"PhoneAreaCode\\\": \\\"212\\\", \\\"PhoneCountryCode\\\": \\\"\\\" }, { \\\"PhoneType\\\": \\\"MOBILE\\\", \\\"PhoneNumber\\\": \\\"444-3433\\\", \\\"PhoneAreaCode\\\": \\\"212\\\", \\\"PhoneCountryCode\\\": \\\"\\\" } ], \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1551747281053+0000)\\\\/\\\", \\\"ContactGroups\\\": [], \\\"ContactPersons\\\": [], \\\"HasValidationErrors\\\": false }, \\\"DateString\\\": \\\"2019-03-05T00:00:00\\\", \\\"Date\\\": \\\"\\\\/Date(1551744000000+0000)\\\\/\\\", \\\"Status\\\": \\\"AUTHORISED\\\", \\\"LineAmountTypes\\\": \\\"Exclusive\\\", \\\"LineItems\\\": [ { \\\"Description\\\": \\\"Mic Stand\\\", \\\"UnitAmount\\\": 30.00, \\\"TaxType\\\": \\\"OUTPUT2\\\", \\\"TaxAmount\\\": 4.50, \\\"LineAmount\\\": 30.00, \\\"AccountCode\\\": \\\"200\\\", \\\"Tracking\\\": [], \\\"Quantity\\\": 1.0000, \\\"ValidationErrors\\\": [] } ], \\\"SubTotal\\\": 30.00, \\\"TotalTax\\\": 4.50, \\\"Total\\\": 34.50, \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1551812346157+0000)\\\\/\\\", \\\"CurrencyCode\\\": \\\"NZD\\\" } ] }\""
```


# Allows You to Update a Specific Credit Note

```csharp
AllowsYouToUpdateASpecificCreditNoteAsync(
    string unitdp,
    string creditNoteID,
    string xeroTenantId,
    Models.AllowsYouToUpdateASpecificCreditNoteRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `unitdp` | `string` | Query, Required | e.g. unitdp=4 – (Unit Decimal Places) You can opt in to use four decimal places for unit amounts |
| `creditNoteID` | `string` | Template, Required | (Required) Unique identifier for a Credit Note |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | [`AllowsYouToUpdateASpecificCreditNoteRequest`](../../doc/models/allows-you-to-update-a-specific-credit-note-request.md) | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
string unitdp = "<integer>";
string creditNoteID = "<uuid>";
string xeroTenantId = "<string>";
AllowsYouToUpdateASpecificCreditNoteRequest body = new AllowsYouToUpdateASpecificCreditNoteRequest
{
    CreditNotes = new List<CreditNote>
    {
        new CreditNote
        {
            Type = "<string>",
            Contact = new Contact
            {
                MValue = "<Error: Too many levels of nesting to fake this schema>",
            },
            Date = "<string>",
            DueDate = "<string>",
            Status = "<string>",
            LineAmountTypes = new LineAmountTypes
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
            SubTotal = "<double>",
            TotalTax = "<double>",
            Total = "<double>",
            CurrencyCode = "<string>",
            FullyPaidOnDate = "<string>",
            CreditNoteID = "<uuid>",
            CreditNoteNumber = "<string>",
            Reference = "<string>",
            CurrencyRate = "<double>",
            RemainingCredit = "<double>",
            Allocations = new List<Allocation>
            {
                new Allocation
                {
                    MValue = "<Error: Too many levels of nesting to fake this schema>",
                },
                new Allocation
                {
                    MValue = "<Error: Too many levels of nesting to fake this schema>",
                },
            },
            AppliedAmount = "<double>",
            Payments = new List<Payment1>
            {
                new Payment1
                {
                    MValue = "<Error: Too many levels of nesting to fake this schema>",
                },
                new Payment1
                {
                    MValue = "<Error: Too many levels of nesting to fake this schema>",
                },
            },
            BrandingThemeID = "<uuid>",
            StatusAttributeString = "<string>",
            HasAttachments = "false",
            HasErrors = "false",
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
        },
        new CreditNote
        {
            Type = "<string>",
            Contact = new Contact
            {
                MValue = "<Error: Too many levels of nesting to fake this schema>",
            },
            Date = "<string>",
            DueDate = "<string>",
            Status = "<string>",
            LineAmountTypes = new LineAmountTypes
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
            SubTotal = "<double>",
            TotalTax = "<double>",
            Total = "<double>",
            CurrencyCode = "<string>",
            FullyPaidOnDate = "<string>",
            CreditNoteID = "<uuid>",
            CreditNoteNumber = "<string>",
            Reference = "<string>",
            CurrencyRate = "<double>",
            RemainingCredit = "<double>",
            Allocations = new List<Allocation>
            {
                new Allocation
                {
                    MValue = "<Error: Too many levels of nesting to fake this schema>",
                },
                new Allocation
                {
                    MValue = "<Error: Too many levels of nesting to fake this schema>",
                },
            },
            AppliedAmount = "<double>",
            Payments = new List<Payment1>
            {
                new Payment1
                {
                    MValue = "<Error: Too many levels of nesting to fake this schema>",
                },
                new Payment1
                {
                    MValue = "<Error: Too many levels of nesting to fake this schema>",
                },
            },
            BrandingThemeID = "<uuid>",
            StatusAttributeString = "<string>",
            HasAttachments = "false",
            HasErrors = "false",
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
        },
    },
};

try
{
    string result = await creditNoteIDController.AllowsYouToUpdateASpecificCreditNoteAsync(
        unitdp,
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
"\"{ \\\"Id\\\": \\\"db2f7659-6044-418d-a4c6-d4b93eba4e1e\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1551812704253)\\\\/\\\", \\\"CreditNotes\\\": [ { \\\"CreditNoteID\\\": \\\"f9256f04-5a99-4680-acb9-6b4639cc439a\\\", \\\"CreditNoteNumber\\\": \\\"\\\", \\\"Payments\\\": [], \\\"ID\\\": \\\"f9256f04-5a99-4680-acb9-6b4639cc439a\\\", \\\"CurrencyRate\\\": 1.000000, \\\"Type\\\": \\\"ACCPAYCREDIT\\\", \\\"Reference\\\": \\\"HelloWorld\\\", \\\"RemainingCredit\\\": 46.00, \\\"Allocations\\\": [], \\\"Contact\\\": { \\\"ContactID\\\": \\\"430fa14a-f945-44d3-9f97-5df5e28441b8\\\", \\\"ContactStatus\\\": \\\"ACTIVE\\\", \\\"Name\\\": \\\"Liam Gallagher\\\", \\\"FirstName\\\": \\\"Liam\\\", \\\"LastName\\\": \\\"Gallagher\\\", \\\"EmailAddress\\\": \\\"liam@rockstar.com\\\", \\\"BankAccountDetails\\\": \\\"\\\", \\\"Addresses\\\": [ { \\\"AddressType\\\": \\\"STREET\\\", \\\"City\\\": \\\"\\\", \\\"Region\\\": \\\"\\\", \\\"PostalCode\\\": \\\"\\\", \\\"Country\\\": \\\"\\\", \\\"AttentionTo\\\": \\\"\\\" }, { \\\"AddressType\\\": \\\"POBOX\\\", \\\"City\\\": \\\"Anytown\\\", \\\"Region\\\": \\\"NY\\\", \\\"PostalCode\\\": \\\"10101\\\", \\\"Country\\\": \\\"USA\\\", \\\"AttentionTo\\\": \\\"\\\" } ], \\\"Phones\\\": [ { \\\"PhoneType\\\": \\\"DEFAULT\\\", \\\"PhoneNumber\\\": \\\"222-2222\\\", \\\"PhoneAreaCode\\\": \\\"212\\\", \\\"PhoneCountryCode\\\": \\\"\\\" }, { \\\"PhoneType\\\": \\\"DDI\\\", \\\"PhoneNumber\\\": \\\"\\\", \\\"PhoneAreaCode\\\": \\\"\\\", \\\"PhoneCountryCode\\\": \\\"\\\" }, { \\\"PhoneType\\\": \\\"FAX\\\", \\\"PhoneNumber\\\": \\\"333-2233\\\", \\\"PhoneAreaCode\\\": \\\"212\\\", \\\"PhoneCountryCode\\\": \\\"\\\" }, { \\\"PhoneType\\\": \\\"MOBILE\\\", \\\"PhoneNumber\\\": \\\"444-3433\\\", \\\"PhoneAreaCode\\\": \\\"212\\\", \\\"PhoneCountryCode\\\": \\\"\\\" } ], \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1551747281053+0000)\\\\/\\\", \\\"ContactGroups\\\": [], \\\"ContactPersons\\\": [], \\\"HasValidationErrors\\\": false }, \\\"DateString\\\": \\\"2019-01-05T00:00:00\\\", \\\"Date\\\": \\\"\\\\/Date(1546646400000+0000)\\\\/\\\", \\\"Status\\\": \\\"AUTHORISED\\\", \\\"LineAmountTypes\\\": \\\"Exclusive\\\", \\\"LineItems\\\": [ { \\\"Description\\\": \\\"Foobar\\\", \\\"UnitAmount\\\": 20.00, \\\"TaxType\\\": \\\"INPUT2\\\", \\\"TaxAmount\\\": 6.00, \\\"LineAmount\\\": 40.00, \\\"AccountCode\\\": \\\"400\\\", \\\"Tracking\\\": [], \\\"Quantity\\\": 2.0000, \\\"ValidationErrors\\\": [] } ], \\\"SubTotal\\\": 40.00, \\\"TotalTax\\\": 6.00, \\\"Total\\\": 46.00, \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1551812704223+0000)\\\\/\\\", \\\"CurrencyCode\\\": \\\"NZD\\\" } ] }\""
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`AFailedRequestDueToValidationErrorException`](../../doc/models/a-failed-request-due-to-validation-error-exception.md) |


# Allows You to Retrieve Credit Note as PDF Files

```csharp
AllowsYouToRetrieveCreditNoteAsPDFFilesAsync(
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
    string result = await creditNoteIDController.AllowsYouToRetrieveCreditNoteAsPDFFilesAsync(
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
"ad"
```


# Allows You to Create Allocation on Credit Note

```csharp
AllowsYouToCreateAllocationOnCreditNoteAsync(
    bool summarizeErrors,
    string creditNoteID,
    string xeroTenantId,
    Models.AllowsYouToCreateAllocationOnCreditNoteRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `summarizeErrors` | `bool` | Query, Required | If false return 200 OK and mix of successfully created objects and any with validation errors |
| `creditNoteID` | `string` | Template, Required | (Required) Unique identifier for a Credit Note |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | [`AllowsYouToCreateAllocationOnCreditNoteRequest`](../../doc/models/allows-you-to-create-allocation-on-credit-note-request.md) | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
bool summarizeErrors = false;
string creditNoteID = "<uuid>";
string xeroTenantId = "<string>";
AllowsYouToCreateAllocationOnCreditNoteRequest body = new AllowsYouToCreateAllocationOnCreditNoteRequest
{
    Allocations = new List<Allocation4>
    {
        new Allocation4
        {
            Amount = "<double>",
            Invoice = new Invoice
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
            Date = "<string>",
            Overpayment = new Overpayment
            {
                Type = "<string>",
                Contact = new Contact
                {
                    MValue = "<Error: Too many levels of nesting to fake this schema>",
                },
                Date = "<string>",
                Status = "<string>",
                LineAmountTypes = new LineAmountTypes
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
                SubTotal = "<double>",
                TotalTax = "<double>",
                Total = "<double>",
                CurrencyCode = "<string>",
                OverpaymentID = "<uuid>",
                CurrencyRate = "<double>",
                RemainingCredit = "<double>",
                Allocations = new List<Allocation>
                {
                    new Allocation
                    {
                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                    },
                    new Allocation
                    {
                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                    },
                },
                AppliedAmount = "<double>",
                Payments = new List<Payment1>
                {
                    new Payment1
                    {
                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                    },
                    new Payment1
                    {
                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                    },
                },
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
            },
            Prepayment = new Prepayment
            {
                Type = "<string>",
                Contact = new Contact
                {
                    MValue = "<Error: Too many levels of nesting to fake this schema>",
                },
                Date = "<string>",
                Status = "<string>",
                LineAmountTypes = new LineAmountTypes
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
                SubTotal = "<double>",
                TotalTax = "<double>",
                Total = "<double>",
                CurrencyCode = "<string>",
                PrepaymentID = "<uuid>",
                CurrencyRate = "<double>",
                RemainingCredit = "<double>",
                Allocations = new List<Allocation>
                {
                    new Allocation
                    {
                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                    },
                    new Allocation
                    {
                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                    },
                },
                AppliedAmount = "<double>",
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
            },
            CreditNote = new CreditNote
            {
                Type = "<string>",
                Contact = new Contact
                {
                    MValue = "<Error: Too many levels of nesting to fake this schema>",
                },
                Date = "<string>",
                DueDate = "<string>",
                Status = "<string>",
                LineAmountTypes = new LineAmountTypes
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
                SubTotal = "<double>",
                TotalTax = "<double>",
                Total = "<double>",
                CurrencyCode = "<string>",
                FullyPaidOnDate = "<string>",
                CreditNoteID = "<uuid>",
                CreditNoteNumber = "<string>",
                Reference = "<string>",
                CurrencyRate = "<double>",
                RemainingCredit = "<double>",
                Allocations = new List<Allocation>
                {
                    new Allocation
                    {
                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                    },
                    new Allocation
                    {
                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                    },
                },
                AppliedAmount = "<double>",
                Payments = new List<Payment1>
                {
                    new Payment1
                    {
                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                    },
                    new Payment1
                    {
                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                    },
                },
                BrandingThemeID = "<uuid>",
                StatusAttributeString = "<string>",
                HasAttachments = "false",
                HasErrors = "false",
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
            },
            StatusAttributeString = "<string>",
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
        new Allocation4
        {
            Amount = "<double>",
            Invoice = new Invoice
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
            Date = "<string>",
            Overpayment = new Overpayment
            {
                Type = "<string>",
                Contact = new Contact
                {
                    MValue = "<Error: Too many levels of nesting to fake this schema>",
                },
                Date = "<string>",
                Status = "<string>",
                LineAmountTypes = new LineAmountTypes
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
                SubTotal = "<double>",
                TotalTax = "<double>",
                Total = "<double>",
                CurrencyCode = "<string>",
                OverpaymentID = "<uuid>",
                CurrencyRate = "<double>",
                RemainingCredit = "<double>",
                Allocations = new List<Allocation>
                {
                    new Allocation
                    {
                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                    },
                    new Allocation
                    {
                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                    },
                },
                AppliedAmount = "<double>",
                Payments = new List<Payment1>
                {
                    new Payment1
                    {
                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                    },
                    new Payment1
                    {
                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                    },
                },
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
            },
            Prepayment = new Prepayment
            {
                Type = "<string>",
                Contact = new Contact
                {
                    MValue = "<Error: Too many levels of nesting to fake this schema>",
                },
                Date = "<string>",
                Status = "<string>",
                LineAmountTypes = new LineAmountTypes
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
                SubTotal = "<double>",
                TotalTax = "<double>",
                Total = "<double>",
                CurrencyCode = "<string>",
                PrepaymentID = "<uuid>",
                CurrencyRate = "<double>",
                RemainingCredit = "<double>",
                Allocations = new List<Allocation>
                {
                    new Allocation
                    {
                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                    },
                    new Allocation
                    {
                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                    },
                },
                AppliedAmount = "<double>",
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
            },
            CreditNote = new CreditNote
            {
                Type = "<string>",
                Contact = new Contact
                {
                    MValue = "<Error: Too many levels of nesting to fake this schema>",
                },
                Date = "<string>",
                DueDate = "<string>",
                Status = "<string>",
                LineAmountTypes = new LineAmountTypes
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
                SubTotal = "<double>",
                TotalTax = "<double>",
                Total = "<double>",
                CurrencyCode = "<string>",
                FullyPaidOnDate = "<string>",
                CreditNoteID = "<uuid>",
                CreditNoteNumber = "<string>",
                Reference = "<string>",
                CurrencyRate = "<double>",
                RemainingCredit = "<double>",
                Allocations = new List<Allocation>
                {
                    new Allocation
                    {
                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                    },
                    new Allocation
                    {
                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                    },
                },
                AppliedAmount = "<double>",
                Payments = new List<Payment1>
                {
                    new Payment1
                    {
                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                    },
                    new Payment1
                    {
                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                    },
                },
                BrandingThemeID = "<uuid>",
                StatusAttributeString = "<string>",
                HasAttachments = "false",
                HasErrors = "false",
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
            },
            StatusAttributeString = "<string>",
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
    string result = await creditNoteIDController.AllowsYouToCreateAllocationOnCreditNoteAsync(
        summarizeErrors,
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
"\"{ \\\"Id\\\": \\\"73452751-6eaa-4bcb-86f5-4c013316f4cf\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1551828543255)\\\\/\\\", \\\"Allocations\\\": [ { \\\"Amount\\\": 1.00, \\\"Date\\\": \\\"\\\\/Date(1551744000000+0000)\\\\/\\\", \\\"Invoice\\\": { \\\"InvoiceID\\\": \\\"c45720a1-ade3-4a38-a064-d15489be6841\\\", \\\"Payments\\\": [], \\\"CreditNotes\\\": [], \\\"Prepayments\\\": [], \\\"Overpayments\\\": [], \\\"HasErrors\\\": false, \\\"IsDiscounted\\\": false, \\\"LineItems\\\": [], \\\"ValidationErrors\\\": [] }, \\\"CreditNote\\\": { \\\"CreditNoteID\\\": \\\"7be578f5-63af-45c8-9b00-dcc4732baf0b\\\", \\\"ID\\\": \\\"7be578f5-63af-45c8-9b00-dcc4732baf0b\\\", \\\"LineItems\\\": [] }, \\\"ValidationErrors\\\": [] } ] }\""
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`AFailedRequestDueToValidationErrorException`](../../doc/models/a-failed-request-due-to-validation-error-exception.md) |

