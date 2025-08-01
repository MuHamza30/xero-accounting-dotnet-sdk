# Contact ID

```csharp
ContactIDController contactIDController = client.ContactIDController;
```

## Class Name

`ContactIDController`

## Methods

* [Allows You to Retrieve a Single Contacts in a Xero Organisation](../../doc/controllers/contact-id.md#allows-you-to-retrieve-a-single-contacts-in-a-xero-organisation)
* [Update Contact](../../doc/controllers/contact-id.md#update-contact)
* [Allows You to Retrieve CIS Settings for a Contact in a Xero Organisation](../../doc/controllers/contact-id.md#allows-you-to-retrieve-cis-settings-for-a-contact-in-a-xero-organisation)


# Allows You to Retrieve a Single Contacts in a Xero Organisation

```csharp
AllowsYouToRetrieveASingleContactsInAXeroOrganisationAsync(
    string contactID,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `contactID` | `string` | Template, Required | (Required) Unique identifier for a Contact |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string contactID = "<uuid>";
string xeroTenantId = "<string>";
try
{
    string result = await contactIDController.AllowsYouToRetrieveASingleContactsInAXeroOrganisationAsync(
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

## Example Response

```
"\"{ \\\"Id\\\": \\\"5c83b115-a6e8-4f2a-877f-ba63d009235b\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Xero API Partner\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1551462703288)\\\\/\\\", \\\"Contacts\\\": [ { \\\"ContactID\\\": \\\"8138a266-fb42-49b2-a104-014b7045753d\\\", \\\"ContactNumber\\\": \\\"SB2\\\", \\\"AccountNumber\\\": \\\"1234567\\\", \\\"ContactStatus\\\": \\\"ACTIVE\\\", \\\"Name\\\": \\\"Acme Parts Co.\\\", \\\"FirstName\\\": \\\"Blake\\\", \\\"LastName\\\": \\\"Kohler\\\", \\\"EmailAddress\\\": \\\"bk@krave.co\\\", \\\"SkypeUserName\\\": \\\"blake\\\", \\\"BankAccountDetails\\\": \\\"12334567\\\", \\\"TaxNumber\\\": \\\"123-22-3456\\\", \\\"AccountsReceivableTaxType\\\": \\\"TAX003\\\", \\\"AccountsPayableTaxType\\\": \\\"TAX022\\\", \\\"Addresses\\\": [ { \\\"AddressType\\\": \\\"STREET\\\", \\\"AddressLine1\\\": \\\"123 Fake Street\\\", \\\"City\\\": \\\"Vancouver\\\", \\\"Region\\\": \\\"British Columbia\\\", \\\"PostalCode\\\": \\\"V6B 2T4\\\", \\\"Country\\\": \\\"\\\", \\\"AttentionTo\\\": \\\"\\\" }, { \\\"AddressType\\\": \\\"POBOX\\\", \\\"AddressLine1\\\": \\\"1234 Fake Street\\\", \\\"City\\\": \\\"Vancouver\\\", \\\"Region\\\": \\\"British Columbia\\\", \\\"PostalCode\\\": \\\"V6B 2T4\\\", \\\"Country\\\": \\\"\\\", \\\"AttentionTo\\\": \\\"Blake\\\" } ], \\\"Phones\\\": [ { \\\"PhoneType\\\": \\\"DDI\\\", \\\"PhoneNumber\\\": \\\"489-44493\\\", \\\"PhoneAreaCode\\\": \\\"345\\\", \\\"PhoneCountryCode\\\": \\\"4\\\" }, { \\\"PhoneType\\\": \\\"DEFAULT\\\", \\\"PhoneNumber\\\": \\\"408-0914\\\", \\\"PhoneAreaCode\\\": \\\"604\\\", \\\"PhoneCountryCode\\\": \\\"1\\\" }, { \\\"PhoneType\\\": \\\"FAX\\\", \\\"PhoneNumber\\\": \\\"123-9933\\\", \\\"PhoneAreaCode\\\": \\\"123\\\", \\\"PhoneCountryCode\\\": \\\"2\\\" }, { \\\"PhoneType\\\": \\\"MOBILE\\\", \\\"PhoneNumber\\\": \\\"999-44\\\", \\\"PhoneAreaCode\\\": \\\"234\\\", \\\"PhoneCountryCode\\\": \\\"3\\\" } ], \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1551459777193+0000)\\\\/\\\", \\\"ContactGroups\\\": [], \\\"IsSupplier\\\": true, \\\"IsCustomer\\\": true, \\\"DefaultCurrency\\\": \\\"USD\\\", \\\"Discount\\\": 13.00, \\\"Website\\\": \\\"http://www.google.com\\\", \\\"BrandingTheme\\\": { \\\"BrandingThemeID\\\": \\\"dabc7637-62c1-4941-8a6e-ee44fa5090e7\\\", \\\"Name\\\": \\\"Standard\\\" }, \\\"PurchasesDefaultAccountCode\\\": \\\"660\\\", \\\"SalesDefaultAccountCode\\\": \\\"002\\\", \\\"BatchPayments\\\": { \\\"BankAccountNumber\\\": \\\"12334567\\\", \\\"BankAccountName\\\": \\\"Citi Bank\\\", \\\"Details\\\": \\\"biz checking\\\", \\\"Code\\\": \\\"\\\", \\\"Reference\\\": \\\"\\\" }, \\\"Balances\\\": { \\\"AccountsReceivable\\\": { \\\"Outstanding\\\": 118.90, \\\"Overdue\\\": 136.90 }, \\\"AccountsPayable\\\": { \\\"Outstanding\\\": -43.60, \\\"Overdue\\\": 40.00 } }, \\\"PaymentTerms\\\": { \\\"Bills\\\": { \\\"Day\\\": 12, \\\"Type\\\": \\\"OFFOLLOWINGMONTH\\\" }, \\\"Sales\\\": { \\\"Day\\\": 14, \\\"Type\\\": \\\"OFCURRENTMONTH\\\" } }, \\\"ContactPersons\\\": [ { \\\"FirstName\\\": \\\"Sue\\\", \\\"LastName\\\": \\\"Johnson\\\", \\\"EmailAddress\\\": \\\"sue.johnson@krave.com\\\", \\\"IncludeInEmails\\\": true } ], \\\"HasAttachments\\\": true, \\\"Attachments\\\": [ { \\\"AttachmentID\\\": \\\"04e0a3e3-b116-456a-9f32-9706f0d33afa\\\", \\\"FileName\\\": \\\"sample5.jpg\\\", \\\"Url\\\": \\\"https://api.xero.com/api.xro/2.0/contact/8138a266-fb42-49b2-a104-014b7045753d/Attachments/sample5.jpg\\\", \\\"MimeType\\\": \\\"image/jpg\\\", \\\"ContentLength\\\": 2878711 } ], \\\"HasValidationErrors\\\": false } ] }\""
```


# Update Contact

```csharp
UpdateContactAsync(
    string contactID,
    string xeroTenantId,
    Models.UpdateContactRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `contactID` | `string` | Template, Required | (Required) Unique identifier for a Contact |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | [`UpdateContactRequest`](../../doc/models/update-contact-request.md) | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
string contactID = "<uuid>";
string xeroTenantId = "<string>";
UpdateContactRequest body = new UpdateContactRequest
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
    string result = await contactIDController.UpdateContactAsync(
        contactID,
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
"\"{ \\\"Id\\\": \\\"4166b727-c3f0-4881-acd0-d4f7c0e8fcda\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Xero API Partner\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1551400031795)\\\\/\\\", \\\"Contacts\\\": [ { \\\"ContactID\\\": \\\"d5be01fb-b09f-4c3a-9c67-e10c2a03412c\\\", \\\"ContactStatus\\\": \\\"ACTIVE\\\", \\\"Name\\\": \\\"FooBar\\\", \\\"EmailAddress\\\": \\\"sid30680@blah.com\\\", \\\"BankAccountDetails\\\": \\\"\\\", \\\"Addresses\\\": [ { \\\"AddressType\\\": \\\"STREET\\\", \\\"City\\\": \\\"\\\", \\\"Region\\\": \\\"\\\", \\\"PostalCode\\\": \\\"\\\", \\\"Country\\\": \\\"\\\" }, { \\\"AddressType\\\": \\\"POBOX\\\", \\\"City\\\": \\\"\\\", \\\"Region\\\": \\\"\\\", \\\"PostalCode\\\": \\\"\\\", \\\"Country\\\": \\\"\\\" } ], \\\"Phones\\\": [ { \\\"PhoneType\\\": \\\"DEFAULT\\\", \\\"PhoneNumber\\\": \\\"\\\", \\\"PhoneAreaCode\\\": \\\"\\\", \\\"PhoneCountryCode\\\": \\\"\\\" }, { \\\"PhoneType\\\": \\\"DDI\\\", \\\"PhoneNumber\\\": \\\"\\\", \\\"PhoneAreaCode\\\": \\\"\\\", \\\"PhoneCountryCode\\\": \\\"\\\" }, { \\\"PhoneType\\\": \\\"FAX\\\", \\\"PhoneNumber\\\": \\\"\\\", \\\"PhoneAreaCode\\\": \\\"\\\", \\\"PhoneCountryCode\\\": \\\"\\\" }, { \\\"PhoneType\\\": \\\"MOBILE\\\", \\\"PhoneNumber\\\": \\\"555-1212\\\", \\\"PhoneAreaCode\\\": \\\"415\\\", \\\"PhoneCountryCode\\\": \\\"\\\" } ], \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1551400031763+0000)\\\\/\\\", \\\"ContactGroups\\\": [], \\\"IsSupplier\\\": false, \\\"IsCustomer\\\": false, \\\"SalesTrackingCategories\\\": [], \\\"PurchasesTrackingCategories\\\": [], \\\"PaymentTerms\\\": { \\\"Bills\\\": { \\\"Day\\\": 15, \\\"Type\\\": \\\"OFCURRENTMONTH\\\" }, \\\"Sales\\\": { \\\"Day\\\": 10, \\\"Type\\\": \\\"DAYSAFTERBILLMONTH\\\" } }, \\\"ContactPersons\\\": [], \\\"HasValidationErrors\\\": false } ] }\""
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`AFailedRequestDueToValidationErrorException`](../../doc/models/a-failed-request-due-to-validation-error-exception.md) |


# Allows You to Retrieve CIS Settings for a Contact in a Xero Organisation

```csharp
AllowsYouToRetrieveCISSettingsForAContactInAXeroOrganisationAsync(
    string contactID,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `contactID` | `string` | Template, Required | (Required) Unique identifier for a Contact |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

[`Task<Models.SuccessReturnResponseOfTypeCISSettingsForASpecificContact>`](../../doc/models/success-return-response-of-type-cis-settings-for-a-specific-contact.md)

## Example Usage

```csharp
string contactID = "<uuid>";
string xeroTenantId = "<string>";
try
{
    SuccessReturnResponseOfTypeCISSettingsForASpecificContact result = await contactIDController.AllowsYouToRetrieveCISSettingsForAContactInAXeroOrganisationAsync(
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

## Example Response *(as JSON)*

```json
{
  "CISSettings": [
    {
      "CISEnabled": false,
      "Rate": -16037896.868392482
    },
    {
      "CISEnabled": true,
      "Rate": -20045066.4385238
    }
  ]
}
```

