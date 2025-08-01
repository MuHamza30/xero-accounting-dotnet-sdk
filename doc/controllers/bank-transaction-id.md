# Bank Transaction ID

```csharp
BankTransactionIDController bankTransactionIDController = client.BankTransactionIDController;
```

## Class Name

`BankTransactionIDController`

## Methods

* [Allows You to Retrieve a Single Spend or Receive Money Transaction](../../doc/controllers/bank-transaction-id.md#allows-you-to-retrieve-a-single-spend-or-receive-money-transaction)
* [Allows You to Update a Single Spend or Receive Money Transaction](../../doc/controllers/bank-transaction-id.md#allows-you-to-update-a-single-spend-or-receive-money-transaction)


# Allows You to Retrieve a Single Spend or Receive Money Transaction

```csharp
AllowsYouToRetrieveASingleSpendOrReceiveMoneyTransactionAsync(
    string unitdp,
    string bankTransactionID,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `unitdp` | `string` | Query, Required | e.g. unitdp=4 – (Unit Decimal Places) You can opt in to use four decimal places for unit amounts |
| `bankTransactionID` | `string` | Template, Required | (Required) Xero generated unique identifier for a bank transaction |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string unitdp = "<integer>";
string bankTransactionID = "<uuid>";
string xeroTenantId = "<string>";
try
{
    string result = await bankTransactionIDController.AllowsYouToRetrieveASingleSpendOrReceiveMoneyTransactionAsync(
        unitdp,
        bankTransactionID,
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
"\"{ \\\"Id\\\": \\\"612e204d-21ab-469b-ac84-afe0697b4461\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Xero API Partner\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1551212902962)\\\\/\\\", \\\"BankTransactions\\\": [ { \\\"BankTransactionID\\\": \\\"db54aab0-ad40-4ced-bcff-0940ba20db2c\\\", \\\"BankAccount\\\": { \\\"AccountID\\\": \\\"6f7594f2-f059-4d56-9e67-47ac9733bfe9\\\", \\\"Code\\\": \\\"088\\\", \\\"Name\\\": \\\"Business Wells Fargo\\\" }, \\\"BatchPayment\\\": { \\\"Account\\\": { \\\"AccountID\\\": \\\"6f7594f2-f059-4d56-9e67-47ac9733bfe9\\\" }, \\\"BatchPaymentID\\\": \\\"b54aa50c-794c-461b-89d1-846e1b84d9c0\\\", \\\"Date\\\": \\\"\\\\/Date(1476316800000+0000)\\\\/\\\", \\\"Type\\\": \\\"RECBATCH\\\", \\\"Status\\\": \\\"AUTHORISED\\\", \\\"TotalAmount\\\": \\\"12.00\\\", \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1476392487037+0000)\\\\/\\\", \\\"IsReconciled\\\": \\\"false\\\" }, \\\"Type\\\": \\\"RECEIVE\\\", \\\"IsReconciled\\\": false, \\\"CurrencyRate\\\": 1.000000, \\\"PrepaymentID\\\": \\\"cb62750f-b49c-464b-a45b-e2e2c514c8a9\\\", \\\"HasAttachments\\\": true, \\\"Attachments\\\": [ { \\\"AttachmentID\\\": \\\"45dd3143-9856-42d2-9a6c-53814f67a33e\\\", \\\"FileName\\\": \\\"sample2.jpg\\\", \\\"Url\\\": \\\"https://api.xero.com/api.xro/2.0/banktransaction/db54aab0-ad40-4ced-bcff-0940ba20db2c/Attachments/sample2.jpg\\\", \\\"MimeType\\\": \\\"image/jpg\\\", \\\"ContentLength\\\": 2878711 } ], \\\"Contact\\\": { \\\"ContactID\\\": \\\"9c2c64de-12c9-4167-b503-e2c0e1aa1f49\\\", \\\"ContactStatus\\\": \\\"ACTIVE\\\", \\\"Name\\\": \\\"sam\\\", \\\"EmailAddress\\\": \\\"\\\", \\\"BankAccountDetails\\\": \\\"\\\", \\\"Addresses\\\": [ { \\\"AddressType\\\": \\\"STREET\\\", \\\"City\\\": \\\"\\\", \\\"Region\\\": \\\"\\\", \\\"PostalCode\\\": \\\"\\\", \\\"Country\\\": \\\"\\\" }, { \\\"AddressType\\\": \\\"POBOX\\\", \\\"City\\\": \\\"\\\", \\\"Region\\\": \\\"\\\", \\\"PostalCode\\\": \\\"\\\", \\\"Country\\\": \\\"\\\" } ], \\\"Phones\\\": [ { \\\"PhoneType\\\": \\\"DEFAULT\\\", \\\"PhoneNumber\\\": \\\"\\\", \\\"PhoneAreaCode\\\": \\\"\\\", \\\"PhoneCountryCode\\\": \\\"\\\" }, { \\\"PhoneType\\\": \\\"DDI\\\", \\\"PhoneNumber\\\": \\\"\\\", \\\"PhoneAreaCode\\\": \\\"\\\", \\\"PhoneCountryCode\\\": \\\"\\\" }, { \\\"PhoneType\\\": \\\"FAX\\\", \\\"PhoneNumber\\\": \\\"\\\", \\\"PhoneAreaCode\\\": \\\"\\\", \\\"PhoneCountryCode\\\": \\\"\\\" }, { \\\"PhoneType\\\": \\\"MOBILE\\\", \\\"PhoneNumber\\\": \\\"\\\", \\\"PhoneAreaCode\\\": \\\"\\\", \\\"PhoneCountryCode\\\": \\\"\\\" } ], \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1518821703467+0000)\\\\/\\\", \\\"ContactGroups\\\": [], \\\"DefaultCurrency\\\": \\\"USD\\\", \\\"ContactPersons\\\": [], \\\"HasValidationErrors\\\": false }, \\\"DateString\\\": \\\"2016-10-13T00:00:00\\\", \\\"Date\\\": \\\"\\\\/Date(1476316800000+0000)\\\\/\\\", \\\"Status\\\": \\\"AUTHORISED\\\", \\\"LineAmountTypes\\\": \\\"Exclusive\\\", \\\"LineItems\\\": [ { \\\"Description\\\": \\\"hello\\\", \\\"UnitAmount\\\": 10.00, \\\"TaxType\\\": \\\"OUTPUT\\\", \\\"TaxAmount\\\": 0.00, \\\"LineAmount\\\": 10.00, \\\"AccountCode\\\": \\\"400\\\", \\\"Tracking\\\": [], \\\"Quantity\\\": 1.0000, \\\"LineItemID\\\": \\\"40bec527-a744-4149-96c5-0ab643b51158\\\", \\\"ValidationErrors\\\": [] } ], \\\"SubTotal\\\": 10.00, \\\"TotalTax\\\": 0.00, \\\"Total\\\": 10.00, \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1476389616437+0000)\\\\/\\\", \\\"CurrencyCode\\\": \\\"USD\\\" } ] }\""
```


# Allows You to Update a Single Spend or Receive Money Transaction

```csharp
AllowsYouToUpdateASingleSpendOrReceiveMoneyTransactionAsync(
    string unitdp,
    string bankTransactionID,
    string xeroTenantId,
    Models.AllowsYouToUpdateASingleSpendOrReceiveMoneyTransactionRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `unitdp` | `string` | Query, Required | e.g. unitdp=4 – (Unit Decimal Places) You can opt in to use four decimal places for unit amounts |
| `bankTransactionID` | `string` | Template, Required | (Required) Xero generated unique identifier for a bank transaction |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | [`AllowsYouToUpdateASingleSpendOrReceiveMoneyTransactionRequest`](../../doc/models/allows-you-to-update-a-single-spend-or-receive-money-transaction-request.md) | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
string unitdp = "<integer>";
string bankTransactionID = "<uuid>";
string xeroTenantId = "<string>";
AllowsYouToUpdateASingleSpendOrReceiveMoneyTransactionRequest body = new AllowsYouToUpdateASingleSpendOrReceiveMoneyTransactionRequest
{
    BankTransactions = new List<BankTransaction>
    {
        new BankTransaction
        {
            Type = "<string>",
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
            BankAccount = new BankAccount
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
            IsReconciled = "<boolean>",
            Date = "<string>",
            Reference = "<string>",
            CurrencyCode = "<string>",
            CurrencyRate = "<double>",
            Url = "<string>",
            Status = "<string>",
            LineAmountTypes = "<string>",
            SubTotal = "<double>",
            TotalTax = "<double>",
            Total = "<double>",
            BankTransactionID = "<uuid>",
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
        new BankTransaction
        {
            Type = "<string>",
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
            BankAccount = new BankAccount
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
            IsReconciled = "<boolean>",
            Date = "<string>",
            Reference = "<string>",
            CurrencyCode = "<string>",
            CurrencyRate = "<double>",
            Url = "<string>",
            Status = "<string>",
            LineAmountTypes = "<string>",
            SubTotal = "<double>",
            TotalTax = "<double>",
            Total = "<double>",
            BankTransactionID = "<uuid>",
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
    string result = await bankTransactionIDController.AllowsYouToUpdateASingleSpendOrReceiveMoneyTransactionAsync(
        unitdp,
        bankTransactionID,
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
"\"{ \\\"Id\\\": \\\"f2c7f037-96fc-49bd-8f59-d3c7bfdd4746\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Xero API Partner\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1551213568875)\\\\/\\\", \\\"BankTransactions\\\": [ { \\\"BankTransactionID\\\": \\\"1289c190-e46d-434b-9628-463ffdb52f00\\\", \\\"BankAccount\\\": { \\\"AccountID\\\": \\\"6f7594f2-f059-4d56-9e67-47ac9733bfe9\\\", \\\"Code\\\": \\\"088\\\", \\\"Name\\\": \\\"Business Wells Fargo\\\" }, \\\"Type\\\": \\\"SPEND\\\", \\\"Reference\\\": \\\"You just updated\\\", \\\"IsReconciled\\\": false, \\\"CurrencyRate\\\": 1.000000, \\\"HasAttachments\\\": false, \\\"Attachments\\\": [], \\\"Contact\\\": { \\\"ContactID\\\": \\\"5cc8cf28-567e-4d43-b287-687cfcaec47c\\\", \\\"ContactStatus\\\": \\\"ACTIVE\\\", \\\"Name\\\": \\\"Katherine Warren\\\", \\\"FirstName\\\": \\\"Katherine\\\", \\\"LastName\\\": \\\"Warren\\\", \\\"EmailAddress\\\": \\\"kat.warren@clampett.com\\\", \\\"BankAccountDetails\\\": \\\"\\\", \\\"Addresses\\\": [ { \\\"AddressType\\\": \\\"STREET\\\", \\\"City\\\": \\\"\\\", \\\"Region\\\": \\\"\\\", \\\"PostalCode\\\": \\\"\\\", \\\"Country\\\": \\\"\\\" }, { \\\"AddressType\\\": \\\"POBOX\\\", \\\"AddressLine1\\\": \\\"\\\", \\\"AddressLine2\\\": \\\"\\\", \\\"AddressLine3\\\": \\\"\\\", \\\"AddressLine4\\\": \\\"\\\", \\\"City\\\": \\\"Palo Alto\\\", \\\"Region\\\": \\\"CA\\\", \\\"PostalCode\\\": \\\"94020\\\", \\\"Country\\\": \\\"United States\\\" } ], \\\"Phones\\\": [ { \\\"PhoneType\\\": \\\"DEFAULT\\\", \\\"PhoneNumber\\\": \\\"847-1294\\\", \\\"PhoneAreaCode\\\": \\\"(626)\\\", \\\"PhoneCountryCode\\\": \\\"\\\" }, { \\\"PhoneType\\\": \\\"DDI\\\", \\\"PhoneNumber\\\": \\\"\\\", \\\"PhoneAreaCode\\\": \\\"\\\", \\\"PhoneCountryCode\\\": \\\"\\\" }, { \\\"PhoneType\\\": \\\"FAX\\\", \\\"PhoneNumber\\\": \\\"\\\", \\\"PhoneAreaCode\\\": \\\"\\\", \\\"PhoneCountryCode\\\": \\\"\\\" }, { \\\"PhoneType\\\": \\\"MOBILE\\\", \\\"PhoneNumber\\\": \\\"\\\", \\\"PhoneAreaCode\\\": \\\"\\\", \\\"PhoneCountryCode\\\": \\\"\\\" } ], \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1503348544227+0000)\\\\/\\\", \\\"ContactGroups\\\": [], \\\"ContactPersons\\\": [], \\\"HasValidationErrors\\\": false }, \\\"DateString\\\": \\\"2019-02-25T00:00:00\\\", \\\"Date\\\": \\\"\\\\/Date(1551052800000+0000)\\\\/\\\", \\\"Status\\\": \\\"AUTHORISED\\\", \\\"LineAmountTypes\\\": \\\"Inclusive\\\", \\\"LineItems\\\": [ { \\\"Description\\\": \\\"Foobar\\\", \\\"UnitAmount\\\": 20.00, \\\"TaxType\\\": \\\"TAX001\\\", \\\"TaxAmount\\\": 1.74, \\\"LineAmount\\\": 20.00, \\\"AccountCode\\\": \\\"400\\\", \\\"Tracking\\\": [], \\\"Quantity\\\": 1.0000, \\\"LineItemID\\\": \\\"d2a06879-da49-4d6c-83b5-72a93a523ec6\\\", \\\"ValidationErrors\\\": [] } ], \\\"SubTotal\\\": 18.26, \\\"TotalTax\\\": 1.74, \\\"Total\\\": 20.00, \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1551213568733+0000)\\\\/\\\", \\\"CurrencyCode\\\": \\\"USD\\\" } ] }\""
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`AFailedRequestDueToValidationErrorException`](../../doc/models/a-failed-request-due-to-validation-error-exception.md) |

