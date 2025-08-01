# Overpayment ID

```csharp
OverpaymentIDController overpaymentIDController = client.OverpaymentIDController;
```

## Class Name

`OverpaymentIDController`

## Methods

* [Allows You to Retrieve a Specified Overpayments](../../doc/controllers/overpayment-id.md#allows-you-to-retrieve-a-specified-overpayments)
* [Allows You to Create a Single Allocation for an Overpayment](../../doc/controllers/overpayment-id.md#allows-you-to-create-a-single-allocation-for-an-overpayment)


# Allows You to Retrieve a Specified Overpayments

```csharp
AllowsYouToRetrieveASpecifiedOverpaymentsAsync(
    string overpaymentID,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `overpaymentID` | `string` | Template, Required | (Required) Unique identifier for a Overpayment |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string overpaymentID = "<uuid>";
string xeroTenantId = "<string>";
try
{
    string result = await overpaymentIDController.AllowsYouToRetrieveASpecifiedOverpaymentsAsync(
        overpaymentID,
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
"\" { \\\"Id\\\": \\\"46c9e8e2-9410-4e75-9297-f0ca8fa76c32\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1553278835158)\\\\/\\\", \\\"Overpayments\\\": [ { \\\"OverpaymentID\\\": \\\"ed7f6041-c915-4667-bd1d-54c48e92161e\\\", \\\"ID\\\": \\\"ed7f6041-c915-4667-bd1d-54c48e92161e\\\", \\\"CurrencyRate\\\": 1.000000, \\\"Type\\\": \\\"SPEND-OVERPAYMENT\\\", \\\"RemainingCredit\\\": 2999.00, \\\"Allocations\\\": [ { \\\"Amount\\\": 1.00, \\\"Date\\\": \\\"\\\\/Date(1552348800000+0000)\\\\/\\\", \\\"Invoice\\\": { \\\"InvoiceID\\\": \\\"c45720a1-ade3-4a38-a064-d15489be6841\\\", \\\"InvoiceNumber\\\": \\\"\\\", \\\"Payments\\\": [], \\\"CreditNotes\\\": [], \\\"Prepayments\\\": [], \\\"Overpayments\\\": [], \\\"HasErrors\\\": false, \\\"IsDiscounted\\\": false, \\\"LineItems\\\": [] } } ], \\\"Payments\\\": [], \\\"HasAttachments\\\": true, \\\"Attachments\\\": [ { \\\"AttachmentID\\\": \\\"247dd942-5245-47a7-adb1-4d9ea075b431\\\", \\\"FileName\\\": \\\"giphy.gif\\\", \\\"Url\\\": \\\"https://api.xero.com/api.xro/2.0/banktransaction/ed7f6041-c915-4667-bd1d-54c48e92161e/Attachments/giphy.gif\\\", \\\"MimeType\\\": \\\"image/gif\\\", \\\"ContentLength\\\": 495727 } ], \\\"Contact\\\": { \\\"ContactID\\\": \\\"430fa14a-f945-44d3-9f97-5df5e28441b8\\\", \\\"ContactStatus\\\": \\\"ACTIVE\\\", \\\"Name\\\": \\\"Liam Gallagher\\\", \\\"FirstName\\\": \\\"Liam\\\", \\\"LastName\\\": \\\"Gallagher\\\", \\\"EmailAddress\\\": \\\"liam@rockstar.com\\\", \\\"BankAccountDetails\\\": \\\"\\\", \\\"Addresses\\\": [ { \\\"AddressType\\\": \\\"STREET\\\", \\\"City\\\": \\\"\\\", \\\"Region\\\": \\\"\\\", \\\"PostalCode\\\": \\\"\\\", \\\"Country\\\": \\\"\\\", \\\"AttentionTo\\\": \\\"\\\" }, { \\\"AddressType\\\": \\\"POBOX\\\", \\\"City\\\": \\\"Anytown\\\", \\\"Region\\\": \\\"NY\\\", \\\"PostalCode\\\": \\\"10101\\\", \\\"Country\\\": \\\"USA\\\", \\\"AttentionTo\\\": \\\"\\\" } ], \\\"Phones\\\": [ { \\\"PhoneType\\\": \\\"DEFAULT\\\", \\\"PhoneNumber\\\": \\\"222-2222\\\", \\\"PhoneAreaCode\\\": \\\"212\\\", \\\"PhoneCountryCode\\\": \\\"\\\" }, { \\\"PhoneType\\\": \\\"DDI\\\", \\\"PhoneNumber\\\": \\\"\\\", \\\"PhoneAreaCode\\\": \\\"\\\", \\\"PhoneCountryCode\\\": \\\"\\\" }, { \\\"PhoneType\\\": \\\"FAX\\\", \\\"PhoneNumber\\\": \\\"333-2233\\\", \\\"PhoneAreaCode\\\": \\\"212\\\", \\\"PhoneCountryCode\\\": \\\"\\\" }, { \\\"PhoneType\\\": \\\"MOBILE\\\", \\\"PhoneNumber\\\": \\\"444-3433\\\", \\\"PhoneAreaCode\\\": \\\"212\\\", \\\"PhoneCountryCode\\\": \\\"\\\" } ], \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1551747281053+0000)\\\\/\\\", \\\"ContactGroups\\\": [], \\\"ContactPersons\\\": [], \\\"HasValidationErrors\\\": false }, \\\"DateString\\\": \\\"2019-03-12T00:00:00\\\", \\\"Date\\\": \\\"\\\\/Date(1552348800000+0000)\\\\/\\\", \\\"Status\\\": \\\"AUTHORISED\\\", \\\"LineAmountTypes\\\": \\\"NoTax\\\", \\\"LineItems\\\": [ { \\\"Description\\\": \\\"Broken TV deposit\\\", \\\"UnitAmount\\\": 3000.00, \\\"TaxType\\\": \\\"NONE\\\", \\\"TaxAmount\\\": 0.00, \\\"LineAmount\\\": 3000.00, \\\"AccountCode\\\": \\\"800\\\", \\\"Tracking\\\": [], \\\"Quantity\\\": 1.0000, \\\"DiscountEnteredAsPercent\\\": true, \\\"ValidationErrors\\\": [] } ], \\\"SubTotal\\\": 3000.00, \\\"TotalTax\\\": 0.00, \\\"Total\\\": 3000.00, \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1552428952890+0000)\\\\/\\\", \\\"CurrencyCode\\\": \\\"NZD\\\" } ] }\""
```


# Allows You to Create a Single Allocation for an Overpayment

```csharp
AllowsYouToCreateASingleAllocationForAnOverpaymentAsync(
    bool summarizeErrors,
    string overpaymentID,
    string xeroTenantId,
    Models.AllowsYouToCreateASingleAllocationForAnOverpaymentRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `summarizeErrors` | `bool` | Query, Required | If false return 200 OK and mix of successfully created objects and any with validation errors |
| `overpaymentID` | `string` | Template, Required | (Required) Unique identifier for a Overpayment |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | [`AllowsYouToCreateASingleAllocationForAnOverpaymentRequest`](../../doc/models/allows-you-to-create-a-single-allocation-for-an-overpayment-request.md) | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
bool summarizeErrors = false;
string overpaymentID = "<uuid>";
string xeroTenantId = "<string>";
AllowsYouToCreateASingleAllocationForAnOverpaymentRequest body = new AllowsYouToCreateASingleAllocationForAnOverpaymentRequest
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
    string result = await overpaymentIDController.AllowsYouToCreateASingleAllocationForAnOverpaymentAsync(
        summarizeErrors,
        overpaymentID,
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
"\"{ \\\"Id\\\": \\\"3b7f7be2-384a-4703-bcfb-c56e9116c914\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1552428952968)\\\\/\\\", \\\"Allocations\\\": [ { \\\"Amount\\\": 1.00, \\\"Date\\\": \\\"\\\\/Date(1552348800000+0000)\\\\/\\\", \\\"Invoice\\\": { \\\"InvoiceID\\\": \\\"c45720a1-ade3-4a38-a064-d15489be6841\\\", \\\"Payments\\\": [], \\\"CreditNotes\\\": [], \\\"Prepayments\\\": [], \\\"Overpayments\\\": [], \\\"HasErrors\\\": false, \\\"IsDiscounted\\\": false, \\\"LineItems\\\": [], \\\"ValidationErrors\\\": [] }, \\\"Overpayment\\\": { \\\"OverpaymentID\\\": \\\"ed7f6041-c915-4667-bd1d-54c48e92161e\\\", \\\"ID\\\": \\\"ed7f6041-c915-4667-bd1d-54c48e92161e\\\", \\\"LineItems\\\": [] }, \\\"ValidationErrors\\\": [] } ] }\""
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`AFailedRequestDueToValidationErrorException`](../../doc/models/a-failed-request-due-to-validation-error-exception.md) |

