# Expense Claim ID

```csharp
ExpenseClaimIDController expenseClaimIDController = client.ExpenseClaimIDController;
```

## Class Name

`ExpenseClaimIDController`

## Methods

* [Allows You to Retrieve a Specified Expense Claim](../../doc/controllers/expense-claim-id.md#allows-you-to-retrieve-a-specified-expense-claim)
* [Allows You to Update Specified Expense Claims](../../doc/controllers/expense-claim-id.md#allows-you-to-update-specified-expense-claims)


# Allows You to Retrieve a Specified Expense Claim

```csharp
AllowsYouToRetrieveASpecifiedExpenseClaimAsync(
    string expenseClaimID,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `expenseClaimID` | `string` | Template, Required | (Required) Unique identifier for a ExpenseClaim |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string expenseClaimID = "<uuid>";
string xeroTenantId = "<string>";
try
{
    string result = await expenseClaimIDController.AllowsYouToRetrieveASpecifiedExpenseClaimAsync(
        expenseClaimID,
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
"\"{ \\\"Id\\\": \\\"b54bb45d-37da-4f53-9f1d-536302d6bad7\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1552325854864)\\\\/\\\", \\\"ExpenseClaims\\\": [ { \\\"ExpenseClaimID\\\": \\\"646b15ab-b874-4e13-82ae-f4385b2ac4b6\\\", \\\"Status\\\": \\\"AUTHORISED\\\", \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1552325851767+0000)\\\\/\\\", \\\"User\\\": { \\\"UserID\\\": \\\"d1164823-0ac1-41ad-987b-b4e30fe0b273\\\", \\\"EmailAddress\\\": \\\"api@xero.com\\\", \\\"FirstName\\\": \\\"API \\\", \\\"LastName\\\": \\\"Team\\\", \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1511957179217+0000)\\\\/\\\", \\\"IsSubscriber\\\": true, \\\"OrganisationRole\\\": \\\"FINANCIALADVISER\\\" }, \\\"Receipts\\\": [ { \\\"ReceiptID\\\": \\\"dc1c7f6d-0a4c-402f-acac-551d62ce5816\\\", \\\"ReceiptNumber\\\": 1, \\\"Status\\\": \\\"AUTHORISED\\\", \\\"User\\\": { \\\"UserID\\\": \\\"d1164823-0ac1-41ad-987b-b4e30fe0b273\\\", \\\"EmailAddress\\\": \\\"api@xero.com\\\", \\\"FirstName\\\": \\\"API \\\", \\\"LastName\\\": \\\"Team\\\", \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1511957179217+0000)\\\\/\\\", \\\"IsSubscriber\\\": true, \\\"OrganisationRole\\\": \\\"FINANCIALADVISER\\\" }, \\\"Contact\\\": { \\\"ContactID\\\": \\\"430fa14a-f945-44d3-9f97-5df5e28441b8\\\", \\\"Name\\\": \\\"Liam Gallagher\\\", \\\"Addresses\\\": [], \\\"Phones\\\": [], \\\"ContactGroups\\\": [], \\\"ContactPersons\\\": [], \\\"HasValidationErrors\\\": false }, \\\"Date\\\": \\\"\\\\/Date(1552348800000+0000)\\\\/\\\", \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1552325848457+0000)\\\\/\\\", \\\"Reference\\\": \\\"\\\", \\\"LineAmountTypes\\\": \\\"NoTax\\\", \\\"LineItems\\\": [ { \\\"Description\\\": \\\"Foobar\\\", \\\"UnitAmount\\\": 20.00, \\\"TaxType\\\": \\\"NONE\\\", \\\"TaxAmount\\\": 0.00, \\\"LineAmount\\\": 40.00, \\\"AccountCode\\\": \\\"400\\\", \\\"Tracking\\\": [], \\\"Quantity\\\": 2.0000 } ], \\\"SubTotal\\\": 40.00, \\\"TotalTax\\\": 0.00, \\\"Total\\\": 40.00, \\\"ID\\\": \\\"dc1c7f6d-0a4c-402f-acac-551d62ce5816\\\", \\\"HasAttachments\\\": false } ], \\\"Payments\\\": [], \\\"Total\\\": 40.00, \\\"AmountDue\\\": 40.00, \\\"AmountPaid\\\": 0.00, \\\"ReportingDate\\\": \\\"\\\\/Date(1552262400000+0000)\\\\/\\\" } ] }\""
```


# Allows You to Update Specified Expense Claims

```csharp
AllowsYouToUpdateSpecifiedExpenseClaimsAsync(
    string expenseClaimID,
    string xeroTenantId,
    Models.AllowsYouToUpdateSpecifiedExpenseClaimsRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `expenseClaimID` | `string` | Template, Required | (Required) Unique identifier for a ExpenseClaim |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | [`AllowsYouToUpdateSpecifiedExpenseClaimsRequest`](../../doc/models/allows-you-to-update-specified-expense-claims-request.md) | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
string expenseClaimID = "<uuid>";
string xeroTenantId = "<string>";
AllowsYouToUpdateSpecifiedExpenseClaimsRequest body = new AllowsYouToUpdateSpecifiedExpenseClaimsRequest
{
    ExpenseClaims = new List<ExpenseClaim>
    {
        new ExpenseClaim
        {
            ExpenseClaimID = "<uuid>",
            Status = "<string>",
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
            User = new User
            {
                UserID = "<uuid>",
                EmailAddress = "<string>",
                FirstName = "<string>",
                LastName = "<string>",
                IsSubscriber = "<boolean>",
                OrganisationRole = "<string>",
            },
            Receipts = new List<Receipt>
            {
                new Receipt
                {
                    Date = "<string>",
                    Contact = new Contact4
                    {
                        ContactID = "<uuid>",
                        ContactNumber = "<string>",
                        AccountNumber = "<string>",
                        ContactStatus = "<string>",
                        Name = "<string>",
                        FirstName = "<string>",
                        LastName = "<string>",
                        EmailAddress = "<string>",
                        SkypeUserName = "<string>",
                        ContactPersons = new List<ContactPerson>
                        {
                            new ContactPerson
                            {
                                FirstName = "<string>",
                                LastName = "<string>",
                                EmailAddress = "<string>",
                                IncludeInEmails = "<boolean>",
                            },
                            new ContactPerson
                            {
                                FirstName = "<string>",
                                LastName = "<string>",
                                EmailAddress = "<string>",
                                IncludeInEmails = "<boolean>",
                            },
                        },
                        BankAccountDetails = "<string>",
                        TaxNumber = "<string>",
                        AccountsReceivableTaxType = "<string>",
                        AccountsPayableTaxType = "<string>",
                        Addresses = new List<Address>
                        {
                            new Address
                            {
                                AddressType = "<string>",
                                AddressLine1 = "<string>",
                                AddressLine2 = "<string>",
                                AddressLine3 = "<string>",
                                AddressLine4 = "<string>",
                                City = "<string>",
                                Region = "<string>",
                                PostalCode = "<string>",
                                Country = "<string>",
                                AttentionTo = "<string>",
                            },
                            new Address
                            {
                                AddressType = "<string>",
                                AddressLine1 = "<string>",
                                AddressLine2 = "<string>",
                                AddressLine3 = "<string>",
                                AddressLine4 = "<string>",
                                City = "<string>",
                                Region = "<string>",
                                PostalCode = "<string>",
                                Country = "<string>",
                                AttentionTo = "<string>",
                            },
                        },
                        Phones = new List<Phone>
                        {
                            new Phone
                            {
                                PhoneType = "<string>",
                                PhoneNumber = "<string>",
                                PhoneAreaCode = "<string>",
                                PhoneCountryCode = "<string>",
                            },
                            new Phone
                            {
                                PhoneType = "<string>",
                                PhoneNumber = "<string>",
                                PhoneAreaCode = "<string>",
                                PhoneCountryCode = "<string>",
                            },
                        },
                        IsSupplier = "<boolean>",
                        IsCustomer = "<boolean>",
                        DefaultCurrency = "<string>",
                        XeroNetworkKey = "<string>",
                        SalesDefaultAccountCode = "<string>",
                        PurchasesDefaultAccountCode = "<string>",
                        SalesTrackingCategories = new List<SalesTrackingCategory>
                        {
                            new SalesTrackingCategory
                            {
                                TrackingCategoryName = "<string>",
                                TrackingOptionName = "<string>",
                            },
                            new SalesTrackingCategory
                            {
                                TrackingCategoryName = "<string>",
                                TrackingOptionName = "<string>",
                            },
                        },
                        PurchasesTrackingCategories = new List<PurchasesTrackingCategory>
                        {
                            new PurchasesTrackingCategory
                            {
                                TrackingCategoryName = "<string>",
                                TrackingOptionName = "<string>",
                            },
                            new PurchasesTrackingCategory
                            {
                                TrackingCategoryName = "<string>",
                                TrackingOptionName = "<string>",
                            },
                        },
                        TrackingCategoryName = "<string>",
                        TrackingCategoryOption = "<string>",
                        PaymentTerms = new PaymentTerms
                        {
                            Bills = new Bills
                            {
                                Day = new Day
                                {
                                    MValue = "<Error: Too many levels of nesting to fake this schema>",
                                },
                                Type = new Xero.Standard.Models.Type
                                {
                                    MValue = "<Error: Too many levels of nesting to fake this schema>",
                                },
                            },
                            Sales = new Sales
                            {
                                Day = new Day
                                {
                                    MValue = "<Error: Too many levels of nesting to fake this schema>",
                                },
                                Type = new Xero.Standard.Models.Type
                                {
                                    MValue = "<Error: Too many levels of nesting to fake this schema>",
                                },
                            },
                        },
                        ContactGroups = new List<ContactGroup>
                        {
                            new ContactGroup
                            {
                                Name = "<string>",
                                Status = "<string>",
                                ContactGroupID = "<uuid>",
                                Contacts = new List<Contact>
                                {
                                    new Contact
                                    {
                                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                                    },
                                    new Contact
                                    {
                                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                                    },
                                },
                            },
                            new ContactGroup
                            {
                                Name = "<string>",
                                Status = "<string>",
                                ContactGroupID = "<uuid>",
                                Contacts = new List<Contact>
                                {
                                    new Contact
                                    {
                                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                                    },
                                    new Contact
                                    {
                                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                                    },
                                },
                            },
                        },
                        BrandingTheme = new BrandingTheme
                        {
                            BrandingThemeID = "<uuid>",
                            Name = "<string>",
                            LogoUrl = "<string>",
                            Type = "<string>",
                            SortOrder = "<integer>",
                        },
                        BatchPayments = new BatchPayments
                        {
                            BankAccountNumber = "<string>",
                            BankAccountName = "<string>",
                            Details = "<string>",
                            Code = "<string>",
                            Reference = "<string>",
                        },
                        Balances = new Balances
                        {
                            AccountsReceivable = new AccountsReceivable
                            {
                                Outstanding = new Outstanding
                                {
                                    MValue = "<Error: Too many levels of nesting to fake this schema>",
                                },
                                Overdue = new Overdue
                                {
                                    MValue = "<Error: Too many levels of nesting to fake this schema>",
                                },
                            },
                            AccountsPayable = new AccountsPayable
                            {
                                Outstanding = new Outstanding
                                {
                                    MValue = "<Error: Too many levels of nesting to fake this schema>",
                                },
                                Overdue = new Overdue
                                {
                                    MValue = "<Error: Too many levels of nesting to fake this schema>",
                                },
                            },
                        },
                        Attachments = new List<Attachment3>
                        {
                            new Attachment3
                            {
                                AttachmentID = "<uuid>",
                                FileName = "<string>",
                                Url = "<string>",
                                MimeType = "<string>",
                                ContentLength = "<integer>",
                                IncludeOnline = "<boolean>",
                            },
                            new Attachment3
                            {
                                AttachmentID = "<uuid>",
                                FileName = "<string>",
                                Url = "<string>",
                                MimeType = "<string>",
                                ContentLength = "<integer>",
                                IncludeOnline = "<boolean>",
                            },
                        },
                        HasAttachments = "false",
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
                        HasValidationErrors = "false",
                        StatusAttributeString = "<string>",
                    },
                    LineItems = new List<LineItem4>
                    {
                        new LineItem4
                        {
                            LineItemID = "<uuid>",
                            Description = "<string>",
                            Quantity = "<double>",
                            UnitAmount = "<double>",
                            ItemCode = "<string>",
                            AccountCode = "<string>",
                            TaxType = "<string>",
                            TaxAmount = "<double>",
                            LineAmount = "<double>",
                            Tracking = new List<Tracking>
                            {
                                new Tracking
                                {
                                    TrackingCategoryID = new TrackingCategoryID
                                    {
                                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                                    },
                                    TrackingOptionID = new TrackingOptionID
                                    {
                                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                                    },
                                    Name = new Name
                                    {
                                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                                    },
                                    Option = new Option
                                    {
                                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                                    },
                                },
                                new Tracking
                                {
                                    TrackingCategoryID = new TrackingCategoryID
                                    {
                                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                                    },
                                    TrackingOptionID = new TrackingOptionID
                                    {
                                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                                    },
                                    Name = new Name
                                    {
                                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                                    },
                                    Option = new Option
                                    {
                                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                                    },
                                },
                            },
                            DiscountRate = "<double>",
                            DiscountAmount = "<double>",
                            RepeatingInvoiceID = "<uuid>",
                        },
                        new LineItem4
                        {
                            LineItemID = "<uuid>",
                            Description = "<string>",
                            Quantity = "<double>",
                            UnitAmount = "<double>",
                            ItemCode = "<string>",
                            AccountCode = "<string>",
                            TaxType = "<string>",
                            TaxAmount = "<double>",
                            LineAmount = "<double>",
                            Tracking = new List<Tracking>
                            {
                                new Tracking
                                {
                                    TrackingCategoryID = new TrackingCategoryID
                                    {
                                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                                    },
                                    TrackingOptionID = new TrackingOptionID
                                    {
                                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                                    },
                                    Name = new Name
                                    {
                                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                                    },
                                    Option = new Option
                                    {
                                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                                    },
                                },
                                new Tracking
                                {
                                    TrackingCategoryID = new TrackingCategoryID
                                    {
                                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                                    },
                                    TrackingOptionID = new TrackingOptionID
                                    {
                                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                                    },
                                    Name = new Name
                                    {
                                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                                    },
                                    Option = new Option
                                    {
                                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                                    },
                                },
                            },
                            DiscountRate = "<double>",
                            DiscountAmount = "<double>",
                            RepeatingInvoiceID = "<uuid>",
                        },
                    },
                    User = new User
                    {
                        UserID = "<uuid>",
                        EmailAddress = "<string>",
                        FirstName = "<string>",
                        LastName = "<string>",
                        IsSubscriber = "<boolean>",
                        OrganisationRole = "<string>",
                    },
                    Reference = "<string>",
                    LineAmountTypes = "<string>",
                    SubTotal = "<double>",
                    TotalTax = "<double>",
                    Total = "<double>",
                    ReceiptID = "<uuid>",
                    Status = "<string>",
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
                    Warnings = new List<Warning3>
                    {
                        new Warning3
                        {
                            Message = "<string>",
                        },
                        new Warning3
                        {
                            Message = "<string>",
                        },
                    },
                    Attachments = new List<Attachment3>
                    {
                        new Attachment3
                        {
                            AttachmentID = "<uuid>",
                            FileName = "<string>",
                            Url = "<string>",
                            MimeType = "<string>",
                            ContentLength = "<integer>",
                            IncludeOnline = "<boolean>",
                        },
                        new Attachment3
                        {
                            AttachmentID = "<uuid>",
                            FileName = "<string>",
                            Url = "<string>",
                            MimeType = "<string>",
                            ContentLength = "<integer>",
                            IncludeOnline = "<boolean>",
                        },
                    },
                },
                new Receipt
                {
                    Date = "<string>",
                    Contact = new Contact4
                    {
                        ContactID = "<uuid>",
                        ContactNumber = "<string>",
                        AccountNumber = "<string>",
                        ContactStatus = "<string>",
                        Name = "<string>",
                        FirstName = "<string>",
                        LastName = "<string>",
                        EmailAddress = "<string>",
                        SkypeUserName = "<string>",
                        ContactPersons = new List<ContactPerson>
                        {
                            new ContactPerson
                            {
                                FirstName = "<string>",
                                LastName = "<string>",
                                EmailAddress = "<string>",
                                IncludeInEmails = "<boolean>",
                            },
                            new ContactPerson
                            {
                                FirstName = "<string>",
                                LastName = "<string>",
                                EmailAddress = "<string>",
                                IncludeInEmails = "<boolean>",
                            },
                        },
                        BankAccountDetails = "<string>",
                        TaxNumber = "<string>",
                        AccountsReceivableTaxType = "<string>",
                        AccountsPayableTaxType = "<string>",
                        Addresses = new List<Address>
                        {
                            new Address
                            {
                                AddressType = "<string>",
                                AddressLine1 = "<string>",
                                AddressLine2 = "<string>",
                                AddressLine3 = "<string>",
                                AddressLine4 = "<string>",
                                City = "<string>",
                                Region = "<string>",
                                PostalCode = "<string>",
                                Country = "<string>",
                                AttentionTo = "<string>",
                            },
                            new Address
                            {
                                AddressType = "<string>",
                                AddressLine1 = "<string>",
                                AddressLine2 = "<string>",
                                AddressLine3 = "<string>",
                                AddressLine4 = "<string>",
                                City = "<string>",
                                Region = "<string>",
                                PostalCode = "<string>",
                                Country = "<string>",
                                AttentionTo = "<string>",
                            },
                        },
                        Phones = new List<Phone>
                        {
                            new Phone
                            {
                                PhoneType = "<string>",
                                PhoneNumber = "<string>",
                                PhoneAreaCode = "<string>",
                                PhoneCountryCode = "<string>",
                            },
                            new Phone
                            {
                                PhoneType = "<string>",
                                PhoneNumber = "<string>",
                                PhoneAreaCode = "<string>",
                                PhoneCountryCode = "<string>",
                            },
                        },
                        IsSupplier = "<boolean>",
                        IsCustomer = "<boolean>",
                        DefaultCurrency = "<string>",
                        XeroNetworkKey = "<string>",
                        SalesDefaultAccountCode = "<string>",
                        PurchasesDefaultAccountCode = "<string>",
                        SalesTrackingCategories = new List<SalesTrackingCategory>
                        {
                            new SalesTrackingCategory
                            {
                                TrackingCategoryName = "<string>",
                                TrackingOptionName = "<string>",
                            },
                            new SalesTrackingCategory
                            {
                                TrackingCategoryName = "<string>",
                                TrackingOptionName = "<string>",
                            },
                        },
                        PurchasesTrackingCategories = new List<PurchasesTrackingCategory>
                        {
                            new PurchasesTrackingCategory
                            {
                                TrackingCategoryName = "<string>",
                                TrackingOptionName = "<string>",
                            },
                            new PurchasesTrackingCategory
                            {
                                TrackingCategoryName = "<string>",
                                TrackingOptionName = "<string>",
                            },
                        },
                        TrackingCategoryName = "<string>",
                        TrackingCategoryOption = "<string>",
                        PaymentTerms = new PaymentTerms
                        {
                            Bills = new Bills
                            {
                                Day = new Day
                                {
                                    MValue = "<Error: Too many levels of nesting to fake this schema>",
                                },
                                Type = new Xero.Standard.Models.Type
                                {
                                    MValue = "<Error: Too many levels of nesting to fake this schema>",
                                },
                            },
                            Sales = new Sales
                            {
                                Day = new Day
                                {
                                    MValue = "<Error: Too many levels of nesting to fake this schema>",
                                },
                                Type = new Xero.Standard.Models.Type
                                {
                                    MValue = "<Error: Too many levels of nesting to fake this schema>",
                                },
                            },
                        },
                        ContactGroups = new List<ContactGroup>
                        {
                            new ContactGroup
                            {
                                Name = "<string>",
                                Status = "<string>",
                                ContactGroupID = "<uuid>",
                                Contacts = new List<Contact>
                                {
                                    new Contact
                                    {
                                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                                    },
                                    new Contact
                                    {
                                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                                    },
                                },
                            },
                            new ContactGroup
                            {
                                Name = "<string>",
                                Status = "<string>",
                                ContactGroupID = "<uuid>",
                                Contacts = new List<Contact>
                                {
                                    new Contact
                                    {
                                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                                    },
                                    new Contact
                                    {
                                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                                    },
                                },
                            },
                        },
                        BrandingTheme = new BrandingTheme
                        {
                            BrandingThemeID = "<uuid>",
                            Name = "<string>",
                            LogoUrl = "<string>",
                            Type = "<string>",
                            SortOrder = "<integer>",
                        },
                        BatchPayments = new BatchPayments
                        {
                            BankAccountNumber = "<string>",
                            BankAccountName = "<string>",
                            Details = "<string>",
                            Code = "<string>",
                            Reference = "<string>",
                        },
                        Balances = new Balances
                        {
                            AccountsReceivable = new AccountsReceivable
                            {
                                Outstanding = new Outstanding
                                {
                                    MValue = "<Error: Too many levels of nesting to fake this schema>",
                                },
                                Overdue = new Overdue
                                {
                                    MValue = "<Error: Too many levels of nesting to fake this schema>",
                                },
                            },
                            AccountsPayable = new AccountsPayable
                            {
                                Outstanding = new Outstanding
                                {
                                    MValue = "<Error: Too many levels of nesting to fake this schema>",
                                },
                                Overdue = new Overdue
                                {
                                    MValue = "<Error: Too many levels of nesting to fake this schema>",
                                },
                            },
                        },
                        Attachments = new List<Attachment3>
                        {
                            new Attachment3
                            {
                                AttachmentID = "<uuid>",
                                FileName = "<string>",
                                Url = "<string>",
                                MimeType = "<string>",
                                ContentLength = "<integer>",
                                IncludeOnline = "<boolean>",
                            },
                            new Attachment3
                            {
                                AttachmentID = "<uuid>",
                                FileName = "<string>",
                                Url = "<string>",
                                MimeType = "<string>",
                                ContentLength = "<integer>",
                                IncludeOnline = "<boolean>",
                            },
                        },
                        HasAttachments = "false",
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
                        HasValidationErrors = "false",
                        StatusAttributeString = "<string>",
                    },
                    LineItems = new List<LineItem4>
                    {
                        new LineItem4
                        {
                            LineItemID = "<uuid>",
                            Description = "<string>",
                            Quantity = "<double>",
                            UnitAmount = "<double>",
                            ItemCode = "<string>",
                            AccountCode = "<string>",
                            TaxType = "<string>",
                            TaxAmount = "<double>",
                            LineAmount = "<double>",
                            Tracking = new List<Tracking>
                            {
                                new Tracking
                                {
                                    TrackingCategoryID = new TrackingCategoryID
                                    {
                                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                                    },
                                    TrackingOptionID = new TrackingOptionID
                                    {
                                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                                    },
                                    Name = new Name
                                    {
                                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                                    },
                                    Option = new Option
                                    {
                                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                                    },
                                },
                                new Tracking
                                {
                                    TrackingCategoryID = new TrackingCategoryID
                                    {
                                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                                    },
                                    TrackingOptionID = new TrackingOptionID
                                    {
                                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                                    },
                                    Name = new Name
                                    {
                                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                                    },
                                    Option = new Option
                                    {
                                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                                    },
                                },
                            },
                            DiscountRate = "<double>",
                            DiscountAmount = "<double>",
                            RepeatingInvoiceID = "<uuid>",
                        },
                        new LineItem4
                        {
                            LineItemID = "<uuid>",
                            Description = "<string>",
                            Quantity = "<double>",
                            UnitAmount = "<double>",
                            ItemCode = "<string>",
                            AccountCode = "<string>",
                            TaxType = "<string>",
                            TaxAmount = "<double>",
                            LineAmount = "<double>",
                            Tracking = new List<Tracking>
                            {
                                new Tracking
                                {
                                    TrackingCategoryID = new TrackingCategoryID
                                    {
                                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                                    },
                                    TrackingOptionID = new TrackingOptionID
                                    {
                                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                                    },
                                    Name = new Name
                                    {
                                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                                    },
                                    Option = new Option
                                    {
                                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                                    },
                                },
                                new Tracking
                                {
                                    TrackingCategoryID = new TrackingCategoryID
                                    {
                                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                                    },
                                    TrackingOptionID = new TrackingOptionID
                                    {
                                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                                    },
                                    Name = new Name
                                    {
                                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                                    },
                                    Option = new Option
                                    {
                                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                                    },
                                },
                            },
                            DiscountRate = "<double>",
                            DiscountAmount = "<double>",
                            RepeatingInvoiceID = "<uuid>",
                        },
                    },
                    User = new User
                    {
                        UserID = "<uuid>",
                        EmailAddress = "<string>",
                        FirstName = "<string>",
                        LastName = "<string>",
                        IsSubscriber = "<boolean>",
                        OrganisationRole = "<string>",
                    },
                    Reference = "<string>",
                    LineAmountTypes = "<string>",
                    SubTotal = "<double>",
                    TotalTax = "<double>",
                    Total = "<double>",
                    ReceiptID = "<uuid>",
                    Status = "<string>",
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
                    Warnings = new List<Warning3>
                    {
                        new Warning3
                        {
                            Message = "<string>",
                        },
                        new Warning3
                        {
                            Message = "<string>",
                        },
                    },
                    Attachments = new List<Attachment3>
                    {
                        new Attachment3
                        {
                            AttachmentID = "<uuid>",
                            FileName = "<string>",
                            Url = "<string>",
                            MimeType = "<string>",
                            ContentLength = "<integer>",
                            IncludeOnline = "<boolean>",
                        },
                        new Attachment3
                        {
                            AttachmentID = "<uuid>",
                            FileName = "<string>",
                            Url = "<string>",
                            MimeType = "<string>",
                            ContentLength = "<integer>",
                            IncludeOnline = "<boolean>",
                        },
                    },
                },
            },
            ReceiptID = "<uuid>",
        },
        new ExpenseClaim
        {
            ExpenseClaimID = "<uuid>",
            Status = "<string>",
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
            User = new User
            {
                UserID = "<uuid>",
                EmailAddress = "<string>",
                FirstName = "<string>",
                LastName = "<string>",
                IsSubscriber = "<boolean>",
                OrganisationRole = "<string>",
            },
            Receipts = new List<Receipt>
            {
                new Receipt
                {
                    Date = "<string>",
                    Contact = new Contact4
                    {
                        ContactID = "<uuid>",
                        ContactNumber = "<string>",
                        AccountNumber = "<string>",
                        ContactStatus = "<string>",
                        Name = "<string>",
                        FirstName = "<string>",
                        LastName = "<string>",
                        EmailAddress = "<string>",
                        SkypeUserName = "<string>",
                        ContactPersons = new List<ContactPerson>
                        {
                            new ContactPerson
                            {
                                FirstName = "<string>",
                                LastName = "<string>",
                                EmailAddress = "<string>",
                                IncludeInEmails = "<boolean>",
                            },
                            new ContactPerson
                            {
                                FirstName = "<string>",
                                LastName = "<string>",
                                EmailAddress = "<string>",
                                IncludeInEmails = "<boolean>",
                            },
                        },
                        BankAccountDetails = "<string>",
                        TaxNumber = "<string>",
                        AccountsReceivableTaxType = "<string>",
                        AccountsPayableTaxType = "<string>",
                        Addresses = new List<Address>
                        {
                            new Address
                            {
                                AddressType = "<string>",
                                AddressLine1 = "<string>",
                                AddressLine2 = "<string>",
                                AddressLine3 = "<string>",
                                AddressLine4 = "<string>",
                                City = "<string>",
                                Region = "<string>",
                                PostalCode = "<string>",
                                Country = "<string>",
                                AttentionTo = "<string>",
                            },
                            new Address
                            {
                                AddressType = "<string>",
                                AddressLine1 = "<string>",
                                AddressLine2 = "<string>",
                                AddressLine3 = "<string>",
                                AddressLine4 = "<string>",
                                City = "<string>",
                                Region = "<string>",
                                PostalCode = "<string>",
                                Country = "<string>",
                                AttentionTo = "<string>",
                            },
                        },
                        Phones = new List<Phone>
                        {
                            new Phone
                            {
                                PhoneType = "<string>",
                                PhoneNumber = "<string>",
                                PhoneAreaCode = "<string>",
                                PhoneCountryCode = "<string>",
                            },
                            new Phone
                            {
                                PhoneType = "<string>",
                                PhoneNumber = "<string>",
                                PhoneAreaCode = "<string>",
                                PhoneCountryCode = "<string>",
                            },
                        },
                        IsSupplier = "<boolean>",
                        IsCustomer = "<boolean>",
                        DefaultCurrency = "<string>",
                        XeroNetworkKey = "<string>",
                        SalesDefaultAccountCode = "<string>",
                        PurchasesDefaultAccountCode = "<string>",
                        SalesTrackingCategories = new List<SalesTrackingCategory>
                        {
                            new SalesTrackingCategory
                            {
                                TrackingCategoryName = "<string>",
                                TrackingOptionName = "<string>",
                            },
                            new SalesTrackingCategory
                            {
                                TrackingCategoryName = "<string>",
                                TrackingOptionName = "<string>",
                            },
                        },
                        PurchasesTrackingCategories = new List<PurchasesTrackingCategory>
                        {
                            new PurchasesTrackingCategory
                            {
                                TrackingCategoryName = "<string>",
                                TrackingOptionName = "<string>",
                            },
                            new PurchasesTrackingCategory
                            {
                                TrackingCategoryName = "<string>",
                                TrackingOptionName = "<string>",
                            },
                        },
                        TrackingCategoryName = "<string>",
                        TrackingCategoryOption = "<string>",
                        PaymentTerms = new PaymentTerms
                        {
                            Bills = new Bills
                            {
                                Day = new Day
                                {
                                    MValue = "<Error: Too many levels of nesting to fake this schema>",
                                },
                                Type = new Xero.Standard.Models.Type
                                {
                                    MValue = "<Error: Too many levels of nesting to fake this schema>",
                                },
                            },
                            Sales = new Sales
                            {
                                Day = new Day
                                {
                                    MValue = "<Error: Too many levels of nesting to fake this schema>",
                                },
                                Type = new Xero.Standard.Models.Type
                                {
                                    MValue = "<Error: Too many levels of nesting to fake this schema>",
                                },
                            },
                        },
                        ContactGroups = new List<ContactGroup>
                        {
                            new ContactGroup
                            {
                                Name = "<string>",
                                Status = "<string>",
                                ContactGroupID = "<uuid>",
                                Contacts = new List<Contact>
                                {
                                    new Contact
                                    {
                                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                                    },
                                    new Contact
                                    {
                                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                                    },
                                },
                            },
                            new ContactGroup
                            {
                                Name = "<string>",
                                Status = "<string>",
                                ContactGroupID = "<uuid>",
                                Contacts = new List<Contact>
                                {
                                    new Contact
                                    {
                                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                                    },
                                    new Contact
                                    {
                                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                                    },
                                },
                            },
                        },
                        BrandingTheme = new BrandingTheme
                        {
                            BrandingThemeID = "<uuid>",
                            Name = "<string>",
                            LogoUrl = "<string>",
                            Type = "<string>",
                            SortOrder = "<integer>",
                        },
                        BatchPayments = new BatchPayments
                        {
                            BankAccountNumber = "<string>",
                            BankAccountName = "<string>",
                            Details = "<string>",
                            Code = "<string>",
                            Reference = "<string>",
                        },
                        Balances = new Balances
                        {
                            AccountsReceivable = new AccountsReceivable
                            {
                                Outstanding = new Outstanding
                                {
                                    MValue = "<Error: Too many levels of nesting to fake this schema>",
                                },
                                Overdue = new Overdue
                                {
                                    MValue = "<Error: Too many levels of nesting to fake this schema>",
                                },
                            },
                            AccountsPayable = new AccountsPayable
                            {
                                Outstanding = new Outstanding
                                {
                                    MValue = "<Error: Too many levels of nesting to fake this schema>",
                                },
                                Overdue = new Overdue
                                {
                                    MValue = "<Error: Too many levels of nesting to fake this schema>",
                                },
                            },
                        },
                        Attachments = new List<Attachment3>
                        {
                            new Attachment3
                            {
                                AttachmentID = "<uuid>",
                                FileName = "<string>",
                                Url = "<string>",
                                MimeType = "<string>",
                                ContentLength = "<integer>",
                                IncludeOnline = "<boolean>",
                            },
                            new Attachment3
                            {
                                AttachmentID = "<uuid>",
                                FileName = "<string>",
                                Url = "<string>",
                                MimeType = "<string>",
                                ContentLength = "<integer>",
                                IncludeOnline = "<boolean>",
                            },
                        },
                        HasAttachments = "false",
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
                        HasValidationErrors = "false",
                        StatusAttributeString = "<string>",
                    },
                    LineItems = new List<LineItem4>
                    {
                        new LineItem4
                        {
                            LineItemID = "<uuid>",
                            Description = "<string>",
                            Quantity = "<double>",
                            UnitAmount = "<double>",
                            ItemCode = "<string>",
                            AccountCode = "<string>",
                            TaxType = "<string>",
                            TaxAmount = "<double>",
                            LineAmount = "<double>",
                            Tracking = new List<Tracking>
                            {
                                new Tracking
                                {
                                    TrackingCategoryID = new TrackingCategoryID
                                    {
                                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                                    },
                                    TrackingOptionID = new TrackingOptionID
                                    {
                                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                                    },
                                    Name = new Name
                                    {
                                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                                    },
                                    Option = new Option
                                    {
                                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                                    },
                                },
                                new Tracking
                                {
                                    TrackingCategoryID = new TrackingCategoryID
                                    {
                                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                                    },
                                    TrackingOptionID = new TrackingOptionID
                                    {
                                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                                    },
                                    Name = new Name
                                    {
                                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                                    },
                                    Option = new Option
                                    {
                                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                                    },
                                },
                            },
                            DiscountRate = "<double>",
                            DiscountAmount = "<double>",
                            RepeatingInvoiceID = "<uuid>",
                        },
                        new LineItem4
                        {
                            LineItemID = "<uuid>",
                            Description = "<string>",
                            Quantity = "<double>",
                            UnitAmount = "<double>",
                            ItemCode = "<string>",
                            AccountCode = "<string>",
                            TaxType = "<string>",
                            TaxAmount = "<double>",
                            LineAmount = "<double>",
                            Tracking = new List<Tracking>
                            {
                                new Tracking
                                {
                                    TrackingCategoryID = new TrackingCategoryID
                                    {
                                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                                    },
                                    TrackingOptionID = new TrackingOptionID
                                    {
                                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                                    },
                                    Name = new Name
                                    {
                                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                                    },
                                    Option = new Option
                                    {
                                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                                    },
                                },
                                new Tracking
                                {
                                    TrackingCategoryID = new TrackingCategoryID
                                    {
                                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                                    },
                                    TrackingOptionID = new TrackingOptionID
                                    {
                                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                                    },
                                    Name = new Name
                                    {
                                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                                    },
                                    Option = new Option
                                    {
                                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                                    },
                                },
                            },
                            DiscountRate = "<double>",
                            DiscountAmount = "<double>",
                            RepeatingInvoiceID = "<uuid>",
                        },
                    },
                    User = new User
                    {
                        UserID = "<uuid>",
                        EmailAddress = "<string>",
                        FirstName = "<string>",
                        LastName = "<string>",
                        IsSubscriber = "<boolean>",
                        OrganisationRole = "<string>",
                    },
                    Reference = "<string>",
                    LineAmountTypes = "<string>",
                    SubTotal = "<double>",
                    TotalTax = "<double>",
                    Total = "<double>",
                    ReceiptID = "<uuid>",
                    Status = "<string>",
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
                    Warnings = new List<Warning3>
                    {
                        new Warning3
                        {
                            Message = "<string>",
                        },
                        new Warning3
                        {
                            Message = "<string>",
                        },
                    },
                    Attachments = new List<Attachment3>
                    {
                        new Attachment3
                        {
                            AttachmentID = "<uuid>",
                            FileName = "<string>",
                            Url = "<string>",
                            MimeType = "<string>",
                            ContentLength = "<integer>",
                            IncludeOnline = "<boolean>",
                        },
                        new Attachment3
                        {
                            AttachmentID = "<uuid>",
                            FileName = "<string>",
                            Url = "<string>",
                            MimeType = "<string>",
                            ContentLength = "<integer>",
                            IncludeOnline = "<boolean>",
                        },
                    },
                },
                new Receipt
                {
                    Date = "<string>",
                    Contact = new Contact4
                    {
                        ContactID = "<uuid>",
                        ContactNumber = "<string>",
                        AccountNumber = "<string>",
                        ContactStatus = "<string>",
                        Name = "<string>",
                        FirstName = "<string>",
                        LastName = "<string>",
                        EmailAddress = "<string>",
                        SkypeUserName = "<string>",
                        ContactPersons = new List<ContactPerson>
                        {
                            new ContactPerson
                            {
                                FirstName = "<string>",
                                LastName = "<string>",
                                EmailAddress = "<string>",
                                IncludeInEmails = "<boolean>",
                            },
                            new ContactPerson
                            {
                                FirstName = "<string>",
                                LastName = "<string>",
                                EmailAddress = "<string>",
                                IncludeInEmails = "<boolean>",
                            },
                        },
                        BankAccountDetails = "<string>",
                        TaxNumber = "<string>",
                        AccountsReceivableTaxType = "<string>",
                        AccountsPayableTaxType = "<string>",
                        Addresses = new List<Address>
                        {
                            new Address
                            {
                                AddressType = "<string>",
                                AddressLine1 = "<string>",
                                AddressLine2 = "<string>",
                                AddressLine3 = "<string>",
                                AddressLine4 = "<string>",
                                City = "<string>",
                                Region = "<string>",
                                PostalCode = "<string>",
                                Country = "<string>",
                                AttentionTo = "<string>",
                            },
                            new Address
                            {
                                AddressType = "<string>",
                                AddressLine1 = "<string>",
                                AddressLine2 = "<string>",
                                AddressLine3 = "<string>",
                                AddressLine4 = "<string>",
                                City = "<string>",
                                Region = "<string>",
                                PostalCode = "<string>",
                                Country = "<string>",
                                AttentionTo = "<string>",
                            },
                        },
                        Phones = new List<Phone>
                        {
                            new Phone
                            {
                                PhoneType = "<string>",
                                PhoneNumber = "<string>",
                                PhoneAreaCode = "<string>",
                                PhoneCountryCode = "<string>",
                            },
                            new Phone
                            {
                                PhoneType = "<string>",
                                PhoneNumber = "<string>",
                                PhoneAreaCode = "<string>",
                                PhoneCountryCode = "<string>",
                            },
                        },
                        IsSupplier = "<boolean>",
                        IsCustomer = "<boolean>",
                        DefaultCurrency = "<string>",
                        XeroNetworkKey = "<string>",
                        SalesDefaultAccountCode = "<string>",
                        PurchasesDefaultAccountCode = "<string>",
                        SalesTrackingCategories = new List<SalesTrackingCategory>
                        {
                            new SalesTrackingCategory
                            {
                                TrackingCategoryName = "<string>",
                                TrackingOptionName = "<string>",
                            },
                            new SalesTrackingCategory
                            {
                                TrackingCategoryName = "<string>",
                                TrackingOptionName = "<string>",
                            },
                        },
                        PurchasesTrackingCategories = new List<PurchasesTrackingCategory>
                        {
                            new PurchasesTrackingCategory
                            {
                                TrackingCategoryName = "<string>",
                                TrackingOptionName = "<string>",
                            },
                            new PurchasesTrackingCategory
                            {
                                TrackingCategoryName = "<string>",
                                TrackingOptionName = "<string>",
                            },
                        },
                        TrackingCategoryName = "<string>",
                        TrackingCategoryOption = "<string>",
                        PaymentTerms = new PaymentTerms
                        {
                            Bills = new Bills
                            {
                                Day = new Day
                                {
                                    MValue = "<Error: Too many levels of nesting to fake this schema>",
                                },
                                Type = new Xero.Standard.Models.Type
                                {
                                    MValue = "<Error: Too many levels of nesting to fake this schema>",
                                },
                            },
                            Sales = new Sales
                            {
                                Day = new Day
                                {
                                    MValue = "<Error: Too many levels of nesting to fake this schema>",
                                },
                                Type = new Xero.Standard.Models.Type
                                {
                                    MValue = "<Error: Too many levels of nesting to fake this schema>",
                                },
                            },
                        },
                        ContactGroups = new List<ContactGroup>
                        {
                            new ContactGroup
                            {
                                Name = "<string>",
                                Status = "<string>",
                                ContactGroupID = "<uuid>",
                                Contacts = new List<Contact>
                                {
                                    new Contact
                                    {
                                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                                    },
                                    new Contact
                                    {
                                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                                    },
                                },
                            },
                            new ContactGroup
                            {
                                Name = "<string>",
                                Status = "<string>",
                                ContactGroupID = "<uuid>",
                                Contacts = new List<Contact>
                                {
                                    new Contact
                                    {
                                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                                    },
                                    new Contact
                                    {
                                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                                    },
                                },
                            },
                        },
                        BrandingTheme = new BrandingTheme
                        {
                            BrandingThemeID = "<uuid>",
                            Name = "<string>",
                            LogoUrl = "<string>",
                            Type = "<string>",
                            SortOrder = "<integer>",
                        },
                        BatchPayments = new BatchPayments
                        {
                            BankAccountNumber = "<string>",
                            BankAccountName = "<string>",
                            Details = "<string>",
                            Code = "<string>",
                            Reference = "<string>",
                        },
                        Balances = new Balances
                        {
                            AccountsReceivable = new AccountsReceivable
                            {
                                Outstanding = new Outstanding
                                {
                                    MValue = "<Error: Too many levels of nesting to fake this schema>",
                                },
                                Overdue = new Overdue
                                {
                                    MValue = "<Error: Too many levels of nesting to fake this schema>",
                                },
                            },
                            AccountsPayable = new AccountsPayable
                            {
                                Outstanding = new Outstanding
                                {
                                    MValue = "<Error: Too many levels of nesting to fake this schema>",
                                },
                                Overdue = new Overdue
                                {
                                    MValue = "<Error: Too many levels of nesting to fake this schema>",
                                },
                            },
                        },
                        Attachments = new List<Attachment3>
                        {
                            new Attachment3
                            {
                                AttachmentID = "<uuid>",
                                FileName = "<string>",
                                Url = "<string>",
                                MimeType = "<string>",
                                ContentLength = "<integer>",
                                IncludeOnline = "<boolean>",
                            },
                            new Attachment3
                            {
                                AttachmentID = "<uuid>",
                                FileName = "<string>",
                                Url = "<string>",
                                MimeType = "<string>",
                                ContentLength = "<integer>",
                                IncludeOnline = "<boolean>",
                            },
                        },
                        HasAttachments = "false",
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
                        HasValidationErrors = "false",
                        StatusAttributeString = "<string>",
                    },
                    LineItems = new List<LineItem4>
                    {
                        new LineItem4
                        {
                            LineItemID = "<uuid>",
                            Description = "<string>",
                            Quantity = "<double>",
                            UnitAmount = "<double>",
                            ItemCode = "<string>",
                            AccountCode = "<string>",
                            TaxType = "<string>",
                            TaxAmount = "<double>",
                            LineAmount = "<double>",
                            Tracking = new List<Tracking>
                            {
                                new Tracking
                                {
                                    TrackingCategoryID = new TrackingCategoryID
                                    {
                                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                                    },
                                    TrackingOptionID = new TrackingOptionID
                                    {
                                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                                    },
                                    Name = new Name
                                    {
                                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                                    },
                                    Option = new Option
                                    {
                                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                                    },
                                },
                                new Tracking
                                {
                                    TrackingCategoryID = new TrackingCategoryID
                                    {
                                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                                    },
                                    TrackingOptionID = new TrackingOptionID
                                    {
                                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                                    },
                                    Name = new Name
                                    {
                                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                                    },
                                    Option = new Option
                                    {
                                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                                    },
                                },
                            },
                            DiscountRate = "<double>",
                            DiscountAmount = "<double>",
                            RepeatingInvoiceID = "<uuid>",
                        },
                        new LineItem4
                        {
                            LineItemID = "<uuid>",
                            Description = "<string>",
                            Quantity = "<double>",
                            UnitAmount = "<double>",
                            ItemCode = "<string>",
                            AccountCode = "<string>",
                            TaxType = "<string>",
                            TaxAmount = "<double>",
                            LineAmount = "<double>",
                            Tracking = new List<Tracking>
                            {
                                new Tracking
                                {
                                    TrackingCategoryID = new TrackingCategoryID
                                    {
                                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                                    },
                                    TrackingOptionID = new TrackingOptionID
                                    {
                                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                                    },
                                    Name = new Name
                                    {
                                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                                    },
                                    Option = new Option
                                    {
                                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                                    },
                                },
                                new Tracking
                                {
                                    TrackingCategoryID = new TrackingCategoryID
                                    {
                                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                                    },
                                    TrackingOptionID = new TrackingOptionID
                                    {
                                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                                    },
                                    Name = new Name
                                    {
                                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                                    },
                                    Option = new Option
                                    {
                                        MValue = "<Error: Too many levels of nesting to fake this schema>",
                                    },
                                },
                            },
                            DiscountRate = "<double>",
                            DiscountAmount = "<double>",
                            RepeatingInvoiceID = "<uuid>",
                        },
                    },
                    User = new User
                    {
                        UserID = "<uuid>",
                        EmailAddress = "<string>",
                        FirstName = "<string>",
                        LastName = "<string>",
                        IsSubscriber = "<boolean>",
                        OrganisationRole = "<string>",
                    },
                    Reference = "<string>",
                    LineAmountTypes = "<string>",
                    SubTotal = "<double>",
                    TotalTax = "<double>",
                    Total = "<double>",
                    ReceiptID = "<uuid>",
                    Status = "<string>",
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
                    Warnings = new List<Warning3>
                    {
                        new Warning3
                        {
                            Message = "<string>",
                        },
                        new Warning3
                        {
                            Message = "<string>",
                        },
                    },
                    Attachments = new List<Attachment3>
                    {
                        new Attachment3
                        {
                            AttachmentID = "<uuid>",
                            FileName = "<string>",
                            Url = "<string>",
                            MimeType = "<string>",
                            ContentLength = "<integer>",
                            IncludeOnline = "<boolean>",
                        },
                        new Attachment3
                        {
                            AttachmentID = "<uuid>",
                            FileName = "<string>",
                            Url = "<string>",
                            MimeType = "<string>",
                            ContentLength = "<integer>",
                            IncludeOnline = "<boolean>",
                        },
                    },
                },
            },
            ReceiptID = "<uuid>",
        },
    },
};

try
{
    string result = await expenseClaimIDController.AllowsYouToUpdateSpecifiedExpenseClaimsAsync(
        expenseClaimID,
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
"\"{ \\\"Id\\\": \\\"8ee87f9c-058b-4f1b-b5b2-29569bf055d7\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1552325851907)\\\\/\\\", \\\"ExpenseClaims\\\": [ { \\\"ExpenseClaimID\\\": \\\"646b15ab-b874-4e13-82ae-f4385b2ac4b6\\\", \\\"Status\\\": \\\"AUTHORISED\\\", \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1552325851767+0000)\\\\/\\\", \\\"User\\\": { \\\"UserID\\\": \\\"d1164823-0ac1-41ad-987b-b4e30fe0b273\\\", \\\"EmailAddress\\\": \\\"api@xero.com\\\", \\\"FirstName\\\": \\\"API \\\", \\\"LastName\\\": \\\"Team\\\", \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1511957179217+0000)\\\\/\\\", \\\"IsSubscriber\\\": true, \\\"OrganisationRole\\\": \\\"FINANCIALADVISER\\\" }, \\\"Receipts\\\": [ { \\\"ReceiptID\\\": \\\"dc1c7f6d-0a4c-402f-acac-551d62ce5816\\\", \\\"ReceiptNumber\\\": 1, \\\"Status\\\": \\\"AUTHORISED\\\", \\\"User\\\": { \\\"UserID\\\": \\\"d1164823-0ac1-41ad-987b-b4e30fe0b273\\\", \\\"EmailAddress\\\": \\\"api@xero.com\\\", \\\"FirstName\\\": \\\"API \\\", \\\"LastName\\\": \\\"Team\\\", \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1511957179217+0000)\\\\/\\\", \\\"IsSubscriber\\\": true, \\\"OrganisationRole\\\": \\\"FINANCIALADVISER\\\" }, \\\"Contact\\\": { \\\"ContactID\\\": \\\"430fa14a-f945-44d3-9f97-5df5e28441b8\\\", \\\"Name\\\": \\\"Liam Gallagher\\\", \\\"Addresses\\\": [], \\\"Phones\\\": [], \\\"ContactGroups\\\": [], \\\"ContactPersons\\\": [], \\\"HasValidationErrors\\\": false }, \\\"Date\\\": \\\"\\\\/Date(1552348800000+0000)\\\\/\\\", \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1552325848457+0000)\\\\/\\\", \\\"Reference\\\": \\\"\\\", \\\"LineAmountTypes\\\": \\\"NoTax\\\", \\\"LineItems\\\": [ { \\\"Description\\\": \\\"Foobar\\\", \\\"UnitAmount\\\": 20.00, \\\"TaxType\\\": \\\"NONE\\\", \\\"TaxAmount\\\": 0.00, \\\"LineAmount\\\": 40.00, \\\"AccountCode\\\": \\\"400\\\", \\\"Tracking\\\": [], \\\"Quantity\\\": 2.0000 } ], \\\"SubTotal\\\": 40.00, \\\"TotalTax\\\": 0.00, \\\"Total\\\": 40.00, \\\"ID\\\": \\\"dc1c7f6d-0a4c-402f-acac-551d62ce5816\\\", \\\"HasAttachments\\\": false } ], \\\"Payments\\\": [], \\\"Total\\\": 40.00, \\\"AmountDue\\\": 40.00, \\\"AmountPaid\\\": 0.00, \\\"ReportingDate\\\": \\\"\\\\/Date(1552262400000+0000)\\\\/\\\" } ] }\""
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`AFailedRequestDueToValidationErrorException`](../../doc/models/a-failed-request-due-to-validation-error-exception.md) |

