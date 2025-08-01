# Manual Journals

```csharp
ManualJournalsController manualJournalsController = client.ManualJournalsController;
```

## Class Name

`ManualJournalsController`

## Methods

* [Allows You to Retrieve Any Manual Journals](../../doc/controllers/manual-journals.md#allows-you-to-retrieve-any-manual-journals)
* [Allows You to Create One or More Manual Journals](../../doc/controllers/manual-journals.md#allows-you-to-create-one-or-more-manual-journals)
* [Allows You to Create a Single Manual Journal](../../doc/controllers/manual-journals.md#allows-you-to-create-a-single-manual-journal)


# Allows You to Retrieve Any Manual Journals

```csharp
AllowsYouToRetrieveAnyManualJournalsAsync(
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
| `page` | `string` | Query, Required | e.g. page=1 – Up to 100 manual journals will be returned in a single API call with line items shown for each overpayment |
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
    string result = await manualJournalsController.AllowsYouToRetrieveAnyManualJournalsAsync(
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
"\"{ \\\"Id\\\": \\\"8a508ec1-b578-48bf-97df-020c918fbf7d\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1552357217359)\\\\/\\\", \\\"ManualJournals\\\": [ { \\\"Date\\\": \\\"\\\\/Date(1553126400000+0000)\\\\/\\\", \\\"Status\\\": \\\"POSTED\\\", \\\"LineAmountTypes\\\": \\\"NoTax\\\", \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1552357188083+0000)\\\\/\\\", \\\"ManualJournalID\\\": \\\"0b159335-606b-485f-b51b-97b3b32bad32\\\", \\\"Narration\\\": \\\"Reversal: These aren't the droids you are looking for\\\", \\\"JournalLines\\\": [], \\\"ShowOnCashBasisReports\\\": true, \\\"HasAttachments\\\": false }, { \\\"Date\\\": \\\"\\\\/Date(1552348800000+0000)\\\\/\\\", \\\"Status\\\": \\\"POSTED\\\", \\\"LineAmountTypes\\\": \\\"NoTax\\\", \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1552357188147+0000)\\\\/\\\", \\\"ManualJournalID\\\": \\\"99cb8353-ce73-4a5d-8e0d-8b0edf86cfc4\\\", \\\"Narration\\\": \\\"These aren't the droids you are looking for\\\", \\\"JournalLines\\\": [], \\\"ShowOnCashBasisReports\\\": true, \\\"HasAttachments\\\": true }, { \\\"Date\\\": \\\"\\\\/Date(1552262400000+0000)\\\\/\\\", \\\"Status\\\": \\\"DRAFT\\\", \\\"LineAmountTypes\\\": \\\"NoTax\\\", \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1552357216843+0000)\\\\/\\\", \\\"ManualJournalID\\\": \\\"ecb6b362-c78f-462a-a229-a66abf115e92\\\", \\\"Narration\\\": \\\"Foo bar\\\", \\\"JournalLines\\\": [], \\\"ShowOnCashBasisReports\\\": true, \\\"HasAttachments\\\": false } ] }\""
```


# Allows You to Create One or More Manual Journals

```csharp
AllowsYouToCreateOneOrMoreManualJournalsAsync(
    bool summarizeErrors,
    string xeroTenantId,
    Models.AllowsYouToCreateOneOrMoreManualJournalsRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `summarizeErrors` | `bool` | Query, Required | If false return 200 OK and mix of successfully created objects and any with validation errors |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | [`AllowsYouToCreateOneOrMoreManualJournalsRequest`](../../doc/models/allows-you-to-create-one-or-more-manual-journals-request.md) | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
bool summarizeErrors = false;
string xeroTenantId = "<string>";
AllowsYouToCreateOneOrMoreManualJournalsRequest body = new AllowsYouToCreateOneOrMoreManualJournalsRequest
{
    ManualJournals = new List<ManualJournal>
    {
        new ManualJournal
        {
            Narration = "<string>",
            JournalLines = new List<JournalLine>
            {
                new JournalLine
                {
                    LineAmount = "<double>",
                    AccountCode = "<string>",
                    AccountID = "<uuid>",
                    Description = "<string>",
                    TaxType = "<string>",
                    Tracking = new List<Tracking5>
                    {
                        new Tracking5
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
                            Status = new Status
                            {
                                MValue = "<Error: Too many levels of nesting to fake this schema>",
                            },
                            Options = new Options
                            {
                                MValue = "<Error: Too many levels of nesting to fake this schema>",
                            },
                        },
                        new Tracking5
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
                            Status = new Status
                            {
                                MValue = "<Error: Too many levels of nesting to fake this schema>",
                            },
                            Options = new Options
                            {
                                MValue = "<Error: Too many levels of nesting to fake this schema>",
                            },
                        },
                    },
                    IsBlank = "<boolean>",
                },
                new JournalLine
                {
                    LineAmount = "<double>",
                    AccountCode = "<string>",
                    AccountID = "<uuid>",
                    Description = "<string>",
                    TaxType = "<string>",
                    Tracking = new List<Tracking5>
                    {
                        new Tracking5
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
                            Status = new Status
                            {
                                MValue = "<Error: Too many levels of nesting to fake this schema>",
                            },
                            Options = new Options
                            {
                                MValue = "<Error: Too many levels of nesting to fake this schema>",
                            },
                        },
                        new Tracking5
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
                            Status = new Status
                            {
                                MValue = "<Error: Too many levels of nesting to fake this schema>",
                            },
                            Options = new Options
                            {
                                MValue = "<Error: Too many levels of nesting to fake this schema>",
                            },
                        },
                    },
                    IsBlank = "<boolean>",
                },
            },
            Date = "<string>",
            LineAmountTypes = "<string>",
            Status = "<string>",
            Url = "<string>",
            ShowOnCashBasisReports = "<boolean>",
            ManualJournalID = "<uuid>",
            StatusAttributeString = "<string>",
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
        new ManualJournal
        {
            Narration = "<string>",
            JournalLines = new List<JournalLine>
            {
                new JournalLine
                {
                    LineAmount = "<double>",
                    AccountCode = "<string>",
                    AccountID = "<uuid>",
                    Description = "<string>",
                    TaxType = "<string>",
                    Tracking = new List<Tracking5>
                    {
                        new Tracking5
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
                            Status = new Status
                            {
                                MValue = "<Error: Too many levels of nesting to fake this schema>",
                            },
                            Options = new Options
                            {
                                MValue = "<Error: Too many levels of nesting to fake this schema>",
                            },
                        },
                        new Tracking5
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
                            Status = new Status
                            {
                                MValue = "<Error: Too many levels of nesting to fake this schema>",
                            },
                            Options = new Options
                            {
                                MValue = "<Error: Too many levels of nesting to fake this schema>",
                            },
                        },
                    },
                    IsBlank = "<boolean>",
                },
                new JournalLine
                {
                    LineAmount = "<double>",
                    AccountCode = "<string>",
                    AccountID = "<uuid>",
                    Description = "<string>",
                    TaxType = "<string>",
                    Tracking = new List<Tracking5>
                    {
                        new Tracking5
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
                            Status = new Status
                            {
                                MValue = "<Error: Too many levels of nesting to fake this schema>",
                            },
                            Options = new Options
                            {
                                MValue = "<Error: Too many levels of nesting to fake this schema>",
                            },
                        },
                        new Tracking5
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
                            Status = new Status
                            {
                                MValue = "<Error: Too many levels of nesting to fake this schema>",
                            },
                            Options = new Options
                            {
                                MValue = "<Error: Too many levels of nesting to fake this schema>",
                            },
                        },
                    },
                    IsBlank = "<boolean>",
                },
            },
            Date = "<string>",
            LineAmountTypes = "<string>",
            Status = "<string>",
            Url = "<string>",
            ShowOnCashBasisReports = "<boolean>",
            ManualJournalID = "<uuid>",
            StatusAttributeString = "<string>",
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
    string result = await manualJournalsController.AllowsYouToCreateOneOrMoreManualJournalsAsync(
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
"\"{ \\\"Id\\\": \\\"45dfa608-0fcb-4f30-a377-c82cd348569c\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1552595972952)\\\\/\\\", \\\"ManualJournals\\\": [ { \\\"Date\\\": \\\"\\\\/Date(1552521600000+0000)\\\\/\\\", \\\"Status\\\": \\\"DRAFT\\\", \\\"LineAmountTypes\\\": \\\"NoTax\\\", \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1552595972920+0000)\\\\/\\\", \\\"ManualJournalID\\\": \\\"d312dd5e-a53e-46d1-9d51-c569ef4570b7\\\", \\\"Narration\\\": \\\"Foo bar\\\", \\\"JournalLines\\\": [ { \\\"Description\\\": \\\"Hello there\\\", \\\"TaxType\\\": \\\"NONE\\\", \\\"LineAmount\\\": 100.00, \\\"AccountCode\\\": \\\"400\\\", \\\"Tracking\\\": [], \\\"AccountID\\\": \\\"c4f29c22-28c2-4a13-9eab-ecbbd641ffdf\\\", \\\"IsBlank\\\": false }, { \\\"Description\\\": \\\"Goodbye\\\", \\\"TaxType\\\": \\\"NONE\\\", \\\"LineAmount\\\": -100.00, \\\"AccountCode\\\": \\\"400\\\", \\\"Tracking\\\": [ { \\\"Name\\\": \\\"Simpsons\\\", \\\"Option\\\": \\\"Bart\\\", \\\"TrackingCategoryID\\\": \\\"6a68adde-f210-4465-b0a9-0d8cc6f50762\\\", \\\"TrackingOptionID\\\": \\\"dc54c220-0140-495a-b925-3246adc0075f\\\" } ], \\\"AccountID\\\": \\\"c4f29c22-28c2-4a13-9eab-ecbbd641ffdf\\\", \\\"IsBlank\\\": false } ], \\\"ShowOnCashBasisReports\\\": true, \\\"Warnings\\\": [ { \\\"Message\\\": \\\"Account code '476' has been removed as it does not match a recognised account.\\\" } ], \\\"ValidationErrors\\\": [ { \\\"Message\\\": \\\"The total debits (100.00) must equal total credits (-10.00)\\\" } ] } ] }\""
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`AFailedRequestDueToValidationErrorException`](../../doc/models/a-failed-request-due-to-validation-error-exception.md) |


# Allows You to Create a Single Manual Journal

```csharp
AllowsYouToCreateASingleManualJournalAsync(
    bool summarizeErrors,
    string xeroTenantId,
    Models.AllowsYouToCreateASingleManualJournalRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `summarizeErrors` | `bool` | Query, Required | If false return 200 OK and mix of successfully created objects and any with validation errors |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | [`AllowsYouToCreateASingleManualJournalRequest`](../../doc/models/allows-you-to-create-a-single-manual-journal-request.md) | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
bool summarizeErrors = false;
string xeroTenantId = "<string>";
AllowsYouToCreateASingleManualJournalRequest body = new AllowsYouToCreateASingleManualJournalRequest
{
    ManualJournals = new List<ManualJournal>
    {
        new ManualJournal
        {
            Narration = "<string>",
            JournalLines = new List<JournalLine>
            {
                new JournalLine
                {
                    LineAmount = "<double>",
                    AccountCode = "<string>",
                    AccountID = "<uuid>",
                    Description = "<string>",
                    TaxType = "<string>",
                    Tracking = new List<Tracking5>
                    {
                        new Tracking5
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
                            Status = new Status
                            {
                                MValue = "<Error: Too many levels of nesting to fake this schema>",
                            },
                            Options = new Options
                            {
                                MValue = "<Error: Too many levels of nesting to fake this schema>",
                            },
                        },
                        new Tracking5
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
                            Status = new Status
                            {
                                MValue = "<Error: Too many levels of nesting to fake this schema>",
                            },
                            Options = new Options
                            {
                                MValue = "<Error: Too many levels of nesting to fake this schema>",
                            },
                        },
                    },
                    IsBlank = "<boolean>",
                },
                new JournalLine
                {
                    LineAmount = "<double>",
                    AccountCode = "<string>",
                    AccountID = "<uuid>",
                    Description = "<string>",
                    TaxType = "<string>",
                    Tracking = new List<Tracking5>
                    {
                        new Tracking5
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
                            Status = new Status
                            {
                                MValue = "<Error: Too many levels of nesting to fake this schema>",
                            },
                            Options = new Options
                            {
                                MValue = "<Error: Too many levels of nesting to fake this schema>",
                            },
                        },
                        new Tracking5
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
                            Status = new Status
                            {
                                MValue = "<Error: Too many levels of nesting to fake this schema>",
                            },
                            Options = new Options
                            {
                                MValue = "<Error: Too many levels of nesting to fake this schema>",
                            },
                        },
                    },
                    IsBlank = "<boolean>",
                },
            },
            Date = "<string>",
            LineAmountTypes = "<string>",
            Status = "<string>",
            Url = "<string>",
            ShowOnCashBasisReports = "<boolean>",
            ManualJournalID = "<uuid>",
            StatusAttributeString = "<string>",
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
        new ManualJournal
        {
            Narration = "<string>",
            JournalLines = new List<JournalLine>
            {
                new JournalLine
                {
                    LineAmount = "<double>",
                    AccountCode = "<string>",
                    AccountID = "<uuid>",
                    Description = "<string>",
                    TaxType = "<string>",
                    Tracking = new List<Tracking5>
                    {
                        new Tracking5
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
                            Status = new Status
                            {
                                MValue = "<Error: Too many levels of nesting to fake this schema>",
                            },
                            Options = new Options
                            {
                                MValue = "<Error: Too many levels of nesting to fake this schema>",
                            },
                        },
                        new Tracking5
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
                            Status = new Status
                            {
                                MValue = "<Error: Too many levels of nesting to fake this schema>",
                            },
                            Options = new Options
                            {
                                MValue = "<Error: Too many levels of nesting to fake this schema>",
                            },
                        },
                    },
                    IsBlank = "<boolean>",
                },
                new JournalLine
                {
                    LineAmount = "<double>",
                    AccountCode = "<string>",
                    AccountID = "<uuid>",
                    Description = "<string>",
                    TaxType = "<string>",
                    Tracking = new List<Tracking5>
                    {
                        new Tracking5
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
                            Status = new Status
                            {
                                MValue = "<Error: Too many levels of nesting to fake this schema>",
                            },
                            Options = new Options
                            {
                                MValue = "<Error: Too many levels of nesting to fake this schema>",
                            },
                        },
                        new Tracking5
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
                            Status = new Status
                            {
                                MValue = "<Error: Too many levels of nesting to fake this schema>",
                            },
                            Options = new Options
                            {
                                MValue = "<Error: Too many levels of nesting to fake this schema>",
                            },
                        },
                    },
                    IsBlank = "<boolean>",
                },
            },
            Date = "<string>",
            LineAmountTypes = "<string>",
            Status = "<string>",
            Url = "<string>",
            ShowOnCashBasisReports = "<boolean>",
            ManualJournalID = "<uuid>",
            StatusAttributeString = "<string>",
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
    string result = await manualJournalsController.AllowsYouToCreateASingleManualJournalAsync(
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
"\"{ \\\"Id\\\": \\\"45dfa608-0fcb-4f30-a377-c82cd348569c\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1552595972952)\\\\/\\\", \\\"ManualJournals\\\": [ { \\\"Date\\\": \\\"\\\\/Date(1552521600000+0000)\\\\/\\\", \\\"Status\\\": \\\"DRAFT\\\", \\\"LineAmountTypes\\\": \\\"NoTax\\\", \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1552595972920+0000)\\\\/\\\", \\\"ManualJournalID\\\": \\\"d312dd5e-a53e-46d1-9d51-c569ef4570b7\\\", \\\"Narration\\\": \\\"Foo bar\\\", \\\"JournalLines\\\": [ { \\\"Description\\\": \\\"Hello there\\\", \\\"TaxType\\\": \\\"NONE\\\", \\\"LineAmount\\\": 100.00, \\\"AccountCode\\\": \\\"400\\\", \\\"Tracking\\\": [], \\\"AccountID\\\": \\\"c4f29c22-28c2-4a13-9eab-ecbbd641ffdf\\\", \\\"IsBlank\\\": false }, { \\\"Description\\\": \\\"Goodbye\\\", \\\"TaxType\\\": \\\"NONE\\\", \\\"LineAmount\\\": -100.00, \\\"AccountCode\\\": \\\"400\\\", \\\"Tracking\\\": [ { \\\"Name\\\": \\\"Simpsons\\\", \\\"Option\\\": \\\"Bart\\\", \\\"TrackingCategoryID\\\": \\\"6a68adde-f210-4465-b0a9-0d8cc6f50762\\\", \\\"TrackingOptionID\\\": \\\"dc54c220-0140-495a-b925-3246adc0075f\\\" } ], \\\"AccountID\\\": \\\"c4f29c22-28c2-4a13-9eab-ecbbd641ffdf\\\", \\\"IsBlank\\\": false } ], \\\"ShowOnCashBasisReports\\\": true, \\\"Warnings\\\": [ { \\\"Message\\\": \\\"Account code '476' has been removed as it does not match a recognised account.\\\" } ], \\\"ValidationErrors\\\": [ { \\\"Message\\\": \\\"The total debits (100.00) must equal total credits (-10.00)\\\" } ] } ] }\""
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`AFailedRequestDueToValidationErrorException`](../../doc/models/a-failed-request-due-to-validation-error-exception.md) |

