# Purchase Order ID

```csharp
PurchaseOrderIDController purchaseOrderIDController = client.PurchaseOrderIDController;
```

## Class Name

`PurchaseOrderIDController`

## Methods

* [Allows You to Retrieve a Specified Purchase Orders](../../doc/controllers/purchase-order-id.md#allows-you-to-retrieve-a-specified-purchase-orders)
* [Allows You to Update a Specified Purchase Order](../../doc/controllers/purchase-order-id.md#allows-you-to-update-a-specified-purchase-order)
* [Allows You to Retrieve Purchase Orders as PDF Files](../../doc/controllers/purchase-order-id.md#allows-you-to-retrieve-purchase-orders-as-pdf-files)


# Allows You to Retrieve a Specified Purchase Orders

```csharp
AllowsYouToRetrieveASpecifiedPurchaseOrdersAsync(
    string purchaseOrderID,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `purchaseOrderID` | `string` | Template, Required | (Required) Unique identifier for a PurchaseOrder |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string purchaseOrderID = "<uuid>";
string xeroTenantId = "<string>";
try
{
    string result = await purchaseOrderIDController.AllowsYouToRetrieveASpecifiedPurchaseOrdersAsync(
        purchaseOrderID,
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
"\"{ \\\"Id\\\": \\\"53a8c7a5-92e8-475b-a037-acf7c55c3afd\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1553626110950)\\\\/\\\", \\\"PurchaseOrders\\\": [ { \\\"PurchaseOrderID\\\": \\\"15369a9f-17b6-4235-83c4-0029256d1c37\\\", \\\"PurchaseOrderNumber\\\": \\\"PO-0006\\\", \\\"DateString\\\": \\\"2019-03-26T00:00:00\\\", \\\"Date\\\": \\\"\\\\/Date(1553558400000+0000)\\\\/\\\", \\\"DeliveryDateString\\\": \\\"2019-03-28T00:00:00\\\", \\\"DeliveryDate\\\": \\\"\\\\/Date(1553731200000+0000)\\\\/\\\", \\\"DeliveryAddress\\\": \\\"101 Grafton Road\\\\nRoseneath\\\\nWellington\\\\n6011\\\\nNew Zealand\\\", \\\"AttentionTo\\\": \\\"CEO\\\", \\\"Telephone\\\": \\\"64 123-2222\\\", \\\"DeliveryInstructions\\\": \\\"Drop off at front  door\\\", \\\"HasErrors\\\": false, \\\"IsDiscounted\\\": true, \\\"TotalDiscount\\\": 250.00, \\\"SentToContact\\\": false, \\\"Reference\\\": \\\"foobar\\\", \\\"Type\\\": \\\"PURCHASEORDER\\\", \\\"CurrencyRate\\\": 1.000000, \\\"CurrencyCode\\\": \\\"NZD\\\", \\\"Contact\\\": { \\\"ContactID\\\": \\\"430fa14a-f945-44d3-9f97-5df5e28441b8\\\", \\\"ContactStatus\\\": \\\"ACTIVE\\\", \\\"Name\\\": \\\"Liam Gallagher\\\", \\\"FirstName\\\": \\\"Liam\\\", \\\"LastName\\\": \\\"Gallagher\\\", \\\"EmailAddress\\\": \\\"liam@rockstar.com\\\", \\\"BankAccountDetails\\\": \\\"\\\", \\\"Addresses\\\": [ null, { \\\"AddressType\\\": \\\"POBOX\\\", \\\"City\\\": \\\"Anytown\\\", \\\"Region\\\": \\\"NY\\\", \\\"PostalCode\\\": \\\"10101\\\", \\\"Country\\\": \\\"USA\\\", \\\"AttentionTo\\\": \\\"\\\" } ], \\\"Phones\\\": [ { \\\"PhoneType\\\": \\\"DEFAULT\\\", \\\"PhoneNumber\\\": \\\"222-2222\\\", \\\"PhoneAreaCode\\\": \\\"212\\\", \\\"PhoneCountryCode\\\": \\\"\\\" }, null, { \\\"PhoneType\\\": \\\"FAX\\\", \\\"PhoneNumber\\\": \\\"333-2233\\\", \\\"PhoneAreaCode\\\": \\\"212\\\", \\\"PhoneCountryCode\\\": \\\"\\\" }, { \\\"PhoneType\\\": \\\"MOBILE\\\", \\\"PhoneNumber\\\": \\\"444-3433\\\", \\\"PhoneAreaCode\\\": \\\"212\\\", \\\"PhoneCountryCode\\\": \\\"\\\" } ], \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1553672800957+0000)\\\\/\\\", \\\"ContactGroups\\\": [ { \\\"ContactGroupID\\\": \\\"17b44ed7-4389-4162-91cb-3dd5766e4e22\\\", \\\"Name\\\": \\\"Oasis\\\", \\\"Status\\\": \\\"ACTIVE\\\", \\\"Contacts\\\": [], \\\"HasValidationErrors\\\": false } ], \\\"IsSupplier\\\": true, \\\"IsCustomer\\\": true, \\\"DefaultCurrency\\\": \\\"NZD\\\", \\\"SalesTrackingCategories\\\": [], \\\"PurchasesTrackingCategories\\\": [], \\\"ContactPersons\\\": [], \\\"HasValidationErrors\\\": false }, \\\"BrandingThemeID\\\": \\\"414d4a87-46d6-4cfc-ab42-4e29d22e5076\\\", \\\"Status\\\": \\\"DRAFT\\\", \\\"LineAmountTypes\\\": \\\"Exclusive\\\", \\\"LineItems\\\": [ { \\\"ItemCode\\\": \\\"123\\\", \\\"Description\\\": \\\"Brand new Fender Strats\\\", \\\"UnitAmount\\\": 2500.0000, \\\"TaxType\\\": \\\"INPUT2\\\", \\\"TaxAmount\\\": 337.50, \\\"LineAmount\\\": 2250.00, \\\"AccountCode\\\": \\\"630\\\", \\\"Tracking\\\": [ { \\\"Name\\\": \\\"Simpsons\\\", \\\"Option\\\": \\\"Homer\\\", \\\"TrackingCategoryID\\\": \\\"6a68adde-f210-4465-b0a9-0d8cc6f50762\\\", \\\"TrackingOptionID\\\": \\\"94faf12f-f65c-4331-8004-b0b7c5a2da23\\\" } ], \\\"Quantity\\\": 1.0000, \\\"DiscountRate\\\": 10.00, \\\"LineItemID\\\": \\\"8a9d3eca-e052-43bc-9b87-221d0648c045\\\" } ], \\\"SubTotal\\\": 2250.00, \\\"TotalTax\\\": 337.50, \\\"Total\\\": 2587.50, \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1553626029823+0000)\\\\/\\\", \\\"HasAttachments\\\": true, \\\"Attachments\\\": [ { \\\"AttachmentID\\\": \\\"7d94ccdc-ef7b-4806-87ac-8442f25e593b\\\", \\\"FileName\\\": \\\"HelloWorld.png\\\", \\\"Url\\\": \\\"https://api.xero.com/api.xro/2.0/PurchaseOrders/15369a9f-17b6-4235-83c4-0029256d1c37/Attachments/HelloWorld.png\\\", \\\"MimeType\\\": \\\"image/png\\\", \\\"ContentLength\\\": 76091 } ] } ] }\""
```


# Allows You to Update a Specified Purchase Order

```csharp
AllowsYouToUpdateASpecifiedPurchaseOrderAsync(
    string purchaseOrderID,
    string xeroTenantId,
    Models.AllowsYouToUpdateASpecifiedPurchaseOrderRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `purchaseOrderID` | `string` | Template, Required | (Required) Unique identifier for a PurchaseOrder |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | [`AllowsYouToUpdateASpecifiedPurchaseOrderRequest`](../../doc/models/allows-you-to-update-a-specified-purchase-order-request.md) | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
string purchaseOrderID = "<uuid>";
string xeroTenantId = "<string>";
AllowsYouToUpdateASpecifiedPurchaseOrderRequest body = new AllowsYouToUpdateASpecifiedPurchaseOrderRequest
{
    PurchaseOrders = new List<PurchaseOrder>
    {
        new PurchaseOrder
        {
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
            DeliveryDate = "<string>",
            LineAmountTypes = "<string>",
            PurchaseOrderNumber = "<string>",
            Reference = "<string>",
            BrandingThemeID = "<uuid>",
            CurrencyCode = "<string>",
            Status = "<string>",
            SentToContact = "<boolean>",
            DeliveryAddress = "<string>",
            AttentionTo = "<string>",
            Telephone = "<string>",
            DeliveryInstructions = "<string>",
            ExpectedArrivalDate = "<string>",
            PurchaseOrderID = "<uuid>",
            CurrencyRate = "<double>",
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
        new PurchaseOrder
        {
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
            DeliveryDate = "<string>",
            LineAmountTypes = "<string>",
            PurchaseOrderNumber = "<string>",
            Reference = "<string>",
            BrandingThemeID = "<uuid>",
            CurrencyCode = "<string>",
            Status = "<string>",
            SentToContact = "<boolean>",
            DeliveryAddress = "<string>",
            AttentionTo = "<string>",
            Telephone = "<string>",
            DeliveryInstructions = "<string>",
            ExpectedArrivalDate = "<string>",
            PurchaseOrderID = "<uuid>",
            CurrencyRate = "<double>",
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
    string result = await purchaseOrderIDController.AllowsYouToUpdateASpecifiedPurchaseOrderAsync(
        purchaseOrderID,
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
"\"{ \\\"Id\\\": \\\"0e9bb3f8-d68b-4bb2-a54d-7da240a4f51a\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1552523976885)\\\\/\\\", \\\"PurchaseOrders\\\": [ { \\\"PurchaseOrderID\\\": \\\"f9fc1120-c937-489e-84bc-e822190cfe9c\\\", \\\"PurchaseOrderNumber\\\": \\\"PO-0005\\\", \\\"DateString\\\": \\\"2019-03-13T00:00:00\\\", \\\"Date\\\": \\\"\\\\/Date(1552435200000+0000)\\\\/\\\", \\\"AttentionTo\\\": \\\"Jimmy\\\", \\\"HasErrors\\\": false, \\\"IsDiscounted\\\": false, \\\"TotalDiscount\\\": 0.00, \\\"SentToContact\\\": false, \\\"Type\\\": \\\"PURCHASEORDER\\\", \\\"CurrencyRate\\\": 1.000000, \\\"CurrencyCode\\\": \\\"NZD\\\", \\\"Contact\\\": { \\\"ContactID\\\": \\\"430fa14a-f945-44d3-9f97-5df5e28441b8\\\", \\\"ContactStatus\\\": \\\"ACTIVE\\\", \\\"Name\\\": \\\"Liam Gallagher\\\", \\\"FirstName\\\": \\\"Liam\\\", \\\"LastName\\\": \\\"Gallagher\\\", \\\"EmailAddress\\\": \\\"liam@rockstar.com\\\", \\\"BankAccountDetails\\\": \\\"\\\", \\\"Addresses\\\": [ null, { \\\"AddressType\\\": \\\"POBOX\\\", \\\"City\\\": \\\"Anytown\\\", \\\"Region\\\": \\\"NY\\\", \\\"PostalCode\\\": \\\"10101\\\", \\\"Country\\\": \\\"USA\\\", \\\"AttentionTo\\\": \\\"\\\" } ], \\\"Phones\\\": [ { \\\"PhoneType\\\": \\\"DEFAULT\\\", \\\"PhoneNumber\\\": \\\"222-2222\\\", \\\"PhoneAreaCode\\\": \\\"212\\\", \\\"PhoneCountryCode\\\": \\\"\\\" }, null, { \\\"PhoneType\\\": \\\"FAX\\\", \\\"PhoneNumber\\\": \\\"333-2233\\\", \\\"PhoneAreaCode\\\": \\\"212\\\", \\\"PhoneCountryCode\\\": \\\"\\\" }, { \\\"PhoneType\\\": \\\"MOBILE\\\", \\\"PhoneNumber\\\": \\\"444-3433\\\", \\\"PhoneAreaCode\\\": \\\"212\\\", \\\"PhoneCountryCode\\\": \\\"\\\" } ], \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1551747281053+0000)\\\\/\\\", \\\"ContactGroups\\\": [ { \\\"ContactGroupID\\\": \\\"17b44ed7-4389-4162-91cb-3dd5766e4e22\\\", \\\"Name\\\": \\\"Oasis\\\", \\\"Status\\\": \\\"ACTIVE\\\", \\\"Contacts\\\": [], \\\"HasValidationErrors\\\": false } ], \\\"IsSupplier\\\": true, \\\"IsCustomer\\\": true, \\\"SalesTrackingCategories\\\": [], \\\"PurchasesTrackingCategories\\\": [], \\\"ContactPersons\\\": [], \\\"HasValidationErrors\\\": false }, \\\"Status\\\": \\\"DRAFT\\\", \\\"LineAmountTypes\\\": \\\"Exclusive\\\", \\\"LineItems\\\": [ { \\\"Description\\\": \\\"Foobar\\\", \\\"UnitAmount\\\": 20.0000, \\\"TaxType\\\": \\\"INPUT2\\\", \\\"TaxAmount\\\": 3.00, \\\"LineAmount\\\": 20.00, \\\"AccountCode\\\": \\\"710\\\", \\\"Tracking\\\": [], \\\"Quantity\\\": 1.0000, \\\"LineItemID\\\": \\\"d1d9b2cd-c9f2-4445-8d98-0b8096cf4dae\\\" } ], \\\"SubTotal\\\": 20.00, \\\"TotalTax\\\": 3.00, \\\"Total\\\": 23.00, \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1552523976853+0000)\\\\/\\\" } ] }\""
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`AFailedRequestDueToValidationErrorException`](../../doc/models/a-failed-request-due-to-validation-error-exception.md) |


# Allows You to Retrieve Purchase Orders as PDF Files

```csharp
AllowsYouToRetrievePurchaseOrdersAsPDFFilesAsync(
    string purchaseOrderID,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `purchaseOrderID` | `string` | Template, Required | (Required) Unique identifier for an Purchase Order |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string purchaseOrderID = "<uuid>";
string xeroTenantId = "<string>";
try
{
    string result = await purchaseOrderIDController.AllowsYouToRetrievePurchaseOrdersAsPDFFilesAsync(
        purchaseOrderID,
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

