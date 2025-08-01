# Quote ID

```csharp
QuoteIDController quoteIDController = client.QuoteIDController;
```

## Class Name

`QuoteIDController`

## Methods

* [Allows You to Retrieve a Specified Quote](../../doc/controllers/quote-id.md#allows-you-to-retrieve-a-specified-quote)
* [Allows You to Update a Specified Quote](../../doc/controllers/quote-id.md#allows-you-to-update-a-specified-quote)
* [Allows You to Retrieve Quotes as PDF Files](../../doc/controllers/quote-id.md#allows-you-to-retrieve-quotes-as-pdf-files)


# Allows You to Retrieve a Specified Quote

```csharp
AllowsYouToRetrieveASpecifiedQuoteAsync(
    string quoteID,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `quoteID` | `string` | Template, Required | (Required) Unique identifier for an Quote |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string quoteID = "<uuid>";
string xeroTenantId = "<string>";
try
{
    string result = await quoteIDController.AllowsYouToRetrieveASpecifiedQuoteAsync(
        quoteID,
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
"\"{  \\\"SummarizeErrors\\\":true, \\\"Id\\\":\\\"e3626c45-77f1-4ab0-ba9b-3593c7bcd25c\\\", \\\"Status\\\":\\\"OK\\\", \\\"ProviderName\\\":\\\"provider-name\\\", \\\"DateTimeUTC\\\":\\\"\\\\/Date(1580607864786)\\\\/\\\", \\\"Quotes\\\":[  {  \\\"QuoteID\\\":\\\"1f90e77a-7b88-4462-874f-1aa675be8fef\\\", \\\"QuoteNumber\\\":\\\"QU-0007\\\", \\\"Reference\\\":\\\"MyQuote\\\", \\\"Terms\\\":\\\"These are my terms\\\", \\\"Contact\\\":{  \\\"ContactID\\\":\\\"4bc3ecb2-8e2a-4267-a171-0e0ce7e5ac2a\\\", \\\"Name\\\":\\\"ABC Limited\\\", \\\"EmailAddress\\\":\\\"john.smith@gmail.com\\\", \\\"FirstName\\\":\\\"John\\\", \\\"LastName\\\":\\\"Smith\\\" }, \\\"LineItems\\\":[  {  \\\"LineItemID\\\":\\\"09b47d9f-f78d-4bab-b226-957f55bfb1b5\\\", \\\"AccountCode\\\":\\\"400\\\", \\\"Description\\\":\\\"Half day training - Microsoft Office\\\", \\\"UnitAmount\\\":500.0000, \\\"LineAmount\\\":500.00, \\\"ItemCode\\\":\\\"Train-MS\\\", \\\"Quantity\\\":1.0000, \\\"TaxAmount\\\":0.00, \\\"TaxType\\\":\\\"NONE\\\", \\\"Tracking\\\":[  {  \\\"TrackingCategoryID\\\":\\\"9bd3f506-6d91-4625-81f0-0f9147f099f4\\\", \\\"TrackingOptionID\\\":\\\"d30e2a0d-ae6f-4806-88ca-d8ebdba2af73\\\", \\\"Name\\\":\\\"Avengers\\\", \\\"Option\\\":\\\"IronMan\\\" } ] } ], \\\"Date\\\":\\\"\\\\/Date(1580515200000)\\\\/\\\", \\\"DateString\\\":\\\"2020-02-01T00:00:00\\\", \\\"ExpiryDate\\\":\\\"\\\\/Date(1581724800000)\\\\/\\\", \\\"ExpiryDateString\\\":\\\"2020-02-15T00:00:00\\\", \\\"Status\\\":\\\"DRAFT\\\", \\\"CurrencyRate\\\":1.547150, \\\"CurrencyCode\\\":\\\"NZD\\\", \\\"SubTotal\\\":500.00, \\\"TotalTax\\\":0.00, \\\"Total\\\":500.00, \\\"TotalDiscount\\\":0.00, \\\"Title\\\":\\\"\\\", \\\"Summary\\\":\\\"\\\", \\\"BrandingThemeID\\\":\\\"324587a9-7eed-46c0-ad64-fa941a1b5b3e\\\", \\\"UpdatedDateUTC\\\":\\\"\\\\/Date(1580607757040)\\\\/\\\", \\\"LineAmountTypes\\\":\\\"EXCLUSIVE\\\" } ] }\""
```


# Allows You to Update a Specified Quote

```csharp
AllowsYouToUpdateASpecifiedQuoteAsync(
    string quoteID,
    string xeroTenantId,
    Models.AllowsYouToUpdateASpecifiedQuoteRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `quoteID` | `string` | Template, Required | (Required) Unique identifier for an Quote |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | [`AllowsYouToUpdateASpecifiedQuoteRequest`](../../doc/models/allows-you-to-update-a-specified-quote-request.md) | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
string quoteID = "<uuid>";
string xeroTenantId = "<string>";
AllowsYouToUpdateASpecifiedQuoteRequest body = new AllowsYouToUpdateASpecifiedQuoteRequest
{
    Quotes = new List<Quote>
    {
        new Quote
        {
            QuoteID = "<uuid>",
            QuoteNumber = "<string>",
            Reference = "<string>",
            Terms = "<string>",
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
            Date = "<string>",
            DateString = "<string>",
            ExpiryDate = "<string>",
            ExpiryDateString = "<string>",
            Status = "<string>",
            CurrencyCode = "<string>",
            CurrencyRate = "<double>",
            Title = "<string>",
            Summary = "<string>",
            BrandingThemeID = "<uuid>",
            LineAmountTypes = "<string>",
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
        new Quote
        {
            QuoteID = "<uuid>",
            QuoteNumber = "<string>",
            Reference = "<string>",
            Terms = "<string>",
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
            Date = "<string>",
            DateString = "<string>",
            ExpiryDate = "<string>",
            ExpiryDateString = "<string>",
            Status = "<string>",
            CurrencyCode = "<string>",
            CurrencyRate = "<double>",
            Title = "<string>",
            Summary = "<string>",
            BrandingThemeID = "<uuid>",
            LineAmountTypes = "<string>",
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
    string result = await quoteIDController.AllowsYouToUpdateASpecifiedQuoteAsync(
        quoteID,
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
"\"{  \\\"SummarizeErrors\\\":true, \\\"Id\\\":\\\"be4f43a7-ef02-497a-96c2-fc0bc047a82a\\\", \\\"Status\\\":\\\"OK\\\", \\\"ProviderName\\\":\\\"provider-name\\\", \\\"DateTimeUTC\\\":\\\"\\\\/Date(1580605644385)\\\\/\\\", \\\"Quotes\\\":[  {  \\\"QuoteID\\\":\\\"8ce6b14c-ef87-4f45-93f0-853137c6d0e1\\\", \\\"QuoteNumber\\\":\\\"QU-0008\\\", \\\"Reference\\\":\\\"I am an update\\\", \\\"Terms\\\":\\\"\\\", \\\"Contact\\\":{  \\\"ContactID\\\":\\\"8ed7dd03-4e6a-4078-a807-c5309abfec52\\\", \\\"Name\\\":\\\"Orlena Greenville 35\\\", \\\"EmailAddress\\\":\\\"\\\" }, \\\"LineItems\\\":[  {  \\\"LineItemID\\\":\\\"be69f44e-9c72-4fcd-9152-0174867cce49\\\", \\\"AccountCode\\\":\\\"12775\\\", \\\"Description\\\":\\\"Foobar\\\", \\\"UnitAmount\\\":20.0000, \\\"LineAmount\\\":20.00, \\\"ItemCode\\\":\\\"\\\", \\\"Quantity\\\":1.0000, \\\"TaxAmount\\\":0.00, \\\"Tracking\\\":[] } ], \\\"Date\\\":\\\"\\\\/Date(1580515200000)\\\\/\\\", \\\"DateString\\\":\\\"2020-02-01T00:00:00\\\", \\\"Status\\\":\\\"DRAFT\\\", \\\"CurrencyRate\\\":1.000000, \\\"CurrencyCode\\\":\\\"USD\\\", \\\"SubTotal\\\":20.00, \\\"TotalTax\\\":0.00, \\\"Total\\\":20.00, \\\"UpdatedDateUTC\\\":\\\"\\\\/Date(1580605644360)\\\\/\\\", \\\"LineAmountTypes\\\":\\\"EXCLUSIVE\\\" } ] }\""
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`AFailedRequestDueToValidationErrorException`](../../doc/models/a-failed-request-due-to-validation-error-exception.md) |


# Allows You to Retrieve Quotes as PDF Files

```csharp
AllowsYouToRetrieveQuotesAsPDFFilesAsync(
    string quoteID,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `quoteID` | `string` | Template, Required | (Required) Unique identifier for an Quote |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string quoteID = "<uuid>";
string xeroTenantId = "<string>";
try
{
    string result = await quoteIDController.AllowsYouToRetrieveQuotesAsPDFFilesAsync(
        quoteID,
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

