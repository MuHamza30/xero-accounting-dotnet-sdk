# Credit Notes

```csharp
CreditNotesController creditNotesController = client.CreditNotesController;
```

## Class Name

`CreditNotesController`

## Methods

* [Allows You to Retrieve Any Credit Notes](../../doc/controllers/credit-notes.md#allows-you-to-retrieve-any-credit-notes)
* [Allows You to Create a Credit Note](../../doc/controllers/credit-notes.md#allows-you-to-create-a-credit-note)
* [Allows You to Update or Create One or More Credit Notes](../../doc/controllers/credit-notes.md#allows-you-to-update-or-create-one-or-more-credit-notes)


# Allows You to Retrieve Any Credit Notes

```csharp
AllowsYouToRetrieveAnyCreditNotesAsync(
    string mWhere,
    string order,
    string page,
    string unitdp,
    string ifModifiedSince,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `mWhere` | `string` | Query, Required | Filter by an any element |
| `order` | `string` | Query, Required | Order by an any element |
| `page` | `string` | Query, Required | e.g. page=1 – Up to 100 credit notes will be returned in a single API call with line items shown for each credit note |
| `unitdp` | `string` | Query, Required | e.g. unitdp=4 – (Unit Decimal Places) You can opt in to use four decimal places for unit amounts |
| `ifModifiedSince` | `string` | Header, Required | Only records created or modified since this timestamp will be returned |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string mWhere = "<string>";
string order = "<string>";
string page = "<integer>";
string unitdp = "<integer>";
string ifModifiedSince = "<dateTime>";
string xeroTenantId = "<string>";
try
{
    string result = await creditNotesController.AllowsYouToRetrieveAnyCreditNotesAsync(
        mWhere,
        order,
        page,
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
"\"{ \\\"Id\\\": \\\"306379b0-3d75-4c77-953a-be08fa0efae8\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1551812506620)\\\\/\\\", \\\"CreditNotes\\\": [ { \\\"CreditNoteID\\\": \\\"249f15fa-f2a7-4acc-8769-0984103f2225\\\", \\\"CreditNoteNumber\\\": \\\"CN-0005\\\", \\\"Payments\\\": [ { \\\"PaymentID\\\": \\\"6b037c9b-2e5d-4905-84d3-eabfb3438242\\\", \\\"Date\\\": \\\"\\\\/Date(1552521600000+0000)\\\\/\\\", \\\"Amount\\\": 2.00, \\\"Reference\\\": \\\"Too much\\\", \\\"CurrencyRate\\\": 1.000000, \\\"HasAccount\\\": false, \\\"HasValidationErrors\\\": false } ], \\\"ID\\\": \\\"249f15fa-f2a7-4acc-8769-0984103f2225\\\", \\\"CurrencyRate\\\": 1.000000, \\\"Type\\\": \\\"ACCRECCREDIT\\\", \\\"Reference\\\": \\\"US Tour\\\", \\\"RemainingCredit\\\": 32.50, \\\"Allocations\\\": [], \\\"HasAttachments\\\": true, \\\"Contact\\\": { \\\"ContactID\\\": \\\"430fa14a-f945-44d3-9f97-5df5e28441b8\\\", \\\"Name\\\": \\\"Liam Gallagher\\\", \\\"Addresses\\\": [], \\\"Phones\\\": [], \\\"ContactGroups\\\": [], \\\"ContactPersons\\\": [], \\\"HasValidationErrors\\\": false }, \\\"DateString\\\": \\\"2019-03-05T00:00:00\\\", \\\"Date\\\": \\\"\\\\/Date(1551744000000+0000)\\\\/\\\", \\\"Status\\\": \\\"AUTHORISED\\\", \\\"LineAmountTypes\\\": \\\"Exclusive\\\", \\\"LineItems\\\": [], \\\"SubTotal\\\": 30.00, \\\"TotalTax\\\": 4.50, \\\"Total\\\": 34.50, \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1551812346157+0000)\\\\/\\\", \\\"CurrencyCode\\\": \\\"NZD\\\" }, { \\\"CreditNoteID\\\": \\\"f8021bd2-9a6a-4c19-8477-163da0b9290f\\\", \\\"CreditNoteNumber\\\": \\\"\\\", \\\"Payments\\\": [], \\\"ID\\\": \\\"f8021bd2-9a6a-4c19-8477-163da0b9290f\\\", \\\"CurrencyRate\\\": 1.000000, \\\"Type\\\": \\\"ACCPAYCREDIT\\\", \\\"Reference\\\": \\\"\\\", \\\"RemainingCredit\\\": 46.00, \\\"Allocations\\\": [], \\\"HasAttachments\\\": false, \\\"Contact\\\": { \\\"ContactID\\\": \\\"430fa14a-f945-44d3-9f97-5df5e28441b8\\\", \\\"Name\\\": \\\"Liam Gallagher\\\", \\\"Addresses\\\": [], \\\"Phones\\\": [], \\\"ContactGroups\\\": [], \\\"ContactPersons\\\": [], \\\"HasValidationErrors\\\": false }, \\\"DateString\\\": \\\"2019-01-05T00:00:00\\\", \\\"Date\\\": \\\"\\\\/Date(1546646400000+0000)\\\\/\\\", \\\"Status\\\": \\\"DRAFT\\\", \\\"LineAmountTypes\\\": \\\"Exclusive\\\", \\\"LineItems\\\": [], \\\"SubTotal\\\": 40.00, \\\"TotalTax\\\": 6.00, \\\"Total\\\": 46.00, \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1551812506153+0000)\\\\/\\\", \\\"CurrencyCode\\\": \\\"NZD\\\" } ] }\""
```


# Allows You to Create a Credit Note

```csharp
AllowsYouToCreateACreditNoteAsync(
    bool summarizeErrors,
    string unitdp,
    string xeroTenantId,
    Models.AllowsYouToCreateACreditNoteRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `summarizeErrors` | `bool` | Query, Required | If false return 200 OK and mix of successfully created objects and any with validation errors |
| `unitdp` | `string` | Query, Required | e.g. unitdp=4 – (Unit Decimal Places) You can opt in to use four decimal places for unit amounts |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | [`AllowsYouToCreateACreditNoteRequest`](../../doc/models/allows-you-to-create-a-credit-note-request.md) | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
bool summarizeErrors = false;
string unitdp = "<integer>";
string xeroTenantId = "<string>";
AllowsYouToCreateACreditNoteRequest body = new AllowsYouToCreateACreditNoteRequest
{
    CreditNotes = new List<CreditNote>
    {
        new CreditNote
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
        new CreditNote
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
    },
};

try
{
    string result = await creditNotesController.AllowsYouToCreateACreditNoteAsync(
        summarizeErrors,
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
"\"{ \\\"Id\\\": \\\"5e57a661-42da-4a19-96a0-00405a0e946d\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1551812702713)\\\\/\\\", \\\"CreditNotes\\\": [ { \\\"CreditNoteID\\\": \\\"f9256f04-5a99-4680-acb9-6b4639cc439a\\\", \\\"CreditNoteNumber\\\": \\\"\\\", \\\"Payments\\\": [], \\\"ID\\\": \\\"f9256f04-5a99-4680-acb9-6b4639cc439a\\\", \\\"CurrencyRate\\\": 1.000000, \\\"Type\\\": \\\"ACCPAYCREDIT\\\", \\\"Reference\\\": \\\"\\\", \\\"RemainingCredit\\\": 46.00, \\\"Allocations\\\": [], \\\"Contact\\\": { \\\"ContactID\\\": \\\"430fa14a-f945-44d3-9f97-5df5e28441b8\\\", \\\"ContactStatus\\\": \\\"ACTIVE\\\", \\\"Name\\\": \\\"Liam Gallagher\\\", \\\"FirstName\\\": \\\"Liam\\\", \\\"LastName\\\": \\\"Gallagher\\\", \\\"EmailAddress\\\": \\\"liam@rockstar.com\\\", \\\"BankAccountDetails\\\": \\\"\\\", \\\"Addresses\\\": [ { \\\"AddressType\\\": \\\"STREET\\\", \\\"City\\\": \\\"\\\", \\\"Region\\\": \\\"\\\", \\\"PostalCode\\\": \\\"\\\", \\\"Country\\\": \\\"\\\", \\\"AttentionTo\\\": \\\"\\\" }, { \\\"AddressType\\\": \\\"POBOX\\\", \\\"City\\\": \\\"Anytown\\\", \\\"Region\\\": \\\"NY\\\", \\\"PostalCode\\\": \\\"10101\\\", \\\"Country\\\": \\\"USA\\\", \\\"AttentionTo\\\": \\\"\\\" } ], \\\"Phones\\\": [ { \\\"PhoneType\\\": \\\"DEFAULT\\\", \\\"PhoneNumber\\\": \\\"222-2222\\\", \\\"PhoneAreaCode\\\": \\\"212\\\", \\\"PhoneCountryCode\\\": \\\"\\\" }, { \\\"PhoneType\\\": \\\"DDI\\\", \\\"PhoneNumber\\\": \\\"\\\", \\\"PhoneAreaCode\\\": \\\"\\\", \\\"PhoneCountryCode\\\": \\\"\\\" }, { \\\"PhoneType\\\": \\\"FAX\\\", \\\"PhoneNumber\\\": \\\"333-2233\\\", \\\"PhoneAreaCode\\\": \\\"212\\\", \\\"PhoneCountryCode\\\": \\\"\\\" }, { \\\"PhoneType\\\": \\\"MOBILE\\\", \\\"PhoneNumber\\\": \\\"444-3433\\\", \\\"PhoneAreaCode\\\": \\\"212\\\", \\\"PhoneCountryCode\\\": \\\"\\\" } ], \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1551747281053+0000)\\\\/\\\", \\\"ContactGroups\\\": [], \\\"ContactPersons\\\": [], \\\"HasValidationErrors\\\": false }, \\\"DateString\\\": \\\"2019-01-05T00:00:00\\\", \\\"Date\\\": \\\"\\\\/Date(1546646400000+0000)\\\\/\\\", \\\"Status\\\": \\\"DRAFT\\\", \\\"LineAmountTypes\\\": \\\"Exclusive\\\", \\\"LineItems\\\": [ { \\\"Description\\\": \\\"Foobar\\\", \\\"UnitAmount\\\": 20.00, \\\"TaxType\\\": \\\"INPUT2\\\", \\\"TaxAmount\\\": 6.00, \\\"LineAmount\\\": 40.00, \\\"AccountCode\\\": \\\"400\\\", \\\"Tracking\\\": [], \\\"Quantity\\\": 2.0000, \\\"ValidationErrors\\\": [] } ], \\\"SubTotal\\\": 40.00, \\\"TotalTax\\\": 6.00, \\\"Total\\\": 46.00, \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1551812702650+0000)\\\\/\\\", \\\"CurrencyCode\\\": \\\"NZD\\\", \\\"StatusAttributeString\\\": \\\"OK\\\", \\\"ValidationErrors\\\": [ { \\\"Message\\\": \\\"An existing Credit Note with the specified CreditNoteID could not be found\\\" } ] } ] }\""
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`AFailedRequestDueToValidationErrorException`](../../doc/models/a-failed-request-due-to-validation-error-exception.md) |


# Allows You to Update or Create One or More Credit Notes

```csharp
AllowsYouToUpdateORCreateOneOrMoreCreditNotesAsync(
    bool summarizeErrors,
    string unitdp,
    string xeroTenantId,
    Models.AllowsYouToUpdateORCreateOneOrMoreCreditNotesRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `summarizeErrors` | `bool` | Query, Required | If false return 200 OK and mix of successfully created objects and any with validation errors |
| `unitdp` | `string` | Query, Required | e.g. unitdp=4 – (Unit Decimal Places) You can opt in to use four decimal places for unit amounts |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | [`AllowsYouToUpdateORCreateOneOrMoreCreditNotesRequest`](../../doc/models/allows-you-to-update-or-create-one-or-more-credit-notes-request.md) | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
bool summarizeErrors = false;
string unitdp = "<integer>";
string xeroTenantId = "<string>";
AllowsYouToUpdateORCreateOneOrMoreCreditNotesRequest body = new AllowsYouToUpdateORCreateOneOrMoreCreditNotesRequest
{
    CreditNotes = new List<CreditNote>
    {
        new CreditNote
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
        new CreditNote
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
    },
};

try
{
    string result = await creditNotesController.AllowsYouToUpdateORCreateOneOrMoreCreditNotesAsync(
        summarizeErrors,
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
"\"{ \\\"Id\\\": \\\"5e57a661-42da-4a19-96a0-00405a0e946d\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1551812702713)\\\\/\\\", \\\"CreditNotes\\\": [ { \\\"CreditNoteID\\\": \\\"f9256f04-5a99-4680-acb9-6b4639cc439a\\\", \\\"CreditNoteNumber\\\": \\\"\\\", \\\"Payments\\\": [], \\\"ID\\\": \\\"f9256f04-5a99-4680-acb9-6b4639cc439a\\\", \\\"CurrencyRate\\\": 1.000000, \\\"Type\\\": \\\"ACCPAYCREDIT\\\", \\\"Reference\\\": \\\"\\\", \\\"RemainingCredit\\\": 46.00, \\\"Allocations\\\": [], \\\"Contact\\\": { \\\"ContactID\\\": \\\"430fa14a-f945-44d3-9f97-5df5e28441b8\\\", \\\"ContactStatus\\\": \\\"ACTIVE\\\", \\\"Name\\\": \\\"Liam Gallagher\\\", \\\"FirstName\\\": \\\"Liam\\\", \\\"LastName\\\": \\\"Gallagher\\\", \\\"EmailAddress\\\": \\\"liam@rockstar.com\\\", \\\"BankAccountDetails\\\": \\\"\\\", \\\"Addresses\\\": [ { \\\"AddressType\\\": \\\"STREET\\\", \\\"City\\\": \\\"\\\", \\\"Region\\\": \\\"\\\", \\\"PostalCode\\\": \\\"\\\", \\\"Country\\\": \\\"\\\", \\\"AttentionTo\\\": \\\"\\\" }, { \\\"AddressType\\\": \\\"POBOX\\\", \\\"City\\\": \\\"Anytown\\\", \\\"Region\\\": \\\"NY\\\", \\\"PostalCode\\\": \\\"10101\\\", \\\"Country\\\": \\\"USA\\\", \\\"AttentionTo\\\": \\\"\\\" } ], \\\"Phones\\\": [ { \\\"PhoneType\\\": \\\"DEFAULT\\\", \\\"PhoneNumber\\\": \\\"222-2222\\\", \\\"PhoneAreaCode\\\": \\\"212\\\", \\\"PhoneCountryCode\\\": \\\"\\\" }, { \\\"PhoneType\\\": \\\"DDI\\\", \\\"PhoneNumber\\\": \\\"\\\", \\\"PhoneAreaCode\\\": \\\"\\\", \\\"PhoneCountryCode\\\": \\\"\\\" }, { \\\"PhoneType\\\": \\\"FAX\\\", \\\"PhoneNumber\\\": \\\"333-2233\\\", \\\"PhoneAreaCode\\\": \\\"212\\\", \\\"PhoneCountryCode\\\": \\\"\\\" }, { \\\"PhoneType\\\": \\\"MOBILE\\\", \\\"PhoneNumber\\\": \\\"444-3433\\\", \\\"PhoneAreaCode\\\": \\\"212\\\", \\\"PhoneCountryCode\\\": \\\"\\\" } ], \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1551747281053+0000)\\\\/\\\", \\\"ContactGroups\\\": [], \\\"ContactPersons\\\": [], \\\"HasValidationErrors\\\": false }, \\\"DateString\\\": \\\"2019-01-05T00:00:00\\\", \\\"Date\\\": \\\"\\\\/Date(1546646400000+0000)\\\\/\\\", \\\"Status\\\": \\\"DRAFT\\\", \\\"LineAmountTypes\\\": \\\"Exclusive\\\", \\\"LineItems\\\": [ { \\\"Description\\\": \\\"Foobar\\\", \\\"UnitAmount\\\": 20.00, \\\"TaxType\\\": \\\"INPUT2\\\", \\\"TaxAmount\\\": 6.00, \\\"LineAmount\\\": 40.00, \\\"AccountCode\\\": \\\"400\\\", \\\"Tracking\\\": [], \\\"Quantity\\\": 2.0000, \\\"ValidationErrors\\\": [] } ], \\\"SubTotal\\\": 40.00, \\\"TotalTax\\\": 6.00, \\\"Total\\\": 46.00, \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1551812702650+0000)\\\\/\\\", \\\"CurrencyCode\\\": \\\"NZD\\\", \\\"StatusAttributeString\\\": \\\"OK\\\", \\\"ValidationErrors\\\": [ { \\\"Message\\\": \\\"An existing Credit Note with the specified CreditNoteID could not be found\\\" } ] } ] }\""
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`AFailedRequestDueToValidationErrorException`](../../doc/models/a-failed-request-due-to-validation-error-exception.md) |

