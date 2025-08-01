# Contacts

```csharp
ContactsController contactsController = client.ContactsController;
```

## Class Name

`ContactsController`

## Methods

* [Allows You to Retrieve All Contacts in a Xero Organisation](../../doc/controllers/contacts.md#allows-you-to-retrieve-all-contacts-in-a-xero-organisation)
* [Allows You to Create a Multiple Contacts Bulk in a Xero Organisation](../../doc/controllers/contacts.md#allows-you-to-create-a-multiple-contacts-bulk-in-a-xero-organisation)
* [Allows You to Update or Create One or More Contacts in a Xero Organisation](../../doc/controllers/contacts.md#allows-you-to-update-or-create-one-or-more-contacts-in-a-xero-organisation)
* [Allows You to Retrieve a Single Contact by Contact Number in a Xero Organisation](../../doc/controllers/contacts.md#allows-you-to-retrieve-a-single-contact-by-contact-number-in-a-xero-organisation)
* [Allows You to Add Contacts to a Contact Group](../../doc/controllers/contacts.md#allows-you-to-add-contacts-to-a-contact-group)
* [Allows You to Delete All Contacts From a Contact Group](../../doc/controllers/contacts.md#allows-you-to-delete-all-contacts-from-a-contact-group)
* [Allows You to Delete a Specific Contact From a Contact Group](../../doc/controllers/contacts.md#allows-you-to-delete-a-specific-contact-from-a-contact-group)


# Allows You to Retrieve All Contacts in a Xero Organisation

```csharp
AllowsYouToRetrieveAllContactsInAXeroOrganisationAsync(
    string mWhere,
    string order,
    string iDs,
    string page,
    string includeArchived,
    string ifModifiedSince,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `mWhere` | `string` | Query, Required | Filter by an any element |
| `order` | `string` | Query, Required | Order by an any element |
| `iDs` | `string` | Query, Required | Filter by a comma separated list of ContactIDs. Allows you to retrieve a specific set of contacts in a single call. |
| `page` | `string` | Query, Required | e.g. page=1 - Up to 100 contacts will be returned in a single API call. |
| `includeArchived` | `string` | Query, Required | e.g. includeArchived=true - Contacts with a status of ARCHIVED will be included in the response |
| `ifModifiedSince` | `string` | Header, Required | Only records created or modified since this timestamp will be returned |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string mWhere = "<string>";
string order = "<string>";
string iDs = "<uuid>,<uuid>";
string page = "<integer>";
string includeArchived = "<boolean>";
string ifModifiedSince = "<dateTime>";
string xeroTenantId = "<string>";
try
{
    string result = await contactsController.AllowsYouToRetrieveAllContactsInAXeroOrganisationAsync(
        mWhere,
        order,
        iDs,
        page,
        includeArchived,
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
"\"{ \\\"Id\\\": \\\"04e93d48-e72f-4775-b7dd-15a041fab972\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Xero API Partner\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1551399323399)\\\\/\\\", \\\"Contacts\\\": [ { \\\"ContactID\\\": \\\"5cc8cf28-567e-4d43-b287-687cfcaec47c\\\", \\\"ContactStatus\\\": \\\"ACTIVE\\\", \\\"Name\\\": \\\"Katherine Warren\\\", \\\"FirstName\\\": \\\"Katherine\\\", \\\"LastName\\\": \\\"Warren\\\", \\\"EmailAddress\\\": \\\"kat.warren@clampett.com\\\", \\\"BankAccountDetails\\\": \\\"\\\", \\\"Addresses\\\": [ { \\\"AddressType\\\": \\\"STREET\\\", \\\"City\\\": \\\"\\\", \\\"Region\\\": \\\"\\\", \\\"PostalCode\\\": \\\"\\\", \\\"Country\\\": \\\"\\\" }, { \\\"AddressType\\\": \\\"POBOX\\\", \\\"AddressLine1\\\": \\\"\\\", \\\"AddressLine2\\\": \\\"\\\", \\\"AddressLine3\\\": \\\"\\\", \\\"AddressLine4\\\": \\\"\\\", \\\"City\\\": \\\"Palo Alto\\\", \\\"Region\\\": \\\"CA\\\", \\\"PostalCode\\\": \\\"94020\\\", \\\"Country\\\": \\\"United States\\\" } ], \\\"Phones\\\": [ { \\\"PhoneType\\\": \\\"DDI\\\", \\\"PhoneNumber\\\": \\\"\\\", \\\"PhoneAreaCode\\\": \\\"\\\", \\\"PhoneCountryCode\\\": \\\"\\\" }, { \\\"PhoneType\\\": \\\"DEFAULT\\\", \\\"PhoneNumber\\\": \\\"847-1294\\\", \\\"PhoneAreaCode\\\": \\\"(626)\\\", \\\"PhoneCountryCode\\\": \\\"\\\" }, { \\\"PhoneType\\\": \\\"FAX\\\", \\\"PhoneNumber\\\": \\\"\\\", \\\"PhoneAreaCode\\\": \\\"\\\", \\\"PhoneCountryCode\\\": \\\"\\\" }, { \\\"PhoneType\\\": \\\"MOBILE\\\", \\\"PhoneNumber\\\": \\\"\\\", \\\"PhoneAreaCode\\\": \\\"\\\", \\\"PhoneCountryCode\\\": \\\"\\\" } ], \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1503348544227+0000)\\\\/\\\", \\\"ContactGroups\\\": [], \\\"IsSupplier\\\": true, \\\"IsCustomer\\\": true, \\\"Balances\\\": { \\\"AccountsReceivable\\\": { \\\"Outstanding\\\": 760.00, \\\"Overdue\\\": 920.00 }, \\\"AccountsPayable\\\": { \\\"Outstanding\\\": 231.60, \\\"Overdue\\\": 360.00 } }, \\\"ContactPersons\\\": [], \\\"HasAttachments\\\": false, \\\"HasValidationErrors\\\": false }, { \\\"ContactID\\\": \\\"3ec601ad-eddc-4ccb-a8ac-736e88293b1b\\\", \\\"ContactStatus\\\": \\\"ACTIVE\\\", \\\"Name\\\": \\\"Lisa Parker\\\", \\\"FirstName\\\": \\\"Lisa\\\", \\\"LastName\\\": \\\"Parker\\\", \\\"EmailAddress\\\": \\\"lparker@parkerandco.com\\\", \\\"BankAccountDetails\\\": \\\"\\\", \\\"Addresses\\\": [ { \\\"AddressType\\\": \\\"STREET\\\", \\\"City\\\": \\\"\\\", \\\"Region\\\": \\\"\\\", \\\"PostalCode\\\": \\\"\\\", \\\"Country\\\": \\\"\\\" }, { \\\"AddressType\\\": \\\"POBOX\\\", \\\"AddressLine1\\\": \\\"\\\", \\\"AddressLine2\\\": \\\"\\\", \\\"AddressLine3\\\": \\\"\\\", \\\"AddressLine4\\\": \\\"\\\", \\\"City\\\": \\\"Anchorage\\\", \\\"Region\\\": \\\"AK\\\", \\\"PostalCode\\\": \\\"99501\\\", \\\"Country\\\": \\\"United States\\\" } ], \\\"Phones\\\": [ { \\\"PhoneType\\\": \\\"DDI\\\", \\\"PhoneNumber\\\": \\\"\\\", \\\"PhoneAreaCode\\\": \\\"\\\", \\\"PhoneCountryCode\\\": \\\"\\\" }, { \\\"PhoneType\\\": \\\"DEFAULT\\\", \\\"PhoneNumber\\\": \\\"266-3583\\\", \\\"PhoneAreaCode\\\": \\\"(510)\\\", \\\"PhoneCountryCode\\\": \\\"\\\" }, { \\\"PhoneType\\\": \\\"FAX\\\", \\\"PhoneNumber\\\": \\\"\\\", \\\"PhoneAreaCode\\\": \\\"\\\", \\\"PhoneCountryCode\\\": \\\"\\\" }, { \\\"PhoneType\\\": \\\"MOBILE\\\", \\\"PhoneNumber\\\": \\\"\\\", \\\"PhoneAreaCode\\\": \\\"\\\", \\\"PhoneCountryCode\\\": \\\"\\\" } ], \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1503348546760+0000)\\\\/\\\", \\\"ContactGroups\\\": [], \\\"IsSupplier\\\": false, \\\"IsCustomer\\\": false, \\\"ContactPersons\\\": [], \\\"HasAttachments\\\": false, \\\"HasValidationErrors\\\": false } ] }\""
```


# Allows You to Create a Multiple Contacts Bulk in a Xero Organisation

```csharp
AllowsYouToCreateAMultipleContactsBulkInAXeroOrganisationAsync(
    bool summarizeErrors,
    string xeroTenantId,
    Models.AllowsYouToCreateAMultipleContactsBulkInAXeroOrganisationRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `summarizeErrors` | `bool` | Query, Required | If false return 200 OK and mix of successfully created objects and any with validation errors |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | [`AllowsYouToCreateAMultipleContactsBulkInAXeroOrganisationRequest`](../../doc/models/allows-you-to-create-a-multiple-contacts-bulk-in-a-xero-organisation-request.md) | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
bool summarizeErrors = false;
string xeroTenantId = "<string>";
AllowsYouToCreateAMultipleContactsBulkInAXeroOrganisationRequest body = new AllowsYouToCreateAMultipleContactsBulkInAXeroOrganisationRequest
{
    Contacts = new List<Contact4>
    {
        new Contact4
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
        new Contact4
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
    },
};

try
{
    string result = await contactsController.AllowsYouToCreateAMultipleContactsBulkInAXeroOrganisationAsync(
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
"\"{ \\\"Id\\\": \\\"e997d6d7-6dad-4458-beb8-d9c1bf7f2edf\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Xero API Partner\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1551399321121)\\\\/\\\", \\\"Contacts\\\": [ { \\\"ContactID\\\": \\\"3ff6d40c-af9a-40a3-89ce-3c1556a25591\\\", \\\"ContactStatus\\\": \\\"ACTIVE\\\", \\\"Name\\\": \\\"Foo9987\\\", \\\"EmailAddress\\\": \\\"sid32476@blah.com\\\", \\\"BankAccountDetails\\\": \\\"\\\", \\\"Addresses\\\": [ { \\\"AddressType\\\": \\\"STREET\\\", \\\"City\\\": \\\"\\\", \\\"Region\\\": \\\"\\\", \\\"PostalCode\\\": \\\"\\\", \\\"Country\\\": \\\"\\\" }, { \\\"AddressType\\\": \\\"POBOX\\\", \\\"City\\\": \\\"\\\", \\\"Region\\\": \\\"\\\", \\\"PostalCode\\\": \\\"\\\", \\\"Country\\\": \\\"\\\" } ], \\\"Phones\\\": [ { \\\"PhoneType\\\": \\\"DEFAULT\\\", \\\"PhoneNumber\\\": \\\"\\\", \\\"PhoneAreaCode\\\": \\\"\\\", \\\"PhoneCountryCode\\\": \\\"\\\" }, { \\\"PhoneType\\\": \\\"DDI\\\", \\\"PhoneNumber\\\": \\\"\\\", \\\"PhoneAreaCode\\\": \\\"\\\", \\\"PhoneCountryCode\\\": \\\"\\\" }, { \\\"PhoneType\\\": \\\"FAX\\\", \\\"PhoneNumber\\\": \\\"\\\", \\\"PhoneAreaCode\\\": \\\"\\\", \\\"PhoneCountryCode\\\": \\\"\\\" }, { \\\"PhoneType\\\": \\\"MOBILE\\\", \\\"PhoneNumber\\\": \\\"555-1212\\\", \\\"PhoneAreaCode\\\": \\\"415\\\", \\\"PhoneCountryCode\\\": \\\"\\\" } ], \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1551399321043+0000)\\\\/\\\", \\\"ContactGroups\\\": [], \\\"IsSupplier\\\": false, \\\"IsCustomer\\\": false, \\\"SalesTrackingCategories\\\": [], \\\"PurchasesTrackingCategories\\\": [], \\\"PaymentTerms\\\": { \\\"Bills\\\": { \\\"Day\\\": 15, \\\"Type\\\": \\\"OFCURRENTMONTH\\\" }, \\\"Sales\\\": { \\\"Day\\\": 10, \\\"Type\\\": \\\"DAYSAFTERBILLMONTH\\\" } }, \\\"ContactPersons\\\": [], \\\"HasValidationErrors\\\": false } ] }\""
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | `ApiException` |


# Allows You to Update or Create One or More Contacts in a Xero Organisation

```csharp
AllowsYouToUpdateORCreateOneOrMoreContactsInAXeroOrganisationAsync(
    bool summarizeErrors,
    string xeroTenantId,
    Models.AllowsYouToUpdateORCreateOneOrMoreContactsInAXeroOrganisationRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `summarizeErrors` | `bool` | Query, Required | If false return 200 OK and mix of successfully created objects and any with validation errors |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | [`AllowsYouToUpdateORCreateOneOrMoreContactsInAXeroOrganisationRequest`](../../doc/models/allows-you-to-update-or-create-one-or-more-contacts-in-a-xero-organisation-request.md) | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
bool summarizeErrors = false;
string xeroTenantId = "<string>";
AllowsYouToUpdateORCreateOneOrMoreContactsInAXeroOrganisationRequest body = new AllowsYouToUpdateORCreateOneOrMoreContactsInAXeroOrganisationRequest
{
    Contacts = new List<Contact4>
    {
        new Contact4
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
        new Contact4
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
    },
};

try
{
    string result = await contactsController.AllowsYouToUpdateORCreateOneOrMoreContactsInAXeroOrganisationAsync(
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
"\"{ \\\"Id\\\": \\\"e997d6d7-6dad-4458-beb8-d9c1bf7f2edf\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Xero API Partner\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1551399321121)\\\\/\\\", \\\"Contacts\\\": [ { \\\"ContactID\\\": \\\"00000000-0000-0000-0000-000000000000\\\", \\\"ContactStatus\\\": \\\"ACTIVE\\\", \\\"Name\\\": \\\"Bruce Banner\\\", \\\"EmailAddress\\\": \\\"bruce@banner.com\\\", \\\"BankAccountDetails\\\": \\\"\\\", \\\"Addresses\\\": [ { \\\"AddressType\\\": \\\"STREET\\\", \\\"City\\\": \\\"\\\", \\\"Region\\\": \\\"\\\", \\\"PostalCode\\\": \\\"\\\", \\\"Country\\\": \\\"\\\" }, { \\\"AddressType\\\": \\\"POBOX\\\", \\\"City\\\": \\\"\\\", \\\"Region\\\": \\\"\\\", \\\"PostalCode\\\": \\\"\\\", \\\"Country\\\": \\\"\\\" } ], \\\"Phones\\\": [ { \\\"PhoneType\\\": \\\"DEFAULT\\\", \\\"PhoneNumber\\\": \\\"\\\", \\\"PhoneAreaCode\\\": \\\"\\\", \\\"PhoneCountryCode\\\": \\\"\\\" }, { \\\"PhoneType\\\": \\\"DDI\\\", \\\"PhoneNumber\\\": \\\"\\\", \\\"PhoneAreaCode\\\": \\\"\\\", \\\"PhoneCountryCode\\\": \\\"\\\" }, { \\\"PhoneType\\\": \\\"FAX\\\", \\\"PhoneNumber\\\": \\\"\\\", \\\"PhoneAreaCode\\\": \\\"\\\", \\\"PhoneCountryCode\\\": \\\"\\\" }, { \\\"PhoneType\\\": \\\"MOBILE\\\", \\\"PhoneNumber\\\": \\\"555-1212\\\", \\\"PhoneAreaCode\\\": \\\"415\\\", \\\"PhoneCountryCode\\\": \\\"\\\" } ], \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1551399321043+0000)\\\\/\\\", \\\"ContactGroups\\\": [], \\\"IsSupplier\\\": false, \\\"IsCustomer\\\": false, \\\"SalesTrackingCategories\\\": [], \\\"PurchasesTrackingCategories\\\": [], \\\"PaymentTerms\\\": { \\\"Bills\\\": { \\\"Day\\\": 15, \\\"Type\\\": \\\"OFCURRENTMONTH\\\" }, \\\"Sales\\\": { \\\"Day\\\": 10, \\\"Type\\\": \\\"DAYSAFTERBILLMONTH\\\" } }, \\\"ContactPersons\\\": [], \\\"HasValidationErrors\\\": false } ] }\""
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | `ApiException` |


# Allows You to Retrieve a Single Contact by Contact Number in a Xero Organisation

```csharp
AllowsYouToRetrieveASingleContactByContactNumberInAXeroOrganisationAsync(
    string contactNumber,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `contactNumber` | `string` | Template, Required | (Required) This field is read only on the Xero contact screen, used to identify contacts in external systems (max length = 50). |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string contactNumber = "<string>";
string xeroTenantId = "<string>";
try
{
    string result = await contactsController.AllowsYouToRetrieveASingleContactByContactNumberInAXeroOrganisationAsync(
        contactNumber,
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
"\"{ \\\"Id\\\": \\\"5c83b115-a6e8-4f2a-877f-ba63d009235b\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Xero API Partner\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1551462703288)\\\\/\\\", \\\"Contacts\\\": [ { \\\"ContactID\\\": \\\"8138a266-fb42-49b2-a104-014b7045753d\\\", \\\"ContactNumber\\\": \\\"SB2\\\", \\\"AccountNumber\\\": \\\"1234567\\\", \\\"ContactStatus\\\": \\\"ACTIVE\\\", \\\"Name\\\": \\\"Acme Parts Co.\\\", \\\"FirstName\\\": \\\"Blake\\\", \\\"LastName\\\": \\\"Kohler\\\", \\\"EmailAddress\\\": \\\"bk@krave.co\\\", \\\"SkypeUserName\\\": \\\"blake\\\", \\\"BankAccountDetails\\\": \\\"12334567\\\", \\\"TaxNumber\\\": \\\"123-22-3456\\\", \\\"AccountsReceivableTaxType\\\": \\\"TAX003\\\", \\\"AccountsPayableTaxType\\\": \\\"TAX022\\\", \\\"Addresses\\\": [ { \\\"AddressType\\\": \\\"STREET\\\", \\\"AddressLine1\\\": \\\"123 Fake Street\\\", \\\"City\\\": \\\"Vancouver\\\", \\\"Region\\\": \\\"British Columbia\\\", \\\"PostalCode\\\": \\\"V6B 2T4\\\", \\\"Country\\\": \\\"\\\", \\\"AttentionTo\\\": \\\"\\\" }, { \\\"AddressType\\\": \\\"POBOX\\\", \\\"AddressLine1\\\": \\\"1234 Fake Street\\\", \\\"City\\\": \\\"Vancouver\\\", \\\"Region\\\": \\\"British Columbia\\\", \\\"PostalCode\\\": \\\"V6B 2T4\\\", \\\"Country\\\": \\\"\\\", \\\"AttentionTo\\\": \\\"Blake\\\" } ], \\\"Phones\\\": [ { \\\"PhoneType\\\": \\\"DDI\\\", \\\"PhoneNumber\\\": \\\"489-44493\\\", \\\"PhoneAreaCode\\\": \\\"345\\\", \\\"PhoneCountryCode\\\": \\\"4\\\" }, { \\\"PhoneType\\\": \\\"DEFAULT\\\", \\\"PhoneNumber\\\": \\\"408-0914\\\", \\\"PhoneAreaCode\\\": \\\"604\\\", \\\"PhoneCountryCode\\\": \\\"1\\\" }, { \\\"PhoneType\\\": \\\"FAX\\\", \\\"PhoneNumber\\\": \\\"123-9933\\\", \\\"PhoneAreaCode\\\": \\\"123\\\", \\\"PhoneCountryCode\\\": \\\"2\\\" }, { \\\"PhoneType\\\": \\\"MOBILE\\\", \\\"PhoneNumber\\\": \\\"999-44\\\", \\\"PhoneAreaCode\\\": \\\"234\\\", \\\"PhoneCountryCode\\\": \\\"3\\\" } ], \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1551459777193+0000)\\\\/\\\", \\\"ContactGroups\\\": [], \\\"IsSupplier\\\": true, \\\"IsCustomer\\\": true, \\\"DefaultCurrency\\\": \\\"USD\\\", \\\"Discount\\\": 13.00, \\\"Website\\\": \\\"http://www.google.com\\\", \\\"BrandingTheme\\\": { \\\"BrandingThemeID\\\": \\\"dabc7637-62c1-4941-8a6e-ee44fa5090e7\\\", \\\"Name\\\": \\\"Standard\\\" }, \\\"PurchasesDefaultAccountCode\\\": \\\"660\\\", \\\"SalesDefaultAccountCode\\\": \\\"002\\\", \\\"BatchPayments\\\": { \\\"BankAccountNumber\\\": \\\"12334567\\\", \\\"BankAccountName\\\": \\\"Citi Bank\\\", \\\"Details\\\": \\\"biz checking\\\", \\\"Code\\\": \\\"\\\", \\\"Reference\\\": \\\"\\\" }, \\\"Balances\\\": { \\\"AccountsReceivable\\\": { \\\"Outstanding\\\": 118.90, \\\"Overdue\\\": 136.90 }, \\\"AccountsPayable\\\": { \\\"Outstanding\\\": -43.60, \\\"Overdue\\\": 40.00 } }, \\\"PaymentTerms\\\": { \\\"Bills\\\": { \\\"Day\\\": 12, \\\"Type\\\": \\\"OFFOLLOWINGMONTH\\\" }, \\\"Sales\\\": { \\\"Day\\\": 14, \\\"Type\\\": \\\"OFCURRENTMONTH\\\" } }, \\\"ContactPersons\\\": [ { \\\"FirstName\\\": \\\"Sue\\\", \\\"LastName\\\": \\\"Johnson\\\", \\\"EmailAddress\\\": \\\"sue.johnson@krave.com\\\", \\\"IncludeInEmails\\\": true } ], \\\"HasAttachments\\\": true, \\\"Attachments\\\": [ { \\\"AttachmentID\\\": \\\"04e0a3e3-b116-456a-9f32-9706f0d33afa\\\", \\\"FileName\\\": \\\"sample5.jpg\\\", \\\"Url\\\": \\\"https://api.xero.com/api.xro/2.0/contact/8138a266-fb42-49b2-a104-014b7045753d/Attachments/sample5.jpg\\\", \\\"MimeType\\\": \\\"image/jpg\\\", \\\"ContentLength\\\": 2878711 } ], \\\"HasValidationErrors\\\": false } ] }\""
```


# Allows You to Add Contacts to a Contact Group

```csharp
AllowsYouToAddContactsToAContactGroupAsync(
    string contactGroupID,
    string xeroTenantId,
    Models.AllowsYouToAddContactsToAContactGroupRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `contactGroupID` | `string` | Template, Required | (Required) Unique identifier for a Contact Group |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | [`AllowsYouToAddContactsToAContactGroupRequest`](../../doc/models/allows-you-to-add-contacts-to-a-contact-group-request.md) | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
string contactGroupID = "<uuid>";
string xeroTenantId = "<string>";
AllowsYouToAddContactsToAContactGroupRequest body = new AllowsYouToAddContactsToAContactGroupRequest
{
    Contacts = new List<Contact4>
    {
        new Contact4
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
        new Contact4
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
    },
};

try
{
    string result = await contactsController.AllowsYouToAddContactsToAContactGroupAsync(
        contactGroupID,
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
"\"{ \\\"Id\\\": \\\"99db8024-6895-45c8-a1b5-54805aa8689c\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1551747495785)\\\\/\\\", \\\"Contacts\\\": [ { \\\"ContactID\\\": \\\"a3675fc4-f8dd-4f03-ba5b-f1870566bcd7\\\", \\\"Addresses\\\": [], \\\"Phones\\\": [], \\\"ContactGroups\\\": [], \\\"ContactPersons\\\": [], \\\"HasValidationErrors\\\": false, \\\"ValidationErrors\\\": [] }, { \\\"ContactID\\\": \\\"4e1753b9-018a-4775-b6aa-1bc7871cfee3\\\", \\\"Addresses\\\": [], \\\"Phones\\\": [], \\\"ContactGroups\\\": [], \\\"ContactPersons\\\": [], \\\"HasValidationErrors\\\": false, \\\"ValidationErrors\\\": [] } ] }\""
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`AFailedRequestDueToValidationErrorException`](../../doc/models/a-failed-request-due-to-validation-error-exception.md) |


# Allows You to Delete All Contacts From a Contact Group

```csharp
AllowsYouToDeleteAllContactsFromAContactGroupAsync(
    string contactGroupID,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `contactGroupID` | `string` | Template, Required | (Required) Unique identifier for a Contact Group |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<dynamic>`

## Example Usage

```csharp
string contactGroupID = "<uuid>";
string xeroTenantId = "<string>";
try
{
    dynamic result = await contactsController.AllowsYouToDeleteAllContactsFromAContactGroupAsync(
        contactGroupID,
        xeroTenantId
    );
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```


# Allows You to Delete a Specific Contact From a Contact Group

```csharp
AllowsYouToDeleteASpecificContactFromAContactGroupAsync(
    string contactGroupID,
    string contactID,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `contactGroupID` | `string` | Template, Required | (Required) Unique identifier for a Contact Group |
| `contactID` | `string` | Template, Required | (Required) Unique identifier for a Contact |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<dynamic>`

## Example Usage

```csharp
string contactGroupID = "<uuid>";
string contactID = "<uuid>";
string xeroTenantId = "<string>";
try
{
    dynamic result = await contactsController.AllowsYouToDeleteASpecificContactFromAContactGroupAsync(
        contactGroupID,
        contactID,
        xeroTenantId
    );
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`AFailedRequestDueToValidationErrorException`](../../doc/models/a-failed-request-due-to-validation-error-exception.md) |

