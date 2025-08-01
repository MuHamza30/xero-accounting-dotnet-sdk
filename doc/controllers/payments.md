# Payments

```csharp
PaymentsController paymentsController = client.PaymentsController;
```

## Class Name

`PaymentsController`

## Methods

* [Allows You to Retrieve Payments for Invoices and Credit Notes](../../doc/controllers/payments.md#allows-you-to-retrieve-payments-for-invoices-and-credit-notes)
* [Allows You to Create Multiple Payments for Invoices or Credit Notes](../../doc/controllers/payments.md#allows-you-to-create-multiple-payments-for-invoices-or-credit-notes)
* [Allows You to Create a Single Payment for Invoices or Credit Notes](../../doc/controllers/payments.md#allows-you-to-create-a-single-payment-for-invoices-or-credit-notes)


# Allows You to Retrieve Payments for Invoices and Credit Notes

```csharp
AllowsYouToRetrievePaymentsForInvoicesAndCreditNotesAsync(
    string mWhere,
    string order,
    string page,
    string ifModifiedSince,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `mWhere` | `string` | Query, Required | Filter by an any element |
| `order` | `string` | Query, Required | Order by an any element |
| `page` | `string` | Query, Required | Up to 100 payments will be returned in a single API call |
| `ifModifiedSince` | `string` | Header, Required | Only records created or modified since this timestamp will be returned |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string mWhere = "<string>";
string order = "<string>";
string page = "<integer>";
string ifModifiedSince = "<dateTime>";
string xeroTenantId = "<string>";
try
{
    string result = await paymentsController.AllowsYouToRetrievePaymentsForInvoicesAndCreditNotesAsync(
        mWhere,
        order,
        page,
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
"\"{ \\\"Id\\\": \\\"9f310473-e1b5-4704-a25c-eec653deb596\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1552431874205)\\\\/\\\", \\\"Payments\\\": [ { \\\"PaymentID\\\": \\\"99ea7f6b-c513-4066-bc27-b7c65dcd76c2\\\", \\\"BatchPaymentID\\\": \\\"b54aa50c-794c-461b-89d1-846e1b84d9c0\\\", \\\"BatchPayment\\\": { \\\"Account\\\": { \\\"AccountID\\\": \\\"5690f1e8-1d02-4893-90c2-ee1a69eff942\\\" }, \\\"BatchPaymentID\\\": \\\"b54aa50c-794c-461b-89d1-846e1b84d9c0\\\", \\\"Date\\\": \\\"\\\\/Date(1552521600000+0000)\\\\/\\\", \\\"Type\\\": \\\"RECBATCH\\\", \\\"Status\\\": \\\"AUTHORISED\\\", \\\"TotalAmount\\\": \\\"50.00\\\", \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1541176592690+0000)\\\\/\\\", \\\"IsReconciled\\\": \\\"false\\\" }, \\\"Date\\\": \\\"\\\\/Date(1543449600000+0000)\\\\/\\\", \\\"BankAmount\\\": 46.00, \\\"Amount\\\": 46.00, \\\"Reference\\\": \\\"\\\", \\\"CurrencyRate\\\": 1.000000, \\\"PaymentType\\\": \\\"ACCRECPAYMENT\\\", \\\"Status\\\": \\\"AUTHORISED\\\", \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1541176592690+0000)\\\\/\\\", \\\"HasAccount\\\": true, \\\"IsReconciled\\\": false, \\\"Account\\\": { \\\"AccountID\\\": \\\"5690f1e8-1d02-4893-90c2-ee1a69eff942\\\", \\\"Code\\\": \\\"970\\\" }, \\\"Invoice\\\": { \\\"Type\\\": \\\"ACCREC\\\", \\\"InvoiceID\\\": \\\"046d8a6d-1ae1-4b4d-9340-5601bdf41b87\\\", \\\"InvoiceNumber\\\": \\\"INV-0002\\\", \\\"Payments\\\": [], \\\"CreditNotes\\\": [], \\\"Prepayments\\\": [], \\\"Overpayments\\\": [], \\\"HasErrors\\\": false, \\\"IsDiscounted\\\": false, \\\"Contact\\\": { \\\"ContactID\\\": \\\"a3675fc4-f8dd-4f03-ba5b-f1870566bcd7\\\", \\\"ContactNumber\\\": \\\"\\\", \\\"Name\\\": \\\"Barney Rubble-83203\\\", \\\"Addresses\\\": [], \\\"Phones\\\": [], \\\"ContactGroups\\\": [], \\\"ContactPersons\\\": [], \\\"HasValidationErrors\\\": false }, \\\"LineItems\\\": [], \\\"CurrencyCode\\\": \\\"NZD\\\" }, \\\"HasValidationErrors\\\": false }, { \\\"PaymentID\\\": \\\"6b037c9b-2e5d-4905-84d3-eabfb3438242\\\", \\\"Date\\\": \\\"\\\\/Date(1552521600000+0000)\\\\/\\\", \\\"BankAmount\\\": 2.00, \\\"Amount\\\": 2.00, \\\"Reference\\\": \\\"Too much\\\", \\\"CurrencyRate\\\": 1.000000, \\\"PaymentType\\\": \\\"ARCREDITPAYMENT\\\", \\\"Status\\\": \\\"AUTHORISED\\\", \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1551812346173+0000)\\\\/\\\", \\\"HasAccount\\\": true, \\\"IsReconciled\\\": false, \\\"Account\\\": { \\\"AccountID\\\": \\\"136ebd08-60ea-4592-8982-be92c153b53a\\\", \\\"Code\\\": \\\"980\\\" }, \\\"Invoice\\\": { \\\"Type\\\": \\\"ACCRECCREDIT\\\", \\\"InvoiceID\\\": \\\"249f15fa-f2a7-4acc-8769-0984103f2225\\\", \\\"InvoiceNumber\\\": \\\"CN-0005\\\", \\\"Payments\\\": [], \\\"CreditNotes\\\": [], \\\"Prepayments\\\": [], \\\"Overpayments\\\": [], \\\"HasErrors\\\": false, \\\"IsDiscounted\\\": false, \\\"Contact\\\": { \\\"ContactID\\\": \\\"430fa14a-f945-44d3-9f97-5df5e28441b8\\\", \\\"ContactNumber\\\": \\\"\\\", \\\"Name\\\": \\\"Liam Gallagher\\\", \\\"Addresses\\\": [], \\\"Phones\\\": [], \\\"ContactGroups\\\": [], \\\"ContactPersons\\\": [], \\\"HasValidationErrors\\\": false }, \\\"LineItems\\\": [], \\\"CurrencyCode\\\": \\\"NZD\\\" }, \\\"HasValidationErrors\\\": false } ] }\""
```


# Allows You to Create Multiple Payments for Invoices or Credit Notes

```csharp
AllowsYouToCreateMultiplePaymentsForInvoicesOrCreditNotesAsync(
    bool summarizeErrors,
    string xeroTenantId,
    Models.AllowsYouToCreateMultiplePaymentsForInvoicesOrCreditNotesRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `summarizeErrors` | `bool` | Query, Required | If false return 200 OK and mix of successfully created objects and any with validation errors |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | [`AllowsYouToCreateMultiplePaymentsForInvoicesOrCreditNotesRequest`](../../doc/models/allows-you-to-create-multiple-payments-for-invoices-or-credit-notes-request.md) | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
bool summarizeErrors = false;
string xeroTenantId = "<string>";
AllowsYouToCreateMultiplePaymentsForInvoicesOrCreditNotesRequest body = new AllowsYouToCreateMultiplePaymentsForInvoicesOrCreditNotesRequest
{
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
};

try
{
    string result = await paymentsController.AllowsYouToCreateMultiplePaymentsForInvoicesOrCreditNotesAsync(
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
"\"{ \\\"Id\\\": \\\"83b5715a-6a77-4c16-b5b8-2da08b5fde44\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1552432238716)\\\\/\\\", \\\"Payments\\\": [ { \\\"PaymentID\\\": \\\"61ed71fc-01bf-4eb8-8419-8a18789ff45f\\\", \\\"Date\\\": \\\"\\\\/Date(1552348800000+0000)\\\\/\\\", \\\"BankAmount\\\": 1.00, \\\"Amount\\\": 1.00, \\\"CurrencyRate\\\": 1.000000, \\\"PaymentType\\\": \\\"ACCRECPAYMENT\\\", \\\"Status\\\": \\\"AUTHORISED\\\", \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1552432238623+0000)\\\\/\\\", \\\"HasAccount\\\": true, \\\"IsReconciled\\\": false, \\\"Account\\\": { \\\"AccountID\\\": \\\"5690f1e8-1d02-4893-90c2-ee1a69eff942\\\", \\\"Code\\\": \\\"970\\\", \\\"Name\\\": \\\"Owner A Funds Introduced\\\" }, \\\"Invoice\\\": { \\\"Type\\\": \\\"ACCREC\\\", \\\"InvoiceID\\\": \\\"c7c37b83-ac95-45ea-88ba-8ad83a5f22fe\\\", \\\"InvoiceNumber\\\": \\\"INV-0004\\\", \\\"Reference\\\": \\\"\\\", \\\"Prepayments\\\": [], \\\"Overpayments\\\": [], \\\"AmountDue\\\": 229.00, \\\"AmountPaid\\\": 1.00, \\\"SentToContact\\\": false, \\\"CurrencyRate\\\": 1.000000, \\\"HasErrors\\\": false, \\\"IsDiscounted\\\": false, \\\"Contact\\\": { \\\"ContactID\\\": \\\"a3675fc4-f8dd-4f03-ba5b-f1870566bcd7\\\", \\\"Name\\\": \\\"Barney Rubble-83203\\\", \\\"ContactPersons\\\": [], \\\"HasValidationErrors\\\": false }, \\\"DateString\\\": \\\"2018-10-10T00:00:00\\\", \\\"Date\\\": \\\"\\\\/Date(1539129600000+0000)\\\\/\\\", \\\"DueDateString\\\": \\\"2018-10-18T00:00:00\\\", \\\"DueDate\\\": \\\"\\\\/Date(1539820800000+0000)\\\\/\\\", \\\"Status\\\": \\\"AUTHORISED\\\", \\\"LineAmountTypes\\\": \\\"Exclusive\\\", \\\"LineItems\\\": [ { \\\"Description\\\": \\\"boo\\\", \\\"UnitAmount\\\": 200.00, \\\"TaxType\\\": \\\"OUTPUT2\\\", \\\"TaxAmount\\\": 30.00, \\\"LineAmount\\\": 200.00, \\\"AccountCode\\\": \\\"200\\\", \\\"Tracking\\\": [], \\\"Quantity\\\": 1.0000, \\\"LineItemID\\\": \\\"173dfdb9-43b5-4bd2-ae25-9419e662a3a7\\\", \\\"ValidationErrors\\\": [] } ], \\\"SubTotal\\\": 200.00, \\\"TotalTax\\\": 30.00, \\\"Total\\\": 230.00, \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1552432238623+0000)\\\\/\\\", \\\"CurrencyCode\\\": \\\"NZD\\\" }, \\\"HasValidationErrors\\\": true, \\\"ValidationErrors\\\": [ { \\\"Message\\\": \\\"Payment amount exceeds the amount outstanding on this document\\\" } ] } ] }\""
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`AFailedRequestDueToValidationErrorException`](../../doc/models/a-failed-request-due-to-validation-error-exception.md) |


# Allows You to Create a Single Payment for Invoices or Credit Notes

```csharp
AllowsYouToCreateASinglePaymentForInvoicesOrCreditNotesAsync(
    string xeroTenantId,
    Models.AllowsYouToCreateASinglePaymentForInvoicesOrCreditNotesRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | [`AllowsYouToCreateASinglePaymentForInvoicesOrCreditNotesRequest`](../../doc/models/allows-you-to-create-a-single-payment-for-invoices-or-credit-notes-request.md) | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
string xeroTenantId = "<string>";
AllowsYouToCreateASinglePaymentForInvoicesOrCreditNotesRequest body = new AllowsYouToCreateASinglePaymentForInvoicesOrCreditNotesRequest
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
};

try
{
    string result = await paymentsController.AllowsYouToCreateASinglePaymentForInvoicesOrCreditNotesAsync(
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
"\"{ \\\"Id\\\": \\\"83b5715a-6a77-4c16-b5b8-2da08b5fde44\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1552432238716)\\\\/\\\", \\\"Payments\\\": [ { \\\"PaymentID\\\": \\\"61ed71fc-01bf-4eb8-8419-8a18789ff45f\\\", \\\"Date\\\": \\\"\\\\/Date(1552348800000+0000)\\\\/\\\", \\\"BankAmount\\\": 1.00, \\\"Amount\\\": 1.00, \\\"CurrencyRate\\\": 1.000000, \\\"PaymentType\\\": \\\"ACCRECPAYMENT\\\", \\\"Status\\\": \\\"AUTHORISED\\\", \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1552432238623+0000)\\\\/\\\", \\\"HasAccount\\\": true, \\\"IsReconciled\\\": false, \\\"Account\\\": { \\\"AccountID\\\": \\\"5690f1e8-1d02-4893-90c2-ee1a69eff942\\\", \\\"Code\\\": \\\"970\\\", \\\"Name\\\": \\\"Owner A Funds Introduced\\\" }, \\\"Invoice\\\": { \\\"Type\\\": \\\"ACCREC\\\", \\\"InvoiceID\\\": \\\"c7c37b83-ac95-45ea-88ba-8ad83a5f22fe\\\", \\\"InvoiceNumber\\\": \\\"INV-0004\\\", \\\"Reference\\\": \\\"\\\", \\\"Prepayments\\\": [], \\\"Overpayments\\\": [], \\\"AmountDue\\\": 229.00, \\\"AmountPaid\\\": 1.00, \\\"SentToContact\\\": false, \\\"CurrencyRate\\\": 1.000000, \\\"HasErrors\\\": false, \\\"IsDiscounted\\\": false, \\\"Contact\\\": { \\\"ContactID\\\": \\\"a3675fc4-f8dd-4f03-ba5b-f1870566bcd7\\\", \\\"Name\\\": \\\"Barney Rubble-83203\\\", \\\"ContactPersons\\\": [], \\\"HasValidationErrors\\\": false }, \\\"DateString\\\": \\\"2018-10-10T00:00:00\\\", \\\"Date\\\": \\\"\\\\/Date(1539129600000+0000)\\\\/\\\", \\\"DueDateString\\\": \\\"2018-10-18T00:00:00\\\", \\\"DueDate\\\": \\\"\\\\/Date(1539820800000+0000)\\\\/\\\", \\\"Status\\\": \\\"AUTHORISED\\\", \\\"LineAmountTypes\\\": \\\"Exclusive\\\", \\\"LineItems\\\": [ { \\\"Description\\\": \\\"boo\\\", \\\"UnitAmount\\\": 200.00, \\\"TaxType\\\": \\\"OUTPUT2\\\", \\\"TaxAmount\\\": 30.00, \\\"LineAmount\\\": 200.00, \\\"AccountCode\\\": \\\"200\\\", \\\"Tracking\\\": [], \\\"Quantity\\\": 1.0000, \\\"LineItemID\\\": \\\"173dfdb9-43b5-4bd2-ae25-9419e662a3a7\\\", \\\"ValidationErrors\\\": [] } ], \\\"SubTotal\\\": 200.00, \\\"TotalTax\\\": 30.00, \\\"Total\\\": 230.00, \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1552432238623+0000)\\\\/\\\", \\\"CurrencyCode\\\": \\\"NZD\\\" }, \\\"HasValidationErrors\\\": true, \\\"ValidationErrors\\\": [ { \\\"Message\\\": \\\"Payment amount exceeds the amount outstanding on this document\\\" } ] } ] }\""
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`AFailedRequestDueToValidationErrorException`](../../doc/models/a-failed-request-due-to-validation-error-exception.md) |

