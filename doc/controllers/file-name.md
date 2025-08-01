# File Name

```csharp
FileNameController fileNameController = client.FileNameController;
```

## Class Name

`FileNameController`

## Methods

* [Allows You to Retrieve Attachment on Account by Filename](../../doc/controllers/file-name.md#allows-you-to-retrieve-attachment-on-account-by-filename)
* [Allows You to Update Attachment on Account by Filename](../../doc/controllers/file-name.md#allows-you-to-update-attachment-on-account-by-filename)
* [Allows You to Create Attachment on Account](../../doc/controllers/file-name.md#allows-you-to-create-attachment-on-account)
* [Allows You to Retrieve Attachments on Bank Transaction by Filename](../../doc/controllers/file-name.md#allows-you-to-retrieve-attachments-on-bank-transaction-by-filename)
* [Allows You to Update an Attachment on Bank Transaction by Filename](../../doc/controllers/file-name.md#allows-you-to-update-an-attachment-on-bank-transaction-by-filename)
* [Allows You to Create an Attachment on Bank Transaction by Filename](../../doc/controllers/file-name.md#allows-you-to-create-an-attachment-on-bank-transaction-by-filename)
* [Allows You to Retrieve Attachments on Bank Transfer by File Name](../../doc/controllers/file-name.md#allows-you-to-retrieve-attachments-on-bank-transfer-by-file-name)
* [Update Bank Transfer Attachment by File Name](../../doc/controllers/file-name.md#update-bank-transfer-attachment-by-file-name)
* [Create Bank Transfer Attachment by File Name](../../doc/controllers/file-name.md#create-bank-transfer-attachment-by-file-name)
* [Allows You to Retrieve Attachments on Contacts by File Name](../../doc/controllers/file-name.md#allows-you-to-retrieve-attachments-on-contacts-by-file-name)
* [Update Contact Attachment by File Name](../../doc/controllers/file-name.md#update-contact-attachment-by-file-name)
* [Create Contact Attachment by File Name](../../doc/controllers/file-name.md#create-contact-attachment-by-file-name)
* [Allows You to Retrieve Attachments on Credit Note by File Name](../../doc/controllers/file-name.md#allows-you-to-retrieve-attachments-on-credit-note-by-file-name)
* [Allows You to Update Attachments on Credit Note by File Name](../../doc/controllers/file-name.md#allows-you-to-update-attachments-on-credit-note-by-file-name)
* [Allows You to Create Attachments on Credit Note by File Name](../../doc/controllers/file-name.md#allows-you-to-create-attachments-on-credit-note-by-file-name)
* [Allows You to Retrieve Attachment on Invoices or Purchase Bills by It S Filename](../../doc/controllers/file-name.md#allows-you-to-retrieve-attachment-on-invoices-or-purchase-bills-by-it-s-filename)
* [Allows You to Update Attachment on Invoices or Purchase Bills by It S Filename](../../doc/controllers/file-name.md#allows-you-to-update-attachment-on-invoices-or-purchase-bills-by-it-s-filename)
* [Allows You to Create an Attachment on Invoices or Purchase Bills by It S Filename](../../doc/controllers/file-name.md#allows-you-to-create-an-attachment-on-invoices-or-purchase-bills-by-it-s-filename)
* [Allows You to Retrieve Specified Attachment on Manual Journal by File Name](../../doc/controllers/file-name.md#allows-you-to-retrieve-specified-attachment-on-manual-journal-by-file-name)
* [Allows You to Update a Specified Attachment on Manual Journal by File Name](../../doc/controllers/file-name.md#allows-you-to-update-a-specified-attachment-on-manual-journal-by-file-name)
* [Allows You to Create a Specified Attachment on Manual Journal by File Name](../../doc/controllers/file-name.md#allows-you-to-create-a-specified-attachment-on-manual-journal-by-file-name)
* [Allows You to Retrieve Attachment on a Purchase Order by Filename](../../doc/controllers/file-name.md#allows-you-to-retrieve-attachment-on-a-purchase-order-by-filename)
* [Allows You to Update Attachment on Purchase Order by Filename](../../doc/controllers/file-name.md#allows-you-to-update-attachment-on-purchase-order-by-filename)
* [Allows You to Create Attachment on Purchase Order](../../doc/controllers/file-name.md#allows-you-to-create-attachment-on-purchase-order)
* [Allows You to Retrieve Attachment on Quote by Filename](../../doc/controllers/file-name.md#allows-you-to-retrieve-attachment-on-quote-by-filename)
* [Allows You to Update Attachment on Quote by Filename](../../doc/controllers/file-name.md#allows-you-to-update-attachment-on-quote-by-filename)
* [Allows You to Create Attachment on Quote](../../doc/controllers/file-name.md#allows-you-to-create-attachment-on-quote)
* [Allows You to Retrieve Attachments on Expense Claim Receipts by File Name](../../doc/controllers/file-name.md#allows-you-to-retrieve-attachments-on-expense-claim-receipts-by-file-name)
* [Allows You to Update Attachment on Expense Claim Receipts by File Name](../../doc/controllers/file-name.md#allows-you-to-update-attachment-on-expense-claim-receipts-by-file-name)
* [Allows You to Create Attachment on Expense Claim Receipts by File Name](../../doc/controllers/file-name.md#allows-you-to-create-attachment-on-expense-claim-receipts-by-file-name)
* [Allows You to Retrieve Specified Attachment on Repeating Invoices by File Name](../../doc/controllers/file-name.md#allows-you-to-retrieve-specified-attachment-on-repeating-invoices-by-file-name)
* [Allows You to Update Specified Attachment on Repeating Invoices by File Name](../../doc/controllers/file-name.md#allows-you-to-update-specified-attachment-on-repeating-invoices-by-file-name)
* [Allows You to Create Attachment on Repeating Invoices by File Name](../../doc/controllers/file-name.md#allows-you-to-create-attachment-on-repeating-invoices-by-file-name)


# Allows You to Retrieve Attachment on Account by Filename

```csharp
AllowsYouToRetrieveAttachmentOnAccountByFilenameAsync(
    string accountID,
    string fileName,
    string contentType,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accountID` | `string` | Template, Required | (Required) Unique identifier for Account object |
| `fileName` | `string` | Template, Required | (Required) Name of the attachment |
| `contentType` | `string` | Header, Required | (Required) The mime type of the attachment file you are retrieving i.e image/jpg, application/pdf |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string accountID = "<uuid>";
string fileName = "<string>";
string contentType = "<string>";
string xeroTenantId = "<string>";
try
{
    string result = await fileNameController.AllowsYouToRetrieveAttachmentOnAccountByFilenameAsync(
        accountID,
        fileName,
        contentType,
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


# Allows You to Update Attachment on Account by Filename

```csharp
AllowsYouToUpdateAttachmentOnAccountByFilenameAsync(
    string accountID,
    string fileName,
    string xeroTenantId,
    string body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accountID` | `string` | Template, Required | (Required) Unique identifier for Account object |
| `fileName` | `string` | Template, Required | (Required) Name of the attachment |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | `string` | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
string accountID = "<uuid>";
string fileName = "<string>";
string xeroTenantId = "<string>";
string body = "\"<byte>\"";
try
{
    string result = await fileNameController.AllowsYouToUpdateAttachmentOnAccountByFilenameAsync(
        accountID,
        fileName,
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
"\"{ \\\"Id\\\": \\\"c8d6413a-1da2-4faa-9848-21f60443e906\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Xero API Partner\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1550859714477)\\\\/\\\", \\\"Attachments\\\": [ { \\\"AttachmentID\\\": \\\"3fa85f64-5717-4562-b3fc-2c963f66afa6\\\", \\\"FileName\\\": \\\"sample5.jpg\\\", \\\"Url\\\": \\\"https://api.xero.com/api.xro/2.0/Accounts/da962997-a8bd-4dff-9616-01cdc199283f/Attachments/sample5.jpg\\\", \\\"MimeType\\\": \\\"image/jpg\\\", \\\"ContentLength\\\": 2878711 } ] }\""
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ValidationErrorSomeDataWasIncorrectReturnsResponseOfTypeErrorException`](../../doc/models/validation-error-some-data-was-incorrect-returns-response-of-type-error-exception.md) |


# Allows You to Create Attachment on Account

```csharp
AllowsYouToCreateAttachmentOnAccountAsync(
    string accountID,
    string fileName,
    string xeroTenantId,
    string body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accountID` | `string` | Template, Required | (Required) Unique identifier for Account object |
| `fileName` | `string` | Template, Required | (Required) Name of the attachment |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | `string` | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
string accountID = "<uuid>";
string fileName = "<string>";
string xeroTenantId = "<string>";
string body = "\"<byte>\"";
try
{
    string result = await fileNameController.AllowsYouToCreateAttachmentOnAccountAsync(
        accountID,
        fileName,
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
"\"{ \\\"Id\\\": \\\"724cdff5-bcd1-4c5c-977e-e864c24258e0\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Xero API Partner\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1550856817769)\\\\/\\\", \\\"Attachments\\\": [ { \\\"AttachmentID\\\": \\\"ab95b276-9dce-4925-9077-439818ba270f\\\", \\\"FileName\\\": \\\"sample5.jpg\\\", \\\"Url\\\": \\\"https://api.xero.com/api.xro/2.0/Accounts/da962997-a8bd-4dff-9616-01cdc199283f/Attachments/sample5.jpg\\\", \\\"MimeType\\\": \\\"image/jpg\\\", \\\"ContentLength\\\": 2878711 } ] }\""
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`AFailedRequestDueToValidationErrorException`](../../doc/models/a-failed-request-due-to-validation-error-exception.md) |


# Allows You to Retrieve Attachments on Bank Transaction by Filename

```csharp
AllowsYouToRetrieveAttachmentsOnBankTransactionByFilenameAsync(
    string bankTransactionID,
    string fileName,
    string contentType,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `bankTransactionID` | `string` | Template, Required | (Required) Xero generated unique identifier for a bank transaction |
| `fileName` | `string` | Template, Required | (Required) The name of the file being attached |
| `contentType` | `string` | Header, Required | (Required) The mime type of the attachment file you are retrieving i.e image/jpg, application/pdf |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string bankTransactionID = "<uuid>";
string fileName = "<string>";
string contentType = "<string>";
string xeroTenantId = "<string>";
try
{
    string result = await fileNameController.AllowsYouToRetrieveAttachmentsOnBankTransactionByFilenameAsync(
        bankTransactionID,
        fileName,
        contentType,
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


# Allows You to Update an Attachment on Bank Transaction by Filename

```csharp
AllowsYouToUpdateAnAttachmentOnBankTransactionByFilenameAsync(
    string bankTransactionID,
    string fileName,
    string xeroTenantId,
    string body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `bankTransactionID` | `string` | Template, Required | (Required) Xero generated unique identifier for a bank transaction |
| `fileName` | `string` | Template, Required | (Required) The name of the file being attached |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | `string` | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
string bankTransactionID = "<uuid>";
string fileName = "<string>";
string xeroTenantId = "<string>";
string body = "\"<byte>\"";
try
{
    string result = await fileNameController.AllowsYouToUpdateAnAttachmentOnBankTransactionByFilenameAsync(
        bankTransactionID,
        fileName,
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
"\"{ \\\"Id\\\": \\\"572ad2fe-8c23-45aa-82f9-864485327685\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Xero API Partner\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1551286166630)\\\\/\\\", \\\"Attachments\\\": [ { \\\"AttachmentID\\\": \\\"4508a692-e52c-4ad8-a138-2f13e22bf57b\\\", \\\"FileName\\\": \\\"sample5.jpg\\\", \\\"Url\\\": \\\"https://api.xero.com/api.xro/2.0/BankTransactions/db54aab0-ad40-4ced-bcff-0940ba20db2c/Attachments/sample5.jpg\\\", \\\"MimeType\\\": \\\"image/jpg\\\", \\\"ContentLength\\\": 2878711 } ] }\""
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`AFailedRequestDueToValidationErrorException`](../../doc/models/a-failed-request-due-to-validation-error-exception.md) |


# Allows You to Create an Attachment on Bank Transaction by Filename

```csharp
AllowsYouToCreateAnAttachmentOnBankTransactionByFilenameAsync(
    string bankTransactionID,
    string fileName,
    string xeroTenantId,
    string body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `bankTransactionID` | `string` | Template, Required | (Required) Xero generated unique identifier for a bank transaction |
| `fileName` | `string` | Template, Required | (Required) The name of the file being attached |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | `string` | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
string bankTransactionID = "<uuid>";
string fileName = "<string>";
string xeroTenantId = "<string>";
string body = "\"<byte>\"";
try
{
    string result = await fileNameController.AllowsYouToCreateAnAttachmentOnBankTransactionByFilenameAsync(
        bankTransactionID,
        fileName,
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
"\"{ \\\"Id\\\": \\\"572ad2fe-8c23-45aa-82f9-864485327685\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Xero API Partner\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1551286166630)\\\\/\\\", \\\"Attachments\\\": [ { \\\"AttachmentID\\\": \\\"4508a692-e52c-4ad8-a138-2f13e22bf57b\\\", \\\"FileName\\\": \\\"sample5.jpg\\\", \\\"Url\\\": \\\"https://api.xero.com/api.xro/2.0/BankTransactions/db54aab0-ad40-4ced-bcff-0940ba20db2c/Attachments/sample5.jpg\\\", \\\"MimeType\\\": \\\"image/jpg\\\", \\\"ContentLength\\\": 2878711 } ] }\""
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`AFailedRequestDueToValidationErrorException`](../../doc/models/a-failed-request-due-to-validation-error-exception.md) |


# Allows You to Retrieve Attachments on Bank Transfer by File Name

```csharp
AllowsYouToRetrieveAttachmentsOnBankTransferByFileNameAsync(
    string bankTransferID,
    string fileName,
    string contentType,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `bankTransferID` | `string` | Template, Required | (Required) Xero generated unique identifier for a bank transfer |
| `fileName` | `string` | Template, Required | (Required) The name of the file being attached to a Bank Transfer |
| `contentType` | `string` | Header, Required | (Required) The mime type of the attachment file you are retrieving i.e image/jpg, application/pdf |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string bankTransferID = "<uuid>";
string fileName = "<string>";
string contentType = "<string>";
string xeroTenantId = "<string>";
try
{
    string result = await fileNameController.AllowsYouToRetrieveAttachmentsOnBankTransferByFileNameAsync(
        bankTransferID,
        fileName,
        contentType,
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


# Update Bank Transfer Attachment by File Name

```csharp
UpdateBankTransferAttachmentByFileNameAsync(
    string bankTransferID,
    string fileName,
    string xeroTenantId,
    string body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `bankTransferID` | `string` | Template, Required | (Required) Xero generated unique identifier for a bank transfer |
| `fileName` | `string` | Template, Required | (Required) The name of the file being attached to a Bank Transfer |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | `string` | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
string bankTransferID = "<uuid>";
string fileName = "<string>";
string xeroTenantId = "<string>";
string body = "\"<byte>\"";
try
{
    string result = await fileNameController.UpdateBankTransferAttachmentByFileNameAsync(
        bankTransferID,
        fileName,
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
"\"{ \\\"Id\\\": \\\"c7810140-19c2-4ff7-b3ec-b7e95ce7becf\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Xero API Partner\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1551398138226)\\\\/\\\", \\\"Attachments\\\": [ { \\\"AttachmentID\\\": \\\"0851935c-c4c5-4de8-9247-ce22efde6f82\\\", \\\"FileName\\\": \\\"sample5.jpg\\\", \\\"Url\\\": \\\"https://api.xero.com/api.xro/2.0/BankTransfers/6221458a-ef7a-4d5f-9b1c-1b96ce03833c/Attachments/sample5.jpg\\\", \\\"MimeType\\\": \\\"image/jpg\\\", \\\"ContentLength\\\": 2878711 } ] }\""
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`AFailedRequestDueToValidationErrorException`](../../doc/models/a-failed-request-due-to-validation-error-exception.md) |


# Create Bank Transfer Attachment by File Name

```csharp
CreateBankTransferAttachmentByFileNameAsync(
    string bankTransferID,
    string fileName,
    string xeroTenantId,
    string body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `bankTransferID` | `string` | Template, Required | (Required) Xero generated unique identifier for a bank transfer |
| `fileName` | `string` | Template, Required | (Required) The name of the file being attached to a Bank Transfer |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | `string` | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
string bankTransferID = "<uuid>";
string fileName = "<string>";
string xeroTenantId = "<string>";
string body = "\"<byte>\"";
try
{
    string result = await fileNameController.CreateBankTransferAttachmentByFileNameAsync(
        bankTransferID,
        fileName,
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
"\"{ \\\"Id\\\": \\\"b73ba149-76a9-4e7c-a5c6-b9230022f416\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Xero API Partner\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1551397998372)\\\\/\\\", \\\"Attachments\\\": [ { \\\"AttachmentID\\\": \\\"9478be4c-c707-48c1-b4a7-83d8eaf442b5\\\", \\\"FileName\\\": \\\"sample5.jpg\\\", \\\"Url\\\": \\\"https://api.xero.com/api.xro/2.0/BankTransfers/6221458a-ef7a-4d5f-9b1c-1b96ce03833c/Attachments/sample5.jpg\\\", \\\"MimeType\\\": \\\"image/jpg\\\", \\\"ContentLength\\\": 2878711 } ] }\""
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`AFailedRequestDueToValidationErrorException`](../../doc/models/a-failed-request-due-to-validation-error-exception.md) |


# Allows You to Retrieve Attachments on Contacts by File Name

```csharp
AllowsYouToRetrieveAttachmentsOnContactsByFileNameAsync(
    string contactID,
    string fileName,
    string contentType,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `contactID` | `string` | Template, Required | (Required) Unique identifier for a Contact |
| `fileName` | `string` | Template, Required | (Required) Name for the file you are attaching |
| `contentType` | `string` | Header, Required | (Required) The mime type of the attachment file you are retrieving i.e image/jpg, application/pdf |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string contactID = "<uuid>";
string fileName = "<string>";
string contentType = "<string>";
string xeroTenantId = "<string>";
try
{
    string result = await fileNameController.AllowsYouToRetrieveAttachmentsOnContactsByFileNameAsync(
        contactID,
        fileName,
        contentType,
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


# Update Contact Attachment by File Name

```csharp
UpdateContactAttachmentByFileNameAsync(
    string contactID,
    string fileName,
    string xeroTenantId,
    string body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `contactID` | `string` | Template, Required | (Required) Unique identifier for a Contact |
| `fileName` | `string` | Template, Required | (Required) Name for the file you are attaching |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | `string` | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
string contactID = "<uuid>";
string fileName = "<string>";
string xeroTenantId = "<string>";
string body = "\"<byte>\"";
try
{
    string result = await fileNameController.UpdateContactAttachmentByFileNameAsync(
        contactID,
        fileName,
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
"\"{ \\\"Id\\\": \\\"8543ae1a-297c-49b8-bf91-47decac452d5\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1551485146555)\\\\/\\\", \\\"Attachments\\\": [ { \\\"AttachmentID\\\": \\\"8b537c1b-bbb5-47fd-857e-370c369dda7c\\\", \\\"FileName\\\": \\\"HelloWorld.jpg\\\", \\\"Url\\\": \\\"https://api.xero.com/api.xro/2.0/Contacts/8138a266-fb42-49b2-a104-014b7045753d/Attachments/HelloWorld.jpg\\\", \\\"MimeType\\\": \\\"image/jpg\\\", \\\"ContentLength\\\": 2878711 } ] }\""
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`AFailedRequestDueToValidationErrorException`](../../doc/models/a-failed-request-due-to-validation-error-exception.md) |


# Create Contact Attachment by File Name

```csharp
CreateContactAttachmentByFileNameAsync(
    string contactID,
    string fileName,
    string xeroTenantId,
    string body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `contactID` | `string` | Template, Required | (Required) Unique identifier for a Contact |
| `fileName` | `string` | Template, Required | (Required) Name for the file you are attaching |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | `string` | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
string contactID = "<uuid>";
string fileName = "<string>";
string xeroTenantId = "<string>";
string body = "\"<byte>\"";
try
{
    string result = await fileNameController.CreateContactAttachmentByFileNameAsync(
        contactID,
        fileName,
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
"\"{ \\\"Id\\\": \\\"a5eddf71-86aa-42f5-99e2-0aaf9caf96b6\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1551484292734)\\\\/\\\", \\\"Attachments\\\": [ { \\\"AttachmentID\\\": \\\"27e37b01-6996-4ebe-836c-95fd472ad674\\\", \\\"FileName\\\": \\\"sample5.jpg\\\", \\\"Url\\\": \\\"https://api.xero.com/api.xro/2.0/Contacts/8138a266-fb42-49b2-a104-014b7045753d/Attachments/sample5.jpg\\\", \\\"MimeType\\\": \\\"image/jpg\\\", \\\"ContentLength\\\": 2878711 } ] }\""
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`AFailedRequestDueToValidationErrorException`](../../doc/models/a-failed-request-due-to-validation-error-exception.md) |


# Allows You to Retrieve Attachments on Credit Note by File Name

```csharp
AllowsYouToRetrieveAttachmentsOnCreditNoteByFileNameAsync(
    string creditNoteID,
    string fileName,
    string contentType,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `creditNoteID` | `string` | Template, Required | (Required) Unique identifier for a Credit Note |
| `fileName` | `string` | Template, Required | (Required) Name of the file you are attaching to Credit Note |
| `contentType` | `string` | Header, Required | (Required) The mime type of the attachment file you are retrieving i.e image/jpg, application/pdf |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string creditNoteID = "<uuid>";
string fileName = "<string>";
string contentType = "<string>";
string xeroTenantId = "<string>";
try
{
    string result = await fileNameController.AllowsYouToRetrieveAttachmentsOnCreditNoteByFileNameAsync(
        creditNoteID,
        fileName,
        contentType,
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


# Allows You to Update Attachments on Credit Note by File Name

```csharp
AllowsYouToUpdateAttachmentsOnCreditNoteByFileNameAsync(
    string creditNoteID,
    string fileName,
    string xeroTenantId,
    string body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `creditNoteID` | `string` | Template, Required | (Required) Unique identifier for a Credit Note |
| `fileName` | `string` | Template, Required | (Required) Name of the file you are attaching to Credit Note |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | `string` | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
string creditNoteID = "<uuid>";
string fileName = "<string>";
string xeroTenantId = "<string>";
string body = "\"<byte>\"";
try
{
    string result = await fileNameController.AllowsYouToUpdateAttachmentsOnCreditNoteByFileNameAsync(
        creditNoteID,
        fileName,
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
"\"{ \\\"Id\\\": \\\"27253066-8c4d-4e34-a251-7a749b72de40\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1551828247939)\\\\/\\\", \\\"Attachments\\\": [ { \\\"AttachmentID\\\": \\\"103e49f1-e47c-4b4d-b5e8-77d9d00fa70a\\\", \\\"FileName\\\": \\\"HelloWorld.jpg\\\", \\\"Url\\\": \\\"https://api.xero.com/api.xro/2.0/CreditNotes/249f15fa-f2a7-4acc-8769-0984103f2225/Attachments/HelloWorld.jpg\\\", \\\"MimeType\\\": \\\"image/jpg\\\", \\\"ContentLength\\\": 2878711 } ] }\""
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`AFailedRequestDueToValidationErrorException`](../../doc/models/a-failed-request-due-to-validation-error-exception.md) |


# Allows You to Create Attachments on Credit Note by File Name

```csharp
AllowsYouToCreateAttachmentsOnCreditNoteByFileNameAsync(
    bool includeOnline,
    string creditNoteID,
    string fileName,
    string xeroTenantId,
    string body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `includeOnline` | `bool` | Query, Required | Allows an attachment to be seen by the end customer within their online invoice |
| `creditNoteID` | `string` | Template, Required | (Required) Unique identifier for a Credit Note |
| `fileName` | `string` | Template, Required | (Required) Name of the file you are attaching to Credit Note |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | `string` | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
bool includeOnline = false;
string creditNoteID = "<uuid>";
string fileName = "<string>";
string xeroTenantId = "<string>";
string body = "\"<byte>\"";
try
{
    string result = await fileNameController.AllowsYouToCreateAttachmentsOnCreditNoteByFileNameAsync(
        includeOnline,
        creditNoteID,
        fileName,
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
"\"{ \\\"Id\\\": \\\"22a8d402-5dea-40ed-9d01-26896429f649\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1551822953320)\\\\/\\\", \\\"Attachments\\\": [ { \\\"AttachmentID\\\": \\\"91bbae3f-5de5-4e3d-875f-8662f25897bd\\\", \\\"FileName\\\": \\\"sample5.jpg\\\", \\\"Url\\\": \\\"https://api.xero.com/api.xro/2.0/CreditNotes/249f15fa-f2a7-4acc-8769-0984103f2225/Attachments/sample5.jpg\\\", \\\"MimeType\\\": \\\"image/jpg\\\", \\\"ContentLength\\\": 2878711 } ] }\""
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`AFailedRequestDueToValidationErrorException`](../../doc/models/a-failed-request-due-to-validation-error-exception.md) |


# Allows You to Retrieve Attachment on Invoices or Purchase Bills by It S Filename

```csharp
AllowsYouToRetrieveAttachmentOnInvoicesOrPurchaseBillsByItSFilenameAsync(
    string invoiceID,
    string fileName,
    string contentType,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `invoiceID` | `string` | Template, Required | (Required) Unique identifier for an Invoice |
| `fileName` | `string` | Template, Required | (Required) Name of the file you are attaching |
| `contentType` | `string` | Header, Required | (Required) The mime type of the attachment file you are retrieving i.e image/jpg, application/pdf |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string invoiceID = "<uuid>";
string fileName = "<string>";
string contentType = "<string>";
string xeroTenantId = "<string>";
try
{
    string result = await fileNameController.AllowsYouToRetrieveAttachmentOnInvoicesOrPurchaseBillsByItSFilenameAsync(
        invoiceID,
        fileName,
        contentType,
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


# Allows You to Update Attachment on Invoices or Purchase Bills by It S Filename

```csharp
AllowsYouToUpdateAttachmentOnInvoicesOrPurchaseBillsByItSFilenameAsync(
    string invoiceID,
    string fileName,
    string xeroTenantId,
    string body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `invoiceID` | `string` | Template, Required | (Required) Unique identifier for an Invoice |
| `fileName` | `string` | Template, Required | (Required) Name of the file you are attaching |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | `string` | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
string invoiceID = "<uuid>";
string fileName = "<string>";
string xeroTenantId = "<string>";
string body = "\"<byte>\"";
try
{
    string result = await fileNameController.AllowsYouToUpdateAttachmentOnInvoicesOrPurchaseBillsByItSFilenameAsync(
        invoiceID,
        fileName,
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
"\"{ \\\"Id\\\": \\\"acd7d618-5fef-4d45-849c-a339ea31a973\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1552330524005)\\\\/\\\", \\\"Attachments\\\": [ { \\\"AttachmentID\\\": \\\"08085449-fda3-45f4-a685-ff44c8a29ee3\\\", \\\"FileName\\\": \\\"HelloWorld.jpg\\\", \\\"Url\\\": \\\"https://api.xero.com/api.xro/2.0/Invoices/4074292c-09b3-456d-84e7-add864c6c39b/Attachments/HelloWorld.jpg\\\", \\\"MimeType\\\": \\\"image/jpg\\\", \\\"ContentLength\\\": 2878711 } ] }\""
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`AFailedRequestDueToValidationErrorException`](../../doc/models/a-failed-request-due-to-validation-error-exception.md) |


# Allows You to Create an Attachment on Invoices or Purchase Bills by It S Filename

```csharp
AllowsYouToCreateAnAttachmentOnInvoicesOrPurchaseBillsByItSFilenameAsync(
    bool includeOnline,
    string invoiceID,
    string fileName,
    string xeroTenantId,
    string body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `includeOnline` | `bool` | Query, Required | Allows an attachment to be seen by the end customer within their online invoice |
| `invoiceID` | `string` | Template, Required | (Required) Unique identifier for an Invoice |
| `fileName` | `string` | Template, Required | (Required) Name of the file you are attaching |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | `string` | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
bool includeOnline = false;
string invoiceID = "<uuid>";
string fileName = "<string>";
string xeroTenantId = "<string>";
string body = "\"<byte>\"";
try
{
    string result = await fileNameController.AllowsYouToCreateAnAttachmentOnInvoicesOrPurchaseBillsByItSFilenameAsync(
        includeOnline,
        invoiceID,
        fileName,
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
"\"{ \\\"Id\\\": \\\"971fbd18-c850-453a-825f-63f2fee096ee\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1552330001318)\\\\/\\\", \\\"Attachments\\\": [ { \\\"AttachmentID\\\": \\\"5a500c1a-5a02-48de-939e-1d234fd170d4\\\", \\\"FileName\\\": \\\"sample5.jpg\\\", \\\"Url\\\": \\\"https://api.xero.com/api.xro/2.0/Invoices/4074292c-09b3-456d-84e7-add864c6c39b/Attachments/sample5.jpg\\\", \\\"MimeType\\\": \\\"image/jpg\\\", \\\"ContentLength\\\": 2878711 } ] }\""
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`AFailedRequestDueToValidationErrorException`](../../doc/models/a-failed-request-due-to-validation-error-exception.md) |


# Allows You to Retrieve Specified Attachment on Manual Journal by File Name

```csharp
AllowsYouToRetrieveSpecifiedAttachmentOnManualJournalByFileNameAsync(
    string manualJournalID,
    string fileName,
    string contentType,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `manualJournalID` | `string` | Template, Required | (Required) Unique identifier for a ManualJournal |
| `fileName` | `string` | Template, Required | (Required) The name of the file being attached to a ManualJournal |
| `contentType` | `string` | Header, Required | (Required) The mime type of the attachment file you are retrieving i.e image/jpg, application/pdf |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string manualJournalID = "<uuid>";
string fileName = "<string>";
string contentType = "<string>";
string xeroTenantId = "<string>";
try
{
    string result = await fileNameController.AllowsYouToRetrieveSpecifiedAttachmentOnManualJournalByFileNameAsync(
        manualJournalID,
        fileName,
        contentType,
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


# Allows You to Update a Specified Attachment on Manual Journal by File Name

```csharp
AllowsYouToUpdateASpecifiedAttachmentOnManualJournalByFileNameAsync(
    string manualJournalID,
    string fileName,
    string xeroTenantId,
    string body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `manualJournalID` | `string` | Template, Required | (Required) Unique identifier for a ManualJournal |
| `fileName` | `string` | Template, Required | (Required) The name of the file being attached to a ManualJournal |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | `string` | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
string manualJournalID = "<uuid>";
string fileName = "<string>";
string xeroTenantId = "<string>";
string body = "\"<byte>\"";
try
{
    string result = await fileNameController.AllowsYouToUpdateASpecifiedAttachmentOnManualJournalByFileNameAsync(
        manualJournalID,
        fileName,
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
"\"{ \\\"Id\\\": \\\"e1cb9deb-a8f0-477f-b4d1-cf0c6c39e080\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1552401039306)\\\\/\\\", \\\"Attachments\\\": [ { \\\"AttachmentID\\\": \\\"16e86f32-3e25-4209-8662-c0dfd91b654c\\\", \\\"FileName\\\": \\\"HelloWorld.jpg\\\", \\\"Url\\\": \\\"https://api.xero.com/api.xro/2.0/ManualJournals/0b159335-606b-485f-b51b-97b3b32bad32/Attachments/HelloWorld.jpg\\\", \\\"MimeType\\\": \\\"image/jpg\\\", \\\"ContentLength\\\": 2878711 } ] }\""
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`AFailedRequestDueToValidationErrorException`](../../doc/models/a-failed-request-due-to-validation-error-exception.md) |


# Allows You to Create a Specified Attachment on Manual Journal by File Name

```csharp
AllowsYouToCreateASpecifiedAttachmentOnManualJournalByFileNameAsync(
    string manualJournalID,
    string fileName,
    string xeroTenantId,
    string body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `manualJournalID` | `string` | Template, Required | (Required) Unique identifier for a ManualJournal |
| `fileName` | `string` | Template, Required | (Required) The name of the file being attached to a ManualJournal |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | `string` | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
string manualJournalID = "<uuid>";
string fileName = "<string>";
string xeroTenantId = "<string>";
string body = "\"<byte>\"";
try
{
    string result = await fileNameController.AllowsYouToCreateASpecifiedAttachmentOnManualJournalByFileNameAsync(
        manualJournalID,
        fileName,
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
"\"{ \\\"Id\\\": \\\"a864994c-e7d7-4dee-b5ca-0a729fde2f39\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1552400898428)\\\\/\\\", \\\"Attachments\\\": [ { \\\"AttachmentID\\\": \\\"47ac97ff-d4f9-48a0-8a8e-49fae29129e7\\\", \\\"FileName\\\": \\\"foobar.jpg\\\", \\\"Url\\\": \\\"https://api.xero.com/api.xro/2.0/ManualJournals/0b159335-606b-485f-b51b-97b3b32bad32/Attachments/foobar.jpg\\\", \\\"MimeType\\\": \\\"image/jpg\\\", \\\"ContentLength\\\": 2878711 } ] }\""
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`AFailedRequestDueToValidationErrorException`](../../doc/models/a-failed-request-due-to-validation-error-exception.md) |


# Allows You to Retrieve Attachment on a Purchase Order by Filename

```csharp
AllowsYouToRetrieveAttachmentOnAPurchaseOrderByFilenameAsync(
    string purchaseOrderID,
    string fileName,
    string contentType,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `purchaseOrderID` | `string` | Template, Required | (Required) Unique identifier for Purchase Order object |
| `fileName` | `string` | Template, Required | (Required) Name of the attachment |
| `contentType` | `string` | Header, Required | (Required) The mime type of the attachment file you are retrieving i.e image/jpg, application/pdf |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string purchaseOrderID = "<uuid>";
string fileName = "<string>";
string contentType = "<string>";
string xeroTenantId = "<string>";
try
{
    string result = await fileNameController.AllowsYouToRetrieveAttachmentOnAPurchaseOrderByFilenameAsync(
        purchaseOrderID,
        fileName,
        contentType,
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


# Allows You to Update Attachment on Purchase Order by Filename

```csharp
AllowsYouToUpdateAttachmentOnPurchaseOrderByFilenameAsync(
    string purchaseOrderID,
    string fileName,
    string xeroTenantId,
    string body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `purchaseOrderID` | `string` | Template, Required | (Required) Unique identifier for Purchase Order object |
| `fileName` | `string` | Template, Required | (Required) Name of the attachment |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | `string` | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
string purchaseOrderID = "<uuid>";
string fileName = "<string>";
string xeroTenantId = "<string>";
string body = "\"<byte>\"";
try
{
    string result = await fileNameController.AllowsYouToUpdateAttachmentOnPurchaseOrderByFilenameAsync(
        purchaseOrderID,
        fileName,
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
"\"{ \\\"Id\\\": \\\"aeff9be0-54c2-45dd-8e3d-aa4f8af0fbd7\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Xero API Partner\\\", \\\"DateTimeUTC\\\": \\\"/Date(1602100086197)/\\\", \\\"Attachments\\\": [ { \\\"AttachmentID\\\": \\\"dce4eaa7-c8a9-4867-9434-95832b427d3b\\\", \\\"FileName\\\": \\\"xero-dev.png\\\", \\\"Url\\\": \\\"https://api.xero.com/api.xro/2.0/PurchaseOrders/93369c9b-c481-4e21-aaab-bb19e9a26efe/Attachments/2D_2.png\\\", \\\"MimeType\\\": \\\"image/png\\\", \\\"ContentLength\\\": 98715 } ] }\""
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ValidationErrorSomeDataWasIncorrectReturnsResponseOfTypeErrorException`](../../doc/models/validation-error-some-data-was-incorrect-returns-response-of-type-error-exception.md) |


# Allows You to Create Attachment on Purchase Order

```csharp
AllowsYouToCreateAttachmentOnPurchaseOrderAsync(
    string purchaseOrderID,
    string fileName,
    string xeroTenantId,
    string body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `purchaseOrderID` | `string` | Template, Required | (Required) Unique identifier for Purchase Order object |
| `fileName` | `string` | Template, Required | (Required) Name of the attachment |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | `string` | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
string purchaseOrderID = "<uuid>";
string fileName = "<string>";
string xeroTenantId = "<string>";
string body = "\"<byte>\"";
try
{
    string result = await fileNameController.AllowsYouToCreateAttachmentOnPurchaseOrderAsync(
        purchaseOrderID,
        fileName,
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
"\"{ \\\"Id\\\": \\\"c728a4a4-179e-4bbd-a2d5-63e7f9ceba92\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Xero API Partner\\\", \\\"DateTimeUTC\\\": \\\"/Date(1602099934723)/\\\", \\\"Attachments\\\": [ { \\\"AttachmentID\\\": \\\"e58bd37b-e47f-451a-a42c-f946ef229c3e\\\", \\\"FileName\\\": \\\"xero-dev.png\\\", \\\"Url\\\": \\\"https://api.xero.com/api.xro/2.0/PurchaseOrders/93369c9b-c481-4e21-aaab-bb19e9a26efe/Attachments/2D.png\\\", \\\"MimeType\\\": \\\"image/png\\\", \\\"ContentLength\\\": 82529 } ] }\""
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`AFailedRequestDueToValidationErrorException`](../../doc/models/a-failed-request-due-to-validation-error-exception.md) |


# Allows You to Retrieve Attachment on Quote by Filename

```csharp
AllowsYouToRetrieveAttachmentOnQuoteByFilenameAsync(
    string quoteID,
    string fileName,
    string contentType,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `quoteID` | `string` | Template, Required | (Required) Unique identifier for Quote object |
| `fileName` | `string` | Template, Required | (Required) Name of the attachment |
| `contentType` | `string` | Header, Required | (Required) The mime type of the attachment file you are retrieving i.e image/jpg, application/pdf |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string quoteID = "<uuid>";
string fileName = "<string>";
string contentType = "<string>";
string xeroTenantId = "<string>";
try
{
    string result = await fileNameController.AllowsYouToRetrieveAttachmentOnQuoteByFilenameAsync(
        quoteID,
        fileName,
        contentType,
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


# Allows You to Update Attachment on Quote by Filename

```csharp
AllowsYouToUpdateAttachmentOnQuoteByFilenameAsync(
    string quoteID,
    string fileName,
    string xeroTenantId,
    string body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `quoteID` | `string` | Template, Required | (Required) Unique identifier for Quote object |
| `fileName` | `string` | Template, Required | (Required) Name of the attachment |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | `string` | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
string quoteID = "<uuid>";
string fileName = "<string>";
string xeroTenantId = "<string>";
string body = "\"<byte>\"";
try
{
    string result = await fileNameController.AllowsYouToUpdateAttachmentOnQuoteByFilenameAsync(
        quoteID,
        fileName,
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
"\"{ \\\"Id\\\": \\\"c8d6413a-1da2-4faa-9848-21f60443e906\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Xero API Partner\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1550859714477)\\\\/\\\", \\\"Attachments\\\": [ { \\\"AttachmentID\\\": \\\"3fa85f64-5717-4562-b3fc-2c963f66afa6\\\", \\\"FileName\\\": \\\"sample5.jpg\\\", \\\"Url\\\": \\\"https://api.xero.com/api.xro/2.0/Quotes/da962997-a8bd-4dff-9616-01cdc199283f/Attachments/sample5.jpg\\\", \\\"MimeType\\\": \\\"image/jpg\\\", \\\"ContentLength\\\": 2878711 } ] }\""
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ValidationErrorSomeDataWasIncorrectReturnsResponseOfTypeErrorException`](../../doc/models/validation-error-some-data-was-incorrect-returns-response-of-type-error-exception.md) |


# Allows You to Create Attachment on Quote

```csharp
AllowsYouToCreateAttachmentOnQuoteAsync(
    string quoteID,
    string fileName,
    string xeroTenantId,
    string body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `quoteID` | `string` | Template, Required | (Required) Unique identifier for Quote object |
| `fileName` | `string` | Template, Required | (Required) Name of the attachment |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | `string` | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
string quoteID = "<uuid>";
string fileName = "<string>";
string xeroTenantId = "<string>";
string body = "\"<byte>\"";
try
{
    string result = await fileNameController.AllowsYouToCreateAttachmentOnQuoteAsync(
        quoteID,
        fileName,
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
"\"{ \\\"Id\\\": \\\"724cdff5-bcd1-4c5c-977e-e864c24258e0\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Xero API Partner\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1550856817769)\\\\/\\\", \\\"Attachments\\\": [ { \\\"AttachmentID\\\": \\\"ab95b276-9dce-4925-9077-439818ba270f\\\", \\\"FileName\\\": \\\"sample5.jpg\\\", \\\"Url\\\": \\\"https://api.xero.com/api.xro/2.0/Quotes/da962997-a8bd-4dff-9616-01cdc199283f/Attachments/sample5.jpg\\\", \\\"MimeType\\\": \\\"image/jpg\\\", \\\"ContentLength\\\": 2878711 } ] }\""
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`AFailedRequestDueToValidationErrorException`](../../doc/models/a-failed-request-due-to-validation-error-exception.md) |


# Allows You to Retrieve Attachments on Expense Claim Receipts by File Name

```csharp
AllowsYouToRetrieveAttachmentsOnExpenseClaimReceiptsByFileNameAsync(
    string receiptID,
    string fileName,
    string contentType,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `receiptID` | `string` | Template, Required | (Required) Unique identifier for a Receipt |
| `fileName` | `string` | Template, Required | (Required) The name of the file being attached to the Receipt |
| `contentType` | `string` | Header, Required | (Required) The mime type of the attachment file you are retrieving i.e image/jpg, application/pdf |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string receiptID = "<uuid>";
string fileName = "<string>";
string contentType = "<string>";
string xeroTenantId = "<string>";
try
{
    string result = await fileNameController.AllowsYouToRetrieveAttachmentsOnExpenseClaimReceiptsByFileNameAsync(
        receiptID,
        fileName,
        contentType,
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


# Allows You to Update Attachment on Expense Claim Receipts by File Name

```csharp
AllowsYouToUpdateAttachmentOnExpenseClaimReceiptsByFileNameAsync(
    string receiptID,
    string fileName,
    string xeroTenantId,
    string body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `receiptID` | `string` | Template, Required | (Required) Unique identifier for a Receipt |
| `fileName` | `string` | Template, Required | (Required) The name of the file being attached to the Receipt |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | `string` | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
string receiptID = "<uuid>";
string fileName = "<string>";
string xeroTenantId = "<string>";
string body = "\"<byte>\"";
try
{
    string result = await fileNameController.AllowsYouToUpdateAttachmentOnExpenseClaimReceiptsByFileNameAsync(
        receiptID,
        fileName,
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
"\"{ \\\"Id\\\": \\\"aeca1ea8-8fd9-4757-96a6-397dc4957a69\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1552686602761)\\\\/\\\", \\\"Attachments\\\": [ { \\\"AttachmentID\\\": \\\"e02a84f6-b83a-4983-b3b9-35cd8880c7bc\\\", \\\"FileName\\\": \\\"HelloWorld.jpg\\\", \\\"Url\\\": \\\"https://api.xero.com/api.xro/2.0/Receipts/a44fd147-af4e-4fe8-a09a-55332df74162/Attachments/HelloWorld.jpg\\\", \\\"MimeType\\\": \\\"image/jpg\\\", \\\"ContentLength\\\": 2878711 } ] }\""
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`AFailedRequestDueToValidationErrorException`](../../doc/models/a-failed-request-due-to-validation-error-exception.md) |


# Allows You to Create Attachment on Expense Claim Receipts by File Name

```csharp
AllowsYouToCreateAttachmentOnExpenseClaimReceiptsByFileNameAsync(
    string receiptID,
    string fileName,
    string xeroTenantId,
    string body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `receiptID` | `string` | Template, Required | (Required) Unique identifier for a Receipt |
| `fileName` | `string` | Template, Required | (Required) The name of the file being attached to the Receipt |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | `string` | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
string receiptID = "<uuid>";
string fileName = "<string>";
string xeroTenantId = "<string>";
string body = "\"<byte>\"";
try
{
    string result = await fileNameController.AllowsYouToCreateAttachmentOnExpenseClaimReceiptsByFileNameAsync(
        receiptID,
        fileName,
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
"\"{ \\\"Id\\\": \\\"01c9a720-b1f1-4477-8de8-ff46d945fd1d\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1552686599884)\\\\/\\\", \\\"Attachments\\\": [ { \\\"AttachmentID\\\": \\\"3451e34c-66a6-42b0-91e2-88618bdc169b\\\", \\\"FileName\\\": \\\"foobar.jpg\\\", \\\"Url\\\": \\\"https://api.xero.com/api.xro/2.0/Receipts/a44fd147-af4e-4fe8-a09a-55332df74162/Attachments/foobar.jpg\\\", \\\"MimeType\\\": \\\"image/jpg\\\", \\\"ContentLength\\\": 2878711 } ] }\""
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`AFailedRequestDueToValidationErrorException`](../../doc/models/a-failed-request-due-to-validation-error-exception.md) |


# Allows You to Retrieve Specified Attachment on Repeating Invoices by File Name

```csharp
AllowsYouToRetrieveSpecifiedAttachmentOnRepeatingInvoicesByFileNameAsync(
    string repeatingInvoiceID,
    string fileName,
    string contentType,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `repeatingInvoiceID` | `string` | Template, Required | (Required) Unique identifier for a Repeating Invoice |
| `fileName` | `string` | Template, Required | (Required) The name of the file being attached to a Repeating Invoice |
| `contentType` | `string` | Header, Required | (Required) The mime type of the attachment file you are retrieving i.e image/jpg, application/pdf |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string repeatingInvoiceID = "<uuid>";
string fileName = "<string>";
string contentType = "<string>";
string xeroTenantId = "<string>";
try
{
    string result = await fileNameController.AllowsYouToRetrieveSpecifiedAttachmentOnRepeatingInvoicesByFileNameAsync(
        repeatingInvoiceID,
        fileName,
        contentType,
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


# Allows You to Update Specified Attachment on Repeating Invoices by File Name

```csharp
AllowsYouToUpdateSpecifiedAttachmentOnRepeatingInvoicesByFileNameAsync(
    string repeatingInvoiceID,
    string fileName,
    string xeroTenantId,
    string body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `repeatingInvoiceID` | `string` | Template, Required | (Required) Unique identifier for a Repeating Invoice |
| `fileName` | `string` | Template, Required | (Required) The name of the file being attached to a Repeating Invoice |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | `string` | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
string repeatingInvoiceID = "<uuid>";
string fileName = "<string>";
string xeroTenantId = "<string>";
string body = "\"<byte>\"";
try
{
    string result = await fileNameController.AllowsYouToUpdateSpecifiedAttachmentOnRepeatingInvoicesByFileNameAsync(
        repeatingInvoiceID,
        fileName,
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
"\"{ \\\"Id\\\": \\\"61b24d5c-4d6e-468f-9de1-abbc234b239a\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1553805873362)\\\\/\\\", \\\"Attachments\\\": [ { \\\"AttachmentID\\\": \\\"d086d5f4-9c3d-4edc-a87e-906248eeb652\\\", \\\"FileName\\\": \\\"HelloWorld.jpg\\\", \\\"Url\\\": \\\"https://api.xero.com/api.xro/2.0/RepeatingInvoices/428c0d75-909f-4b04-8403-a48dc27283b0/Attachments/HelloWorld.jpg\\\", \\\"MimeType\\\": \\\"image/jpg\\\", \\\"ContentLength\\\": 2878711 } ] }\""
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`AFailedRequestDueToValidationErrorException`](../../doc/models/a-failed-request-due-to-validation-error-exception.md) |


# Allows You to Create Attachment on Repeating Invoices by File Name

```csharp
AllowsYouToCreateAttachmentOnRepeatingInvoicesByFileNameAsync(
    string repeatingInvoiceID,
    string fileName,
    string xeroTenantId,
    string body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `repeatingInvoiceID` | `string` | Template, Required | (Required) Unique identifier for a Repeating Invoice |
| `fileName` | `string` | Template, Required | (Required) The name of the file being attached to a Repeating Invoice |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | `string` | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
string repeatingInvoiceID = "<uuid>";
string fileName = "<string>";
string xeroTenantId = "<string>";
string body = "\"<byte>\"";
try
{
    string result = await fileNameController.AllowsYouToCreateAttachmentOnRepeatingInvoicesByFileNameAsync(
        repeatingInvoiceID,
        fileName,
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
"\"{ \\\"Id\\\": \\\"219de8c0-ee70-48af-a000-594eba14b417\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1553805866696)\\\\/\\\", \\\"Attachments\\\": [ { \\\"AttachmentID\\\": \\\"e078e56c-9a2b-4f6c-a1fa-5d19b0dab611\\\", \\\"FileName\\\": \\\"foobar.jpg\\\", \\\"Url\\\": \\\"https://api.xero.com/api.xro/2.0/RepeatingInvoices/428c0d75-909f-4b04-8403-a48dc27283b0/Attachments/foobar.jpg\\\", \\\"MimeType\\\": \\\"image/jpg\\\", \\\"ContentLength\\\": 2878711 } ] }\""
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`AFailedRequestDueToValidationErrorException`](../../doc/models/a-failed-request-due-to-validation-error-exception.md) |

