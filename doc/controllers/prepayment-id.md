# Prepayment ID

```csharp
PrepaymentIDController prepaymentIDController = client.PrepaymentIDController;
```

## Class Name

`PrepaymentIDController`

## Methods

* [Allows You to Retrieve a Specified Prepayments](../../doc/controllers/prepayment-id.md#allows-you-to-retrieve-a-specified-prepayments)
* [Allows You to Create an Allocation for Prepayments](../../doc/controllers/prepayment-id.md#allows-you-to-create-an-allocation-for-prepayments)


# Allows You to Retrieve a Specified Prepayments

```csharp
AllowsYouToRetrieveASpecifiedPrepaymentsAsync(
    string prepaymentID,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `prepaymentID` | `string` | Template, Required | (Required) Unique identifier for a PrePayment |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string prepaymentID = "<uuid>";
string xeroTenantId = "<string>";
try
{
    string result = await prepaymentIDController.AllowsYouToRetrieveASpecifiedPrepaymentsAsync(
        prepaymentID,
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
"\"{ \\\"Id\\\": \\\"18e5f578-ef28-4096-a7aa-d06d65574b99\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1553540376847)\\\\/\\\", \\\"Prepayments\\\": [ { \\\"PrepaymentID\\\": \\\"ce0cddef-cf5a-4e59-b638-f225679115a7\\\", \\\"ID\\\": \\\"ce0cddef-cf5a-4e59-b638-f225679115a7\\\", \\\"CurrencyRate\\\": 1.000000, \\\"Type\\\": \\\"RECEIVE-PREPAYMENT\\\", \\\"Reference\\\": \\\"INV-0011\\\", \\\"RemainingCredit\\\": 3449.00, \\\"Allocations\\\": [ { \\\"Amount\\\": 1.00, \\\"Date\\\": \\\"\\\\/Date(1552435200000+0000)\\\\/\\\", \\\"Invoice\\\": { \\\"InvoiceID\\\": \\\"c7c37b83-ac95-45ea-88ba-8ad83a5f22fe\\\", \\\"InvoiceNumber\\\": \\\"INV-0004\\\", \\\"Payments\\\": [], \\\"CreditNotes\\\": [], \\\"Prepayments\\\": [], \\\"Overpayments\\\": [], \\\"HasErrors\\\": false, \\\"IsDiscounted\\\": false, \\\"LineItems\\\": [] } } ], \\\"Payments\\\": [], \\\"HasAttachments\\\": true, \\\"Attachments\\\": [ { \\\"AttachmentID\\\": \\\"2ca06aa0-3629-474a-9401-553d4b7fa9b0\\\", \\\"FileName\\\": \\\"giphy.gif\\\", \\\"Url\\\": \\\"https://api.xero.com/api.xro/2.0/banktransaction/ce0cddef-cf5a-4e59-b638-f225679115a7/Attachments/giphy.gif\\\", \\\"MimeType\\\": \\\"image/gif\\\", \\\"ContentLength\\\": 495727 } ], \\\"Contact\\\": { \\\"ContactID\\\": \\\"be392c72-c121-4f83-9512-03ac71e54c20\\\", \\\"ContactStatus\\\": \\\"ACTIVE\\\", \\\"Name\\\": \\\"Luke Skywalker\\\", \\\"EmailAddress\\\": \\\"\\\", \\\"BankAccountDetails\\\": \\\"\\\", \\\"Addresses\\\": [ { \\\"AddressType\\\": \\\"STREET\\\", \\\"City\\\": \\\"\\\", \\\"Region\\\": \\\"\\\", \\\"PostalCode\\\": \\\"\\\", \\\"Country\\\": \\\"\\\" }, { \\\"AddressType\\\": \\\"POBOX\\\", \\\"City\\\": \\\"\\\", \\\"Region\\\": \\\"\\\", \\\"PostalCode\\\": \\\"\\\", \\\"Country\\\": \\\"\\\" } ], \\\"Phones\\\": [ { \\\"PhoneType\\\": \\\"DEFAULT\\\", \\\"PhoneNumber\\\": \\\"\\\", \\\"PhoneAreaCode\\\": \\\"\\\", \\\"PhoneCountryCode\\\": \\\"\\\" }, { \\\"PhoneType\\\": \\\"DDI\\\", \\\"PhoneNumber\\\": \\\"\\\", \\\"PhoneAreaCode\\\": \\\"\\\", \\\"PhoneCountryCode\\\": \\\"\\\" }, { \\\"PhoneType\\\": \\\"FAX\\\", \\\"PhoneNumber\\\": \\\"\\\", \\\"PhoneAreaCode\\\": \\\"\\\", \\\"PhoneCountryCode\\\": \\\"\\\" }, { \\\"PhoneType\\\": \\\"MOBILE\\\", \\\"PhoneNumber\\\": \\\"\\\", \\\"PhoneAreaCode\\\": \\\"\\\", \\\"PhoneCountryCode\\\": \\\"\\\" } ], \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1552329691573+0000)\\\\/\\\", \\\"ContactGroups\\\": [], \\\"DefaultCurrency\\\": \\\"NZD\\\", \\\"ContactPersons\\\": [], \\\"HasValidationErrors\\\": false }, \\\"DateString\\\": \\\"2019-03-13T00:00:00\\\", \\\"Date\\\": \\\"\\\\/Date(1552435200000+0000)\\\\/\\\", \\\"Status\\\": \\\"AUTHORISED\\\", \\\"LineAmountTypes\\\": \\\"Exclusive\\\", \\\"LineItems\\\": [ { \\\"Description\\\": \\\"Light Speeder\\\", \\\"UnitAmount\\\": 3000.00, \\\"TaxType\\\": \\\"OUTPUT2\\\", \\\"TaxAmount\\\": 450.00, \\\"LineAmount\\\": 3000.00, \\\"AccountCode\\\": \\\"200\\\", \\\"Tracking\\\": [], \\\"Quantity\\\": 1.0000, \\\"DiscountEnteredAsPercent\\\": true, \\\"ValidationErrors\\\": [] } ], \\\"SubTotal\\\": 3000.00, \\\"TotalTax\\\": 450.00, \\\"Total\\\": 3450.00, \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1552522424850+0000)\\\\/\\\", \\\"CurrencyCode\\\": \\\"NZD\\\" } ] }\""
```


# Allows You to Create an Allocation for Prepayments

```csharp
AllowsYouToCreateAnAllocationForPrepaymentsAsync(
    bool summarizeErrors,
    string prepaymentID,
    string xeroTenantId,
    Models.AllowsYouToCreateAnAllocationForPrepaymentsRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `summarizeErrors` | `bool` | Query, Required | If false return 200 OK and mix of successfully created objects and any with validation errors |
| `prepaymentID` | `string` | Template, Required | (Required) Unique identifier for Prepayment |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | [`AllowsYouToCreateAnAllocationForPrepaymentsRequest`](../../doc/models/allows-you-to-create-an-allocation-for-prepayments-request.md) | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
bool summarizeErrors = false;
string prepaymentID = "<uuid>";
string xeroTenantId = "<string>";
AllowsYouToCreateAnAllocationForPrepaymentsRequest body = new AllowsYouToCreateAnAllocationForPrepaymentsRequest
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
    string result = await prepaymentIDController.AllowsYouToCreateAnAllocationForPrepaymentsAsync(
        summarizeErrors,
        prepaymentID,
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
"\"{ \\\"Id\\\": \\\"d4758808-d14d-45d5-851a-52787ae5739a\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1552522424927)\\\\/\\\", \\\"Allocations\\\": [ { \\\"Amount\\\": 1.00, \\\"Date\\\": \\\"\\\\/Date(1552435200000+0000)\\\\/\\\", \\\"Invoice\\\": { \\\"InvoiceID\\\": \\\"c7c37b83-ac95-45ea-88ba-8ad83a5f22fe\\\", \\\"Payments\\\": [], \\\"CreditNotes\\\": [], \\\"Prepayments\\\": [], \\\"Overpayments\\\": [], \\\"HasErrors\\\": false, \\\"IsDiscounted\\\": false, \\\"LineItems\\\": [], \\\"ValidationErrors\\\": [] }, \\\"Prepayment\\\": { \\\"PrepaymentID\\\": \\\"ce0cddef-cf5a-4e59-b638-f225679115a7\\\", \\\"ID\\\": \\\"ce0cddef-cf5a-4e59-b638-f225679115a7\\\", \\\"LineItems\\\": [] }, \\\"ValidationErrors\\\": [] } ] }\""
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`AFailedRequestDueToValidationErrorException`](../../doc/models/a-failed-request-due-to-validation-error-exception.md) |

