# Batch Payments

```csharp
BatchPaymentsController batchPaymentsController = client.BatchPaymentsController;
```

## Class Name

`BatchPaymentsController`

## Methods

* [Retrieve Either One or Many Batch Payments for Invoices](../../doc/controllers/batch-payments.md#retrieve-either-one-or-many-batch-payments-for-invoices)
* [Create One or Many Batch Payments for Invoices](../../doc/controllers/batch-payments.md#create-one-or-many-batch-payments-for-invoices)


# Retrieve Either One or Many Batch Payments for Invoices

```csharp
RetrieveEitherOneOrManyBatchPaymentsForInvoicesAsync(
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
    string result = await batchPaymentsController.RetrieveEitherOneOrManyBatchPaymentsForInvoicesAsync(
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
"\"{ \\\"Id\\\": \\\"6ab84949-4fe5-4788-a135-4d8f690d24d7\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Xero API Partner\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1550866184006)\\\\/\\\", \\\"BatchPayments\\\": [ { \\\"Account\\\": { \\\"AccountID\\\": \\\"6f7594f2-f059-4d56-9e67-47ac9733bfe9\\\" }, \\\"Reference\\\": \\\"Hello World\\\", \\\"BatchPaymentID\\\": \\\"d0e9bbbf-5b8a-48b6-906a-035591fcb061\\\", \\\"DateString\\\": \\\"2017-11-28T00:00:00\\\", \\\"Date\\\": \\\"\\\\/Date(1511827200000+0000)\\\\/\\\", \\\"Payments\\\": [ { \\\"Invoice\\\": { \\\"InvoiceID\\\": \\\"0975dec2-0cf6-498d-9c9f-c6775b45c61d\\\", \\\"Payments\\\": [], \\\"CreditNotes\\\": [], \\\"Prepayments\\\": [], \\\"Overpayments\\\": [], \\\"HasErrors\\\": false, \\\"IsDiscounted\\\": false, \\\"LineItems\\\": [] }, \\\"PaymentID\\\": \\\"97ec2ef8-f4d6-4de5-9f2a-385d41cdc2fc\\\", \\\"Amount\\\": 200.00 }, { \\\"Invoice\\\": { \\\"InvoiceID\\\": \\\"600982d9-6605-4e11-afa1-d8dec2be7b52\\\", \\\"Payments\\\": [], \\\"CreditNotes\\\": [], \\\"Prepayments\\\": [], \\\"Overpayments\\\": [], \\\"HasErrors\\\": false, \\\"IsDiscounted\\\": false, \\\"LineItems\\\": [] }, \\\"PaymentID\\\": \\\"e232795f-b919-4865-a754-12f6ae8402c0\\\", \\\"Amount\\\": 200.00 }, { \\\"Invoice\\\": { \\\"InvoiceID\\\": \\\"99a2bd54-4ab1-413c-90bb-57f6464fe5d6\\\", \\\"Payments\\\": [], \\\"CreditNotes\\\": [], \\\"Prepayments\\\": [], \\\"Overpayments\\\": [], \\\"HasErrors\\\": false, \\\"IsDiscounted\\\": false, \\\"LineItems\\\": [] }, \\\"PaymentID\\\": \\\"c2d571a5-38ff-4d37-9d43-dfadb4ad53ff\\\", \\\"Amount\\\": 200.00 }, { \\\"Invoice\\\": { \\\"InvoiceID\\\": \\\"c81942c8-bfc5-4c88-a21a-b892a4a8c1c5\\\", \\\"Payments\\\": [], \\\"CreditNotes\\\": [], \\\"Prepayments\\\": [], \\\"Overpayments\\\": [], \\\"HasErrors\\\": false, \\\"IsDiscounted\\\": false, \\\"LineItems\\\": [] }, \\\"PaymentID\\\": \\\"0f3c18dc-49bd-47a4-a875-03c84a29978f\\\", \\\"Amount\\\": 200.00 }, { \\\"Invoice\\\": { \\\"InvoiceID\\\": \\\"6c9a1d89-8319-42f6-87d6-7690e748af85\\\", \\\"Payments\\\": [], \\\"CreditNotes\\\": [], \\\"Prepayments\\\": [], \\\"Overpayments\\\": [], \\\"HasErrors\\\": false, \\\"IsDiscounted\\\": false, \\\"LineItems\\\": [] }, \\\"PaymentID\\\": \\\"43541eed-f3ac-44ac-88cb-9fe1cb7ed8b8\\\", \\\"Amount\\\": 200.00 } ], \\\"Type\\\": \\\"RECBATCH\\\", \\\"Status\\\": \\\"AUTHORISED\\\", \\\"TotalAmount\\\": 1000.00, \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1511893792820+0000)\\\\/\\\", \\\"IsReconciled\\\": false } ] }\""
```


# Create One or Many Batch Payments for Invoices

```csharp
CreateOneOrManyBatchPaymentsForInvoicesAsync(
    bool summarizeErrors,
    string xeroTenantId,
    Models.CreateOneOrManyBatchPaymentsForInvoicesRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `summarizeErrors` | `bool` | Query, Required | If false return 200 OK and mix of successfully created objects and any with validation errors |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | [`CreateOneOrManyBatchPaymentsForInvoicesRequest`](../../doc/models/create-one-or-many-batch-payments-for-invoices-request.md) | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
bool summarizeErrors = false;
string xeroTenantId = "<string>";
CreateOneOrManyBatchPaymentsForInvoicesRequest body = new CreateOneOrManyBatchPaymentsForInvoicesRequest
{
    BatchPayments = new List<BatchPayment>
    {
        new BatchPayment
        {
            Account = new Account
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
            Reference = "<string>",
            Particulars = "<string>",
            Code = "<string>",
            Details = "<string>",
            Narrative = "<string>",
            DateString = "<string>",
            Date = "<string>",
            Amount = "<double>",
            Payments = new List<Payment>
            {
                new Payment
                {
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
                    InvoiceNumber = "<string>",
                    CreditNoteNumber = "<string>",
                    Account = new Account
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
                    Code = "<string>",
                    Date = "<string>",
                    CurrencyRate = "<double>",
                    Amount = "<double>",
                    Reference = "<string>",
                    IsReconciled = "<boolean>",
                    Status = "<string>",
                    PaymentID = "<uuid>",
                    BankAccountNumber = "<string>",
                    Particulars = "<string>",
                    Details = "<string>",
                    HasAccount = "false",
                    HasValidationErrors = "false",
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
                new Payment
                {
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
                    InvoiceNumber = "<string>",
                    CreditNoteNumber = "<string>",
                    Account = new Account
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
                    Code = "<string>",
                    Date = "<string>",
                    CurrencyRate = "<double>",
                    Amount = "<double>",
                    Reference = "<string>",
                    IsReconciled = "<boolean>",
                    Status = "<string>",
                    PaymentID = "<uuid>",
                    BankAccountNumber = "<string>",
                    Particulars = "<string>",
                    Details = "<string>",
                    HasAccount = "false",
                    HasValidationErrors = "false",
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
        },
        new BatchPayment
        {
            Account = new Account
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
            Reference = "<string>",
            Particulars = "<string>",
            Code = "<string>",
            Details = "<string>",
            Narrative = "<string>",
            DateString = "<string>",
            Date = "<string>",
            Amount = "<double>",
            Payments = new List<Payment>
            {
                new Payment
                {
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
                    InvoiceNumber = "<string>",
                    CreditNoteNumber = "<string>",
                    Account = new Account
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
                    Code = "<string>",
                    Date = "<string>",
                    CurrencyRate = "<double>",
                    Amount = "<double>",
                    Reference = "<string>",
                    IsReconciled = "<boolean>",
                    Status = "<string>",
                    PaymentID = "<uuid>",
                    BankAccountNumber = "<string>",
                    Particulars = "<string>",
                    Details = "<string>",
                    HasAccount = "false",
                    HasValidationErrors = "false",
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
                new Payment
                {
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
                    InvoiceNumber = "<string>",
                    CreditNoteNumber = "<string>",
                    Account = new Account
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
                    Code = "<string>",
                    Date = "<string>",
                    CurrencyRate = "<double>",
                    Amount = "<double>",
                    Reference = "<string>",
                    IsReconciled = "<boolean>",
                    Status = "<string>",
                    PaymentID = "<uuid>",
                    BankAccountNumber = "<string>",
                    Particulars = "<string>",
                    Details = "<string>",
                    HasAccount = "false",
                    HasValidationErrors = "false",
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
        },
    },
};

try
{
    string result = await batchPaymentsController.CreateOneOrManyBatchPaymentsForInvoicesAsync(
        summarizeErrors,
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
"\"{ \\\"Id\\\": \\\"424745ed-6356-46ad-87d4-3585f9062fb4\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Xero API Partner\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1550865988111)\\\\/\\\", \\\"BatchPayments\\\": [ { \\\"Account\\\": { \\\"AccountID\\\": \\\"5ec2f302-cd60-4f8b-a915-9229dd45e6fa\\\" }, \\\"Reference\\\": \\\"Foobar123\\\", \\\"BatchPaymentID\\\": \\\"d318c343-208e-49fe-b04a-45642349bcf1\\\", \\\"DateString\\\": \\\"2019-02-22T00:00:00\\\", \\\"Date\\\": \\\"\\\\/Date(1550793600000+0000)\\\\/\\\", \\\"Payments\\\": [ { \\\"Invoice\\\": { \\\"InvoiceID\\\": \\\"3323652c-155e-433b-8a73-4dde7cfbf410\\\", \\\"Payments\\\": [], \\\"CreditNotes\\\": [], \\\"Prepayments\\\": [], \\\"Overpayments\\\": [], \\\"HasErrors\\\": false, \\\"IsDiscounted\\\": false, \\\"LineItems\\\": [] }, \\\"PaymentID\\\": \\\"c05098fa-ae3c-4f00-80ec-0a9df07dedff\\\", \\\"Amount\\\": 1.00 }, { \\\"Invoice\\\": { \\\"InvoiceID\\\": \\\"e4abafb4-1f5b-4d9f-80b3-9a7b815bc302\\\", \\\"Payments\\\": [], \\\"CreditNotes\\\": [], \\\"Prepayments\\\": [], \\\"Overpayments\\\": [], \\\"HasErrors\\\": false, \\\"IsDiscounted\\\": false, \\\"LineItems\\\": [] }, \\\"PaymentID\\\": \\\"96409489-2f7d-4804-9a6d-6b939b0e038a\\\", \\\"Amount\\\": 1.00 }, { \\\"Invoice\\\": { \\\"InvoiceID\\\": \\\"e6039672-b161-40cd-b07b-a0178e7186ad\\\", \\\"Payments\\\": [], \\\"CreditNotes\\\": [], \\\"Prepayments\\\": [], \\\"Overpayments\\\": [], \\\"HasErrors\\\": false, \\\"IsDiscounted\\\": false, \\\"LineItems\\\": [] }, \\\"PaymentID\\\": \\\"d2796067-bf71-4f06-b386-81f1454fa866\\\", \\\"Amount\\\": 1.00 } ], \\\"Type\\\": \\\"RECBATCH\\\", \\\"Status\\\": \\\"AUTHORISED\\\", \\\"TotalAmount\\\": 3.00, \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1550865987783+0000)\\\\/\\\", \\\"IsReconciled\\\": false } ] }\""
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`AFailedRequestDueToValidationErrorException`](../../doc/models/a-failed-request-due-to-validation-error-exception.md) |

