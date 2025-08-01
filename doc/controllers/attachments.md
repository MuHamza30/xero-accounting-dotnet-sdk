# Attachments

```csharp
AttachmentsController attachmentsController = client.AttachmentsController;
```

## Class Name

`AttachmentsController`

## Methods

* [Allows You to Retrieve Attachments for Accounts](../../doc/controllers/attachments.md#allows-you-to-retrieve-attachments-for-accounts)
* [Allows You to Retrieve Specific Attachment on Account](../../doc/controllers/attachments.md#allows-you-to-retrieve-specific-attachment-on-account)
* [Allows You to Retrieve Any Attachments to Bank Transactions](../../doc/controllers/attachments.md#allows-you-to-retrieve-any-attachments-to-bank-transactions)
* [Allows You to Retrieve Attachments on a Specific Bank Transaction](../../doc/controllers/attachments.md#allows-you-to-retrieve-attachments-on-a-specific-bank-transaction)
* [Allows You to Retrieve Attachments From Bank Transfers](../../doc/controllers/attachments.md#allows-you-to-retrieve-attachments-from-bank-transfers)
* [Allows You to Retrieve Attachments on Bank Transfer](../../doc/controllers/attachments.md#allows-you-to-retrieve-attachments-on-bank-transfer)
* [Allows You to Retrieve Add and Update Contacts in a Xero Organisation](../../doc/controllers/attachments.md#allows-you-to-retrieve-add-and-update-contacts-in-a-xero-organisation)
* [Allows You to Retrieve Attachments on Contacts](../../doc/controllers/attachments.md#allows-you-to-retrieve-attachments-on-contacts)
* [Allows You to Retrieve Attachments for Credit Notes](../../doc/controllers/attachments.md#allows-you-to-retrieve-attachments-for-credit-notes)
* [Allows You to Retrieve Attachments on Credit Note](../../doc/controllers/attachments.md#allows-you-to-retrieve-attachments-on-credit-note)
* [Allows You to Retrieve Attachments on Invoices or Purchase Bills](../../doc/controllers/attachments.md#allows-you-to-retrieve-attachments-on-invoices-or-purchase-bills)
* [Allows You to Retrieve a Specified Attachment on Invoices or Purchase Bills by It S ID](../../doc/controllers/attachments.md#allows-you-to-retrieve-a-specified-attachment-on-invoices-or-purchase-bills-by-it-s-id)
* [Allows You to Retrieve Attachment for Manual Journals](../../doc/controllers/attachments.md#allows-you-to-retrieve-attachment-for-manual-journals)
* [Allows You to Retrieve Specified Attachment on Manual Journals](../../doc/controllers/attachments.md#allows-you-to-retrieve-specified-attachment-on-manual-journals)
* [Allows You to Retrieve Attachments for Purchase Orders](../../doc/controllers/attachments.md#allows-you-to-retrieve-attachments-for-purchase-orders)
* [Allows You to Retrieve Specific Attachment on Purchase Order](../../doc/controllers/attachments.md#allows-you-to-retrieve-specific-attachment-on-purchase-order)
* [Allows You to Retrieve Attachments for Quotes](../../doc/controllers/attachments.md#allows-you-to-retrieve-attachments-for-quotes)
* [Allows You to Retrieve Specific Attachment on Quote](../../doc/controllers/attachments.md#allows-you-to-retrieve-specific-attachment-on-quote)
* [Allows You to Retrieve Attachments for Expense Claim Receipts](../../doc/controllers/attachments.md#allows-you-to-retrieve-attachments-for-expense-claim-receipts)
* [Allows You to Retrieve Attachments on Expense Claim Receipts by ID](../../doc/controllers/attachments.md#allows-you-to-retrieve-attachments-on-expense-claim-receipts-by-id)
* [Allows You to Retrieve Attachments on Repeating Invoice](../../doc/controllers/attachments.md#allows-you-to-retrieve-attachments-on-repeating-invoice)
* [Allows You to Retrieve a Specified Attachments on Repeating Invoices](../../doc/controllers/attachments.md#allows-you-to-retrieve-a-specified-attachments-on-repeating-invoices)


# Allows You to Retrieve Attachments for Accounts

```csharp
AllowsYouToRetrieveAttachmentsForAccountsAsync(
    string accountID,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accountID` | `string` | Template, Required | (Required) Unique identifier for Account object |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string accountID = "<uuid>";
string xeroTenantId = "<string>";
try
{
    string result = await attachmentsController.AllowsYouToRetrieveAttachmentsForAccountsAsync(
        accountID,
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
"\"{ \\\"Id\\\": \\\"439c1573-3cd8-4697-a9f6-81fa651ee8f3\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Xero API Partner\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1550852630329)\\\\/\\\", \\\"Attachments\\\": [ { \\\"AttachmentID\\\": \\\"52a643be-cd5c-489f-9778-53a9fd337756\\\", \\\"FileName\\\": \\\"sample5.jpg\\\", \\\"Url\\\": \\\"https://api.xero.com/api.xro/2.0/Accounts/da962997-a8bd-4dff-9616-01cdc199283f/Attachments/sample5.jpg\\\", \\\"MimeType\\\": \\\"image/jpg\\\", \\\"ContentLength\\\": 2878711 } ] }\""
```


# Allows You to Retrieve Specific Attachment on Account

```csharp
AllowsYouToRetrieveSpecificAttachmentOnAccountAsync(
    string accountID,
    string attachmentID,
    string contentType,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accountID` | `string` | Template, Required | (Required) Unique identifier for Account object |
| `attachmentID` | `string` | Template, Required | (Required) Unique identifier for Attachment object |
| `contentType` | `string` | Header, Required | (Required) The mime type of the attachment file you are retrieving i.e image/jpg, application/pdf |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string accountID = "<uuid>";
string attachmentID = "<uuid>";
string contentType = "<string>";
string xeroTenantId = "<string>";
try
{
    string result = await attachmentsController.AllowsYouToRetrieveSpecificAttachmentOnAccountAsync(
        accountID,
        attachmentID,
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


# Allows You to Retrieve Any Attachments to Bank Transactions

```csharp
AllowsYouToRetrieveAnyAttachmentsToBankTransactionsAsync(
    string bankTransactionID,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `bankTransactionID` | `string` | Template, Required | (Required) Xero generated unique identifier for a bank transaction |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string bankTransactionID = "<uuid>";
string xeroTenantId = "<string>";
try
{
    string result = await attachmentsController.AllowsYouToRetrieveAnyAttachmentsToBankTransactionsAsync(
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
"\"{ \\\"Id\\\": \\\"c50798e1-29e9-4a30-a452-bb6e42e400c8\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Xero API Partner\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1551303999577)\\\\/\\\", \\\"Attachments\\\": [ { \\\"AttachmentID\\\": \\\"4508a692-e52c-4ad8-a138-2f13e22bf57b\\\", \\\"FileName\\\": \\\"sample5.jpg\\\", \\\"Url\\\": \\\"https://api.xero.com/api.xro/2.0/BankTransactions/db54aab0-ad40-4ced-bcff-0940ba20db2c/Attachments/sample5.jpg\\\", \\\"MimeType\\\": \\\"image/jpg\\\", \\\"ContentLength\\\": 2878711 }, { \\\"AttachmentID\\\": \\\"45dd3143-9856-42d2-9a6c-53814f67a33e\\\", \\\"FileName\\\": \\\"sample2.jpg\\\", \\\"Url\\\": \\\"https://api.xero.com/api.xro/2.0/BankTransactions/db54aab0-ad40-4ced-bcff-0940ba20db2c/Attachments/sample2.jpg\\\", \\\"MimeType\\\": \\\"image/jpg\\\", \\\"ContentLength\\\": 2878711 } ] }\""
```


# Allows You to Retrieve Attachments on a Specific Bank Transaction

```csharp
AllowsYouToRetrieveAttachmentsOnASpecificBankTransactionAsync(
    string bankTransactionID,
    string attachmentID,
    string contentType,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `bankTransactionID` | `string` | Template, Required | (Required) Xero generated unique identifier for a bank transaction |
| `attachmentID` | `string` | Template, Required | (Required) Xero generated unique identifier for an attachment |
| `contentType` | `string` | Header, Required | (Required) The mime type of the attachment file you are retrieving i.e image/jpg, application/pdf |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string bankTransactionID = "<uuid>";
string attachmentID = "<uuid>";
string contentType = "<string>";
string xeroTenantId = "<string>";
try
{
    string result = await attachmentsController.AllowsYouToRetrieveAttachmentsOnASpecificBankTransactionAsync(
        bankTransactionID,
        attachmentID,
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


# Allows You to Retrieve Attachments From Bank Transfers

```csharp
AllowsYouToRetrieveAttachmentsFromBankTransfersAsync(
    string bankTransferID,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `bankTransferID` | `string` | Template, Required | (Required) Xero generated unique identifier for a bank transfer |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string bankTransferID = "<uuid>";
string xeroTenantId = "<string>";
try
{
    string result = await attachmentsController.AllowsYouToRetrieveAttachmentsFromBankTransfersAsync(
        bankTransferID,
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
"\"{ \\\"Id\\\": \\\"5cb6b587-7b02-46b6-97fe-d8ad8f20321b\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Xero API Partner\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1551397557272)\\\\/\\\", \\\"Attachments\\\": [ { \\\"AttachmentID\\\": \\\"e05a6fd8-0e47-47a9-9799-b809c8267260\\\", \\\"FileName\\\": \\\"HelloWorld.jpg\\\", \\\"Url\\\": \\\"https://api.xero.com/api.xro/2.0/BankTransfers/6221458a-ef7a-4d5f-9b1c-1b96ce03833c/Attachments/HelloWorld.jpg\\\", \\\"MimeType\\\": \\\"image/jpg\\\", \\\"ContentLength\\\": 2878711 } ] }\""
```


# Allows You to Retrieve Attachments on Bank Transfer

```csharp
AllowsYouToRetrieveAttachmentsOnBankTransferAsync(
    string bankTransferID,
    string attachmentID,
    string contentType,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `bankTransferID` | `string` | Template, Required | (Required) Xero generated unique identifier for a bank transfer |
| `attachmentID` | `string` | Template, Required | (Required) Xero generated unique identifier for an Attachment to a bank transfer |
| `contentType` | `string` | Header, Required | (Required) The mime type of the attachment file you are retrieving i.e image/jpg, application/pdf |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string bankTransferID = "<uuid>";
string attachmentID = "<uuid>";
string contentType = "<string>";
string xeroTenantId = "<string>";
try
{
    string result = await attachmentsController.AllowsYouToRetrieveAttachmentsOnBankTransferAsync(
        bankTransferID,
        attachmentID,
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


# Allows You to Retrieve Add and Update Contacts in a Xero Organisation

```csharp
AllowsYouToRetrieveAddAndUpdateContactsInAXeroOrganisationAsync(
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
    string result = await attachmentsController.AllowsYouToRetrieveAddAndUpdateContactsInAXeroOrganisationAsync(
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
"\"{ \\\"Id\\\": \\\"0f63b631-a205-496d-b1d2-e6b13a9b497b\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Xero API Partner\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1551483890413)\\\\/\\\", \\\"Attachments\\\": [ { \\\"AttachmentID\\\": \\\"04e0a3e3-b116-456a-9f32-9706f0d33afa\\\", \\\"FileName\\\": \\\"sample5.jpg\\\", \\\"Url\\\": \\\"https://api.xero.com/api.xro/2.0/Contacts/8138a266-fb42-49b2-a104-014b7045753d/Attachments/sample5.jpg\\\", \\\"MimeType\\\": \\\"image/jpg\\\", \\\"ContentLength\\\": 2878711 } ] }\""
```


# Allows You to Retrieve Attachments on Contacts

```csharp
AllowsYouToRetrieveAttachmentsOnContactsAsync(
    string contactID,
    string attachmentID,
    string contentType,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `contactID` | `string` | Template, Required | (Required) Unique identifier for a Contact |
| `attachmentID` | `string` | Template, Required | (Required) Unique identifier for a Attachment |
| `contentType` | `string` | Header, Required | (Required) The mime type of the attachment file you are retrieving i.e image/jpg, application/pdf |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string contactID = "<uuid>";
string attachmentID = "<uuid>";
string contentType = "<string>";
string xeroTenantId = "<string>";
try
{
    string result = await attachmentsController.AllowsYouToRetrieveAttachmentsOnContactsAsync(
        contactID,
        attachmentID,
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


# Allows You to Retrieve Attachments for Credit Notes

```csharp
AllowsYouToRetrieveAttachmentsForCreditNotesAsync(
    string creditNoteID,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `creditNoteID` | `string` | Template, Required | (Required) Unique identifier for a Credit Note |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string creditNoteID = "<uuid>";
string xeroTenantId = "<string>";
try
{
    string result = await attachmentsController.AllowsYouToRetrieveAttachmentsForCreditNotesAsync(
        creditNoteID,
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
"\"{ \\\"Id\\\": \\\"2bb15054-3868-4f85-a9c6-0402ec8c1201\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1551822670731)\\\\/\\\", \\\"Attachments\\\": [ { \\\"AttachmentID\\\": \\\"b7eb1fc9-a0f9-4e8e-9373-6689f5350832\\\", \\\"FileName\\\": \\\"HelloWorld.png\\\", \\\"Url\\\": \\\"https://api.xero.com/api.xro/2.0/CreditNotes/249f15fa-f2a7-4acc-8769-0984103f2225/Attachments/HelloWorld.png\\\", \\\"MimeType\\\": \\\"image/png\\\", \\\"ContentLength\\\": 76091 } ] }\""
```


# Allows You to Retrieve Attachments on Credit Note

```csharp
AllowsYouToRetrieveAttachmentsOnCreditNoteAsync(
    string creditNoteID,
    string attachmentID,
    string contentType,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `creditNoteID` | `string` | Template, Required | (Required) Unique identifier for a Credit Note |
| `attachmentID` | `string` | Template, Required | (Required) Unique identifier for a Attachment |
| `contentType` | `string` | Header, Required | (Required) The mime type of the attachment file you are retrieving i.e image/jpg, application/pdf |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string creditNoteID = "<uuid>";
string attachmentID = "<uuid>";
string contentType = "<string>";
string xeroTenantId = "<string>";
try
{
    string result = await attachmentsController.AllowsYouToRetrieveAttachmentsOnCreditNoteAsync(
        creditNoteID,
        attachmentID,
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


# Allows You to Retrieve Attachments on Invoices or Purchase Bills

```csharp
AllowsYouToRetrieveAttachmentsOnInvoicesOrPurchaseBillsAsync(
    string invoiceID,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `invoiceID` | `string` | Template, Required | (Required) Unique identifier for an Invoice |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string invoiceID = "<uuid>";
string xeroTenantId = "<string>";
try
{
    string result = await attachmentsController.AllowsYouToRetrieveAttachmentsOnInvoicesOrPurchaseBillsAsync(
        invoiceID,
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
"\" { \\\"Id\\\": \\\"7e357a45-69f5-4e8f-8d7b-15da8ef50aab\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1552330258523)\\\\/\\\", \\\"Attachments\\\": [ { \\\"AttachmentID\\\": \\\"9808ad7f-c8d4-41cf-995e-bc29cb76fd2c\\\", \\\"FileName\\\": \\\"foobar.jpg\\\", \\\"Url\\\": \\\"https://api.xero.com/api.xro/2.0/Invoices/4074292c-09b3-456d-84e7-add864c6c39b/Attachments/foobar.jpg\\\", \\\"MimeType\\\": \\\"image/jpg\\\", \\\"ContentLength\\\": 2878711 }, { \\\"AttachmentID\\\": \\\"5a500c1a-5a02-48de-939e-1d234fd170d4\\\", \\\"FileName\\\": \\\"sample5.jpg\\\", \\\"Url\\\": \\\"https://api.xero.com/api.xro/2.0/Invoices/4074292c-09b3-456d-84e7-add864c6c39b/Attachments/sample5.jpg\\\", \\\"MimeType\\\": \\\"image/jpg\\\", \\\"ContentLength\\\": 2878711 } ] } \""
```


# Allows You to Retrieve a Specified Attachment on Invoices or Purchase Bills by It S ID

```csharp
AllowsYouToRetrieveASpecifiedAttachmentOnInvoicesOrPurchaseBillsByItSIDAsync(
    string invoiceID,
    string attachmentID,
    string contentType,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `invoiceID` | `string` | Template, Required | (Required) Unique identifier for an Invoice |
| `attachmentID` | `string` | Template, Required | (Required) Unique identifier for an Attachment |
| `contentType` | `string` | Header, Required | (Required) The mime type of the attachment file you are retrieving i.e image/jpg, application/pdf |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string invoiceID = "<uuid>";
string attachmentID = "<uuid>";
string contentType = "<string>";
string xeroTenantId = "<string>";
try
{
    string result = await attachmentsController.AllowsYouToRetrieveASpecifiedAttachmentOnInvoicesOrPurchaseBillsByItSIDAsync(
        invoiceID,
        attachmentID,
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


# Allows You to Retrieve Attachment for Manual Journals

```csharp
AllowsYouToRetrieveAttachmentForManualJournalsAsync(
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
    string result = await attachmentsController.AllowsYouToRetrieveAttachmentForManualJournalsAsync(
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
"\"{ \\\"Id\\\": \\\"5fa4b3ef-7945-45a7-9bab-10e830673dfb\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1552404121471)\\\\/\\\", \\\"Attachments\\\": [ { \\\"AttachmentID\\\": \\\"16e86f32-3e25-4209-8662-c0dfd91b654c\\\", \\\"FileName\\\": \\\"HelloWorld.jpg\\\", \\\"Url\\\": \\\"https://api.xero.com/api.xro/2.0/ManualJournals/0b159335-606b-485f-b51b-97b3b32bad32/Attachments/HelloWorld.jpg\\\", \\\"MimeType\\\": \\\"image/jpg\\\", \\\"ContentLength\\\": 2878711 }, { \\\"AttachmentID\\\": \\\"ff7c439e-a057-4807-ac2c-b558d7df7511\\\", \\\"FileName\\\": \\\"foobar.jpg\\\", \\\"Url\\\": \\\"https://api.xero.com/api.xro/2.0/ManualJournals/0b159335-606b-485f-b51b-97b3b32bad32/Attachments/foobar.jpg\\\", \\\"MimeType\\\": \\\"image/jpg\\\", \\\"ContentLength\\\": 2878711 } ] }\""
```


# Allows You to Retrieve Specified Attachment on Manual Journals

```csharp
AllowsYouToRetrieveSpecifiedAttachmentOnManualJournalsAsync(
    string manualJournalID,
    string attachmentID,
    string contentType,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `manualJournalID` | `string` | Template, Required | (Required) Unique identifier for a ManualJournal |
| `attachmentID` | `string` | Template, Required | (Required) Unique identifier for a Attachment |
| `contentType` | `string` | Header, Required | (Required) The mime type of the attachment file you are retrieving i.e image/jpg, application/pdf |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string manualJournalID = "<uuid>";
string attachmentID = "<uuid>";
string contentType = "<string>";
string xeroTenantId = "<string>";
try
{
    string result = await attachmentsController.AllowsYouToRetrieveSpecifiedAttachmentOnManualJournalsAsync(
        manualJournalID,
        attachmentID,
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


# Allows You to Retrieve Attachments for Purchase Orders

```csharp
AllowsYouToRetrieveAttachmentsForPurchaseOrdersAsync(
    string purchaseOrderID,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `purchaseOrderID` | `string` | Template, Required | (Required) Unique identifier for Purchase Orders object |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string purchaseOrderID = "<uuid>";
string xeroTenantId = "<string>";
try
{
    string result = await attachmentsController.AllowsYouToRetrieveAttachmentsForPurchaseOrdersAsync(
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
"\"{ \\\"Id\\\": \\\"dfc29f55-8ddd-4921-a82c-bcc0798d207f\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Xero API Partner\\\", \\\"DateTimeUTC\\\": \\\"/Date(1602100184437)/\\\", \\\"Attachments\\\": [ { \\\"AttachmentID\\\": \\\"dce4eaa7-c8a9-4867-9434-95832b427d3b\\\", \\\"FileName\\\": \\\"xero-dev1.png\\\", \\\"Url\\\": \\\"https://api.xero.com/api.xro/2.0/PurchaseOrders/93369c9b-c481-4e21-aaab-bb19e9a26efe/Attachments/2D_2.png\\\", \\\"MimeType\\\": \\\"image/png\\\", \\\"ContentLength\\\": 98715 }, { \\\"AttachmentID\\\": \\\"e58bd37b-e47f-451a-a42c-f946ef229c3e\\\", \\\"FileName\\\": \\\"xero-dev2.png\\\", \\\"Url\\\": \\\"https://api.xero.com/api.xro/2.0/PurchaseOrders/93369c9b-c481-4e21-aaab-bb19e9a26efe/Attachments/2D.png\\\", \\\"MimeType\\\": \\\"image/png\\\", \\\"ContentLength\\\": 82529 }, { \\\"AttachmentID\\\": \\\"c8faa564-223f-45e4-a5a1-94430a5b52c1\\\", \\\"FileName\\\": \\\"xero-dev3.png\\\", \\\"Url\\\": \\\"https://api.xero.com/api.xro/2.0/PurchaseOrders/93369c9b-c481-4e21-aaab-bb19e9a26efe/Attachments/Screen%20Shot%202020-09-12%20at%204.31.14%20pm.png\\\", \\\"MimeType\\\": \\\"image/png\\\", \\\"ContentLength\\\": 146384 } ] }\""
```


# Allows You to Retrieve Specific Attachment on Purchase Order

```csharp
AllowsYouToRetrieveSpecificAttachmentOnPurchaseOrderAsync(
    string purchaseOrderID,
    string attachmentID,
    string contentType,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `purchaseOrderID` | `string` | Template, Required | (Required) Unique identifier for Purchase Order object |
| `attachmentID` | `string` | Template, Required | (Required) Unique identifier for Attachment object |
| `contentType` | `string` | Header, Required | (Required) The mime type of the attachment file you are retrieving i.e image/jpg, application/pdf |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string purchaseOrderID = "<uuid>";
string attachmentID = "<uuid>";
string contentType = "<string>";
string xeroTenantId = "<string>";
try
{
    string result = await attachmentsController.AllowsYouToRetrieveSpecificAttachmentOnPurchaseOrderAsync(
        purchaseOrderID,
        attachmentID,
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


# Allows You to Retrieve Attachments for Quotes

```csharp
AllowsYouToRetrieveAttachmentsForQuotesAsync(
    string quoteID,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `quoteID` | `string` | Template, Required | (Required) Unique identifier for Quote object |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string quoteID = "<uuid>";
string xeroTenantId = "<string>";
try
{
    string result = await attachmentsController.AllowsYouToRetrieveAttachmentsForQuotesAsync(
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
"\"{ \\\"Id\\\": \\\"439c1573-3cd8-4697-a9f6-81fa651ee8f3\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Xero API Partner\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1550852630329)\\\\/\\\", \\\"Attachments\\\": [ { \\\"AttachmentID\\\": \\\"52a643be-cd5c-489f-9778-53a9fd337756\\\", \\\"FileName\\\": \\\"sample5.jpg\\\", \\\"Url\\\": \\\"https://api.xero.com/api.xro/2.0/Quotes/da962997-a8bd-4dff-9616-01cdc199283f/Attachments/sample5.jpg\\\", \\\"MimeType\\\": \\\"image/jpg\\\", \\\"ContentLength\\\": 2878711 } ] }\""
```


# Allows You to Retrieve Specific Attachment on Quote

```csharp
AllowsYouToRetrieveSpecificAttachmentOnQuoteAsync(
    string quoteID,
    string attachmentID,
    string contentType,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `quoteID` | `string` | Template, Required | (Required) Unique identifier for Quote object |
| `attachmentID` | `string` | Template, Required | (Required) Unique identifier for Attachment object |
| `contentType` | `string` | Header, Required | (Required) The mime type of the attachment file you are retrieving i.e image/jpg, application/pdf |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string quoteID = "<uuid>";
string attachmentID = "<uuid>";
string contentType = "<string>";
string xeroTenantId = "<string>";
try
{
    string result = await attachmentsController.AllowsYouToRetrieveSpecificAttachmentOnQuoteAsync(
        quoteID,
        attachmentID,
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


# Allows You to Retrieve Attachments for Expense Claim Receipts

```csharp
AllowsYouToRetrieveAttachmentsForExpenseClaimReceiptsAsync(
    string receiptID,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `receiptID` | `string` | Template, Required | (Required) Unique identifier for a Receipt |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string receiptID = "<uuid>";
string xeroTenantId = "<string>";
try
{
    string result = await attachmentsController.AllowsYouToRetrieveAttachmentsForExpenseClaimReceiptsAsync(
        receiptID,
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
"\"{ \\\"Id\\\": \\\"d379c04d-d3aa-4034-95b8-af69a449bd78\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1552686430436)\\\\/\\\", \\\"Attachments\\\": [ { \\\"AttachmentID\\\": \\\"11e5ca6b-d38c-42ab-a29f-c1710d171aa1\\\", \\\"FileName\\\": \\\"giphy.gif\\\", \\\"Url\\\": \\\"https://api.xero.com/api.xro/2.0/Receipts/7923c00d-163d-404c-a608-af3de333db29/Attachments/giphy.gif\\\", \\\"MimeType\\\": \\\"image/gif\\\", \\\"ContentLength\\\": 495727 } ] }\""
```


# Allows You to Retrieve Attachments on Expense Claim Receipts by ID

```csharp
AllowsYouToRetrieveAttachmentsOnExpenseClaimReceiptsByIDAsync(
    string receiptID,
    string attachmentID,
    string contentType,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `receiptID` | `string` | Template, Required | (Required) Unique identifier for a Receipt |
| `attachmentID` | `string` | Template, Required | (Required) Unique identifier for a Attachment |
| `contentType` | `string` | Header, Required | (Required) The mime type of the attachment file you are retrieving i.e image/jpg, application/pdf |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string receiptID = "<uuid>";
string attachmentID = "<uuid>";
string contentType = "<string>";
string xeroTenantId = "<string>";
try
{
    string result = await attachmentsController.AllowsYouToRetrieveAttachmentsOnExpenseClaimReceiptsByIDAsync(
        receiptID,
        attachmentID,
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


# Allows You to Retrieve Attachments on Repeating Invoice

```csharp
AllowsYouToRetrieveAttachmentsOnRepeatingInvoiceAsync(
    string repeatingInvoiceID,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `repeatingInvoiceID` | `string` | Template, Required | (Required) Unique identifier for a Repeating Invoice |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string repeatingInvoiceID = "<uuid>";
string xeroTenantId = "<string>";
try
{
    string result = await attachmentsController.AllowsYouToRetrieveAttachmentsOnRepeatingInvoiceAsync(
        repeatingInvoiceID,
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
"\"{ \\\"Id\\\": \\\"b88b807b-3087-474b-a4f9-d8f1b4f5a899\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1553805762049)\\\\/\\\", \\\"Attachments\\\": [ { \\\"AttachmentID\\\": \\\"2a488b0f-3966-4b6e-a7e1-b6d3286351f2\\\", \\\"FileName\\\": \\\"HelloWorld.jpg\\\", \\\"Url\\\": \\\"https://api.xero.com/api.xro/2.0/RepeatingInvoices/428c0d75-909f-4b04-8403-a48dc27283b0/Attachments/HelloWorld.jpg\\\", \\\"MimeType\\\": \\\"image/jpg\\\", \\\"ContentLength\\\": 2878711 }, { \\\"AttachmentID\\\": \\\"48294e40-bfd2-4027-a365-f034383cb7aa\\\", \\\"FileName\\\": \\\"foobar.jpg\\\", \\\"Url\\\": \\\"https://api.xero.com/api.xro/2.0/RepeatingInvoices/428c0d75-909f-4b04-8403-a48dc27283b0/Attachments/foobar.jpg\\\", \\\"MimeType\\\": \\\"image/jpg\\\", \\\"ContentLength\\\": 2878711 }, { \\\"AttachmentID\\\": \\\"528e978a-87b8-44c4-9465-9456ec2f7ee6\\\", \\\"FileName\\\": \\\"helo-heros.jpg\\\", \\\"Url\\\": \\\"https://api.xero.com/api.xro/2.0/RepeatingInvoices/428c0d75-909f-4b04-8403-a48dc27283b0/Attachments/helo-heros.jpg\\\", \\\"MimeType\\\": \\\"image/jpeg\\\", \\\"ContentLength\\\": 2878711 } ] }\""
```


# Allows You to Retrieve a Specified Attachments on Repeating Invoices

```csharp
AllowsYouToRetrieveASpecifiedAttachmentsOnRepeatingInvoicesAsync(
    string repeatingInvoiceID,
    string attachmentID,
    string contentType,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `repeatingInvoiceID` | `string` | Template, Required | (Required) Unique identifier for a Repeating Invoice |
| `attachmentID` | `string` | Template, Required | (Required) Unique identifier for a Attachment |
| `contentType` | `string` | Header, Required | (Required) The mime type of the attachment file you are retrieving i.e image/jpg, application/pdf |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string repeatingInvoiceID = "<uuid>";
string attachmentID = "<uuid>";
string contentType = "<string>";
string xeroTenantId = "<string>";
try
{
    string result = await attachmentsController.AllowsYouToRetrieveASpecifiedAttachmentsOnRepeatingInvoicesAsync(
        repeatingInvoiceID,
        attachmentID,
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

