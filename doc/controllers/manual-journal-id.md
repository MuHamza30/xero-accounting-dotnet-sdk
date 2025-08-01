# Manual Journal ID

```csharp
ManualJournalIDController manualJournalIDController = client.ManualJournalIDController;
```

## Class Name

`ManualJournalIDController`

## Methods

* [Allows You to Retrieve a Specified Manual Journals](../../doc/controllers/manual-journal-id.md#allows-you-to-retrieve-a-specified-manual-journals)
* [Allows You to Update a Specified Manual Journal](../../doc/controllers/manual-journal-id.md#allows-you-to-update-a-specified-manual-journal)


# Allows You to Retrieve a Specified Manual Journals

```csharp
AllowsYouToRetrieveASpecifiedManualJournalsAsync(
    string manualJournalID,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `manualJournalID` | `string` | Template, Required | (Required) Unique identifier for a ManualJournal |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string manualJournalID = "<uuid>";
string xeroTenantId = "<string>";
try
{
    string result = await manualJournalIDController.AllowsYouToRetrieveASpecifiedManualJournalsAsync(
        manualJournalID,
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
"\"{ \\\"Id\\\": \\\"7321fc21-1a13-4f40-ae47-df59cff5676d\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1552399859139)\\\\/\\\", \\\"ManualJournals\\\": [ { \\\"Date\\\": \\\"\\\\/Date(1552348800000+0000)\\\\/\\\", \\\"Status\\\": \\\"POSTED\\\", \\\"LineAmountTypes\\\": \\\"NoTax\\\", \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1552357188147+0000)\\\\/\\\", \\\"ManualJournalID\\\": \\\"99cb8353-ce73-4a5d-8e0d-8b0edf86cfc4\\\", \\\"Narration\\\": \\\"These aren't the droids you are looking for\\\", \\\"JournalLines\\\": [ { \\\"Description\\\": \\\"These aren't the droids you are looking for\\\", \\\"TaxType\\\": \\\"NONE\\\", \\\"TaxAmount\\\": 0.00, \\\"LineAmount\\\": 100.00, \\\"AccountCode\\\": \\\"429\\\", \\\"Tracking\\\": [], \\\"AccountID\\\": \\\"160bad11-c1b7-4c7e-8903-dca925d78721\\\", \\\"IsBlank\\\": false }, { \\\"Description\\\": \\\"Yes the are\\\", \\\"TaxType\\\": \\\"NONE\\\", \\\"TaxAmount\\\": 0.00, \\\"LineAmount\\\": -100.00, \\\"AccountCode\\\": \\\"200\\\", \\\"Tracking\\\": [], \\\"AccountID\\\": \\\"e0a5d892-9f9f-44f0-a153-5cb7db125170\\\", \\\"IsBlank\\\": false } ], \\\"ShowOnCashBasisReports\\\": true, \\\"HasAttachments\\\": true, \\\"Attachments\\\": [ { \\\"AttachmentID\\\": \\\"166ca8f8-8bc6-4780-8466-a0e474d586ea\\\", \\\"FileName\\\": \\\"giphy.gif\\\", \\\"Url\\\": \\\"https://api.xero.com/api.xro/2.0/manualjournal/99cb8353-ce73-4a5d-8e0d-8b0edf86cfc4/Attachments/giphy.gif\\\", \\\"MimeType\\\": \\\"image/gif\\\", \\\"ContentLength\\\": 495727 }, { \\\"AttachmentID\\\": \\\"5e5036f9-b1e0-4c5d-a93f-61900137e40b\\\", \\\"FileName\\\": \\\"ridehistory.pdf\\\", \\\"Url\\\": \\\"https://api.xero.com/api.xro/2.0/manualjournal/99cb8353-ce73-4a5d-8e0d-8b0edf86cfc4/Attachments/ridehistory.pdf\\\", \\\"MimeType\\\": \\\"application/pdf\\\", \\\"ContentLength\\\": 4423 } ] } ] }\""
```


# Allows You to Update a Specified Manual Journal

```csharp
AllowsYouToUpdateASpecifiedManualJournalAsync(
    string manualJournalID,
    string xeroTenantId,
    Models.AllowsYouToUpdateASpecifiedManualJournalRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `manualJournalID` | `string` | Template, Required | (Required) Unique identifier for a ManualJournal |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | [`AllowsYouToUpdateASpecifiedManualJournalRequest`](../../doc/models/allows-you-to-update-a-specified-manual-journal-request.md) | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
string manualJournalID = "<uuid>";
string xeroTenantId = "<string>";
AllowsYouToUpdateASpecifiedManualJournalRequest body = new AllowsYouToUpdateASpecifiedManualJournalRequest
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
    string result = await manualJournalIDController.AllowsYouToUpdateASpecifiedManualJournalAsync(
        manualJournalID,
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
"\"{ \\\"Id\\\": \\\"b694559c-686c-4047-b657-661ba6c0dd1f\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1552357736850)\\\\/\\\", \\\"ManualJournals\\\": [ { \\\"Date\\\": \\\"\\\\/Date(1552262400000+0000)\\\\/\\\", \\\"Status\\\": \\\"DRAFT\\\", \\\"LineAmountTypes\\\": \\\"NoTax\\\", \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1552357736820+0000)\\\\/\\\", \\\"ManualJournalID\\\": \\\"07eac261-78ef-47a0-a0eb-a57b74137877\\\", \\\"Narration\\\": \\\"Hello Xero\\\", \\\"JournalLines\\\": [ { \\\"Description\\\": \\\"Hello there\\\", \\\"TaxType\\\": \\\"NONE\\\", \\\"TaxAmount\\\": 0.00, \\\"LineAmount\\\": 100.00, \\\"AccountCode\\\": \\\"400\\\", \\\"Tracking\\\": [], \\\"AccountID\\\": \\\"c4f29c22-28c2-4a13-9eab-ecbbd641ffdf\\\", \\\"IsBlank\\\": false }, { \\\"Description\\\": \\\"Goodbye\\\", \\\"TaxType\\\": \\\"NONE\\\", \\\"TaxAmount\\\": 0.00, \\\"LineAmount\\\": -100.00, \\\"AccountCode\\\": \\\"400\\\", \\\"Tracking\\\": [], \\\"AccountID\\\": \\\"c4f29c22-28c2-4a13-9eab-ecbbd641ffdf\\\", \\\"IsBlank\\\": false } ], \\\"ShowOnCashBasisReports\\\": true, \\\"HasAttachments\\\": false, \\\"Attachments\\\": [] } ] }\""
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`AFailedRequestDueToValidationErrorException`](../../doc/models/a-failed-request-due-to-validation-error-exception.md) |

