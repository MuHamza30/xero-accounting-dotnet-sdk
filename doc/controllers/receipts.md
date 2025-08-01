# Receipts

```csharp
ReceiptsController receiptsController = client.ReceiptsController;
```

## Class Name

`ReceiptsController`

## Methods

* [Allows You to Retrieve Draft Expense Claim Receipts for Any User](../../doc/controllers/receipts.md#allows-you-to-retrieve-draft-expense-claim-receipts-for-any-user)
* [Allows You to Create Draft Expense Claim Receipts for Any User](../../doc/controllers/receipts.md#allows-you-to-create-draft-expense-claim-receipts-for-any-user)


# Allows You to Retrieve Draft Expense Claim Receipts for Any User

```csharp
AllowsYouToRetrieveDraftExpenseClaimReceiptsForAnyUserAsync(
    string mWhere,
    string order,
    string unitdp,
    string ifModifiedSince,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `mWhere` | `string` | Query, Required | Filter by an any element |
| `order` | `string` | Query, Required | Order by an any element |
| `unitdp` | `string` | Query, Required | e.g. unitdp=4 – (Unit Decimal Places) You can opt in to use four decimal places for unit amounts |
| `ifModifiedSince` | `string` | Header, Required | Only records created or modified since this timestamp will be returned |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string mWhere = "<string>";
string order = "<string>";
string unitdp = "<integer>";
string ifModifiedSince = "<dateTime>";
string xeroTenantId = "<string>";
try
{
    string result = await receiptsController.AllowsYouToRetrieveDraftExpenseClaimReceiptsForAnyUserAsync(
        mWhere,
        order,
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
"\"{ \\\"Id\\\": \\\"078b2a2c-902f-4154-8739-357ece5982e5\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1552524584695)\\\\/\\\", \\\"Receipts\\\": [ { \\\"ReceiptID\\\": \\\"a44fd147-af4e-4fe8-a09a-55332df74162\\\", \\\"ReceiptNumber\\\": 1, \\\"Status\\\": \\\"DRAFT\\\", \\\"User\\\": { \\\"UserID\\\": \\\"d1164823-0ac1-41ad-987b-b4e30fe0b273\\\", \\\"FirstName\\\": \\\"API \\\", \\\"LastName\\\": \\\"Team\\\", \\\"ValidationErrors\\\": [], \\\"Warnings\\\": [] }, \\\"Contact\\\": { \\\"ContactID\\\": \\\"430fa14a-f945-44d3-9f97-5df5e28441b8\\\", \\\"Name\\\": \\\"Liam Gallagher\\\", \\\"Addresses\\\": [], \\\"Phones\\\": [], \\\"ContactGroups\\\": [], \\\"SalesTrackingCategories\\\": [], \\\"PurchasesTrackingCategories\\\": [], \\\"ContactPersons\\\": [], \\\"Attachments\\\": [], \\\"HasValidationErrors\\\": false, \\\"ValidationErrors\\\": [], \\\"Warnings\\\": [] }, \\\"Date\\\": \\\"\\\\/Date(1552435200000+0000)\\\\/\\\", \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1552524583983+0000)\\\\/\\\", \\\"Reference\\\": \\\"\\\", \\\"LineAmountTypes\\\": \\\"NoTax\\\", \\\"LineItems\\\": [], \\\"SubTotal\\\": 40.00, \\\"TotalTax\\\": 0.00, \\\"Total\\\": 40.00, \\\"ID\\\": \\\"a44fd147-af4e-4fe8-a09a-55332df74162\\\", \\\"HasAttachments\\\": false, \\\"Attachments\\\": [], \\\"ValidationErrors\\\": [], \\\"Warnings\\\": [] } ] }\""
```


# Allows You to Create Draft Expense Claim Receipts for Any User

```csharp
AllowsYouToCreateDraftExpenseClaimReceiptsForAnyUserAsync(
    string unitdp,
    string xeroTenantId,
    Models.AllowsYouToCreateDraftExpenseClaimReceiptsForAnyUserRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `unitdp` | `string` | Query, Required | e.g. unitdp=4 – (Unit Decimal Places) You can opt in to use four decimal places for unit amounts |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | [`AllowsYouToCreateDraftExpenseClaimReceiptsForAnyUserRequest`](../../doc/models/allows-you-to-create-draft-expense-claim-receipts-for-any-user-request.md) | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
string unitdp = "<integer>";
string xeroTenantId = "<string>";
AllowsYouToCreateDraftExpenseClaimReceiptsForAnyUserRequest body = new AllowsYouToCreateDraftExpenseClaimReceiptsForAnyUserRequest
{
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
};

try
{
    string result = await receiptsController.AllowsYouToCreateDraftExpenseClaimReceiptsForAnyUserAsync(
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
"\"{ \\\"Id\\\": \\\"35898898-5361-4b42-b6ca-9d2c584fc53d\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1552524583429)\\\\/\\\", \\\"Receipts\\\": [ { \\\"ReceiptID\\\": \\\"a44fd147-af4e-4fe8-a09a-55332df74162\\\", \\\"ReceiptNumber\\\": 1, \\\"Status\\\": \\\"DRAFT\\\", \\\"User\\\": { \\\"UserID\\\": \\\"d1164823-0ac1-41ad-987b-b4e30fe0b273\\\", \\\"EmailAddress\\\": \\\"api@xero.com\\\", \\\"FirstName\\\": \\\"API \\\", \\\"LastName\\\": \\\"Team\\\", \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1511957179217+0000)\\\\/\\\", \\\"IsSubscriber\\\": true, \\\"OrganisationRole\\\": \\\"FINANCIALADVISER\\\" }, \\\"Contact\\\": { \\\"ContactID\\\": \\\"430fa14a-f945-44d3-9f97-5df5e28441b8\\\", \\\"ContactStatus\\\": \\\"ACTIVE\\\", \\\"Name\\\": \\\"Liam Gallagher\\\", \\\"FirstName\\\": \\\"Liam\\\", \\\"LastName\\\": \\\"Gallagher\\\", \\\"EmailAddress\\\": \\\"liam@rockstar.com\\\", \\\"BankAccountDetails\\\": \\\"\\\", \\\"Addresses\\\": [ { \\\"AddressType\\\": \\\"STREET\\\", \\\"City\\\": \\\"\\\", \\\"Region\\\": \\\"\\\", \\\"PostalCode\\\": \\\"\\\", \\\"Country\\\": \\\"\\\", \\\"AttentionTo\\\": \\\"\\\" }, { \\\"AddressType\\\": \\\"POBOX\\\", \\\"City\\\": \\\"Anytown\\\", \\\"Region\\\": \\\"NY\\\", \\\"PostalCode\\\": \\\"10101\\\", \\\"Country\\\": \\\"USA\\\", \\\"AttentionTo\\\": \\\"\\\" } ], \\\"Phones\\\": [ { \\\"PhoneType\\\": \\\"DEFAULT\\\", \\\"PhoneNumber\\\": \\\"222-2222\\\", \\\"PhoneAreaCode\\\": \\\"212\\\", \\\"PhoneCountryCode\\\": \\\"\\\" }, { \\\"PhoneType\\\": \\\"DDI\\\", \\\"PhoneNumber\\\": \\\"\\\", \\\"PhoneAreaCode\\\": \\\"\\\", \\\"PhoneCountryCode\\\": \\\"\\\" }, { \\\"PhoneType\\\": \\\"FAX\\\", \\\"PhoneNumber\\\": \\\"333-2233\\\", \\\"PhoneAreaCode\\\": \\\"212\\\", \\\"PhoneCountryCode\\\": \\\"\\\" }, { \\\"PhoneType\\\": \\\"MOBILE\\\", \\\"PhoneNumber\\\": \\\"444-3433\\\", \\\"PhoneAreaCode\\\": \\\"212\\\", \\\"PhoneCountryCode\\\": \\\"\\\" } ], \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1551747281053+0000)\\\\/\\\", \\\"ContactGroups\\\": [], \\\"ContactPersons\\\": [], \\\"HasValidationErrors\\\": false }, \\\"Date\\\": \\\"\\\\/Date(1552521600000+0000)\\\\/\\\", \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1552524583367+0000)\\\\/\\\", \\\"Reference\\\": \\\"\\\", \\\"LineAmountTypes\\\": \\\"NoTax\\\", \\\"LineItems\\\": [ { \\\"Description\\\": \\\"Foobar\\\", \\\"UnitAmount\\\": 20.00, \\\"TaxType\\\": \\\"NONE\\\", \\\"TaxAmount\\\": 0.00, \\\"LineAmount\\\": 40.00, \\\"AccountCode\\\": \\\"400\\\", \\\"Tracking\\\": [], \\\"Quantity\\\": 2.0000 } ], \\\"SubTotal\\\": 40.00, \\\"TotalTax\\\": 0.00, \\\"Total\\\": 40.00, \\\"ID\\\": \\\"a44fd147-af4e-4fe8-a09a-55332df74162\\\", \\\"HasAttachments\\\": false, \\\"ValidationErrors\\\": [ { \\\"Message\\\": \\\"A valid user should be identified using the UserID.\\\" } ] } ] }\""
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`AFailedRequestDueToValidationErrorException`](../../doc/models/a-failed-request-due-to-validation-error-exception.md) |

