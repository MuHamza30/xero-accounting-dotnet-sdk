# Organisation

```csharp
OrganisationController organisationController = client.OrganisationController;
```

## Class Name

`OrganisationController`

## Methods

* [Allows You to Retrieve Organisation Details](../../doc/controllers/organisation.md#allows-you-to-retrieve-organisation-details)
* [Retrieve a List of the Key Actions Your App Has Permission to Perform in the Connected Organisation](../../doc/controllers/organisation.md#retrieve-a-list-of-the-key-actions-your-app-has-permission-to-perform-in-the-connected-organisation)
* [Allows You to Verify If an Organisation Is Using Contruction Industry Scheme You Can Retrieve the CIS Settings for the Organistaion](../../doc/controllers/organisation.md#allows-you-to-verify-if-an-organisation-is-using-contruction-industry-scheme-you-can-retrieve-the-cis-settings-for-the-organistaion)


# Allows You to Retrieve Organisation Details

:information_source: **Note** This endpoint does not require authentication.

```csharp
AllowsYouToRetrieveOrganisationDetailsAsync()
```

## Response Type

`Task<string>`

## Example Usage

```csharp
try
{
    string result = await organisationController.AllowsYouToRetrieveOrganisationDetailsAsync();
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```

## Example Response

```
"\"{ \\\"Id\\\": \\\"27b7a645-a3ee-43c8-b2c6-a2fa7b84c8c5\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1552404447003)\\\\/\\\", \\\"Organisations\\\": [ { \\\"APIKey\\\": \\\"CTJ60UH519MXQIXEJSDPDALS3EOZ5Y\\\", \\\"Name\\\": \\\"Dev Evangelist - Sid Test 3 (NZ-2016-02)\\\", \\\"LegalName\\\": \\\"Dev Evangelist - Sid Test 3 (NZ-2016-02)\\\", \\\"PaysTax\\\": true, \\\"Version\\\": \\\"NZ\\\", \\\"OrganisationType\\\": \\\"COMPANY\\\", \\\"BaseCurrency\\\": \\\"NZD\\\", \\\"CountryCode\\\": \\\"NZ\\\", \\\"IsDemoCompany\\\": false, \\\"OrganisationStatus\\\": \\\"ACTIVE\\\", \\\"TaxNumber\\\": \\\"071-138-054\\\", \\\"FinancialYearEndDay\\\": 31, \\\"FinancialYearEndMonth\\\": 3, \\\"SalesTaxBasis\\\": \\\"PAYMENTS\\\", \\\"SalesTaxPeriod\\\": \\\"TWOMONTHS\\\", \\\"DefaultSalesTax\\\": \\\"Tax Exclusive\\\", \\\"DefaultPurchasesTax\\\": \\\"Tax Exclusive\\\", \\\"PeriodLockDate\\\": \\\"\\\\/Date(1546214400000+0000)\\\\/\\\", \\\"EndOfYearLockDate\\\": \\\"\\\\/Date(1546214400000+0000)\\\\/\\\", \\\"CreatedDateUTC\\\": \\\"\\\\/Date(1455827393000)\\\\/\\\", \\\"OrganisationEntityType\\\": \\\"COMPANY\\\", \\\"Timezone\\\": \\\"NEWZEALANDSTANDARDTIME\\\", \\\"ShortCode\\\": \\\"!mBdtL\\\", \\\"OrganisationID\\\": \\\"b2c885a9-4bb9-4a00-9b6e-6c2bf60b1a2b\\\", \\\"Edition\\\": \\\"BUSINESS\\\", \\\"Class\\\": \\\"PREMIUM\\\", \\\"Addresses\\\": [], \\\"Phones\\\": [], \\\"ExternalLinks\\\": [], \\\"PaymentTerms\\\": {} } ] }\""
```


# Retrieve a List of the Key Actions Your App Has Permission to Perform in the Connected Organisation

```csharp
RetrieveAListOfTheKeyActionsYourAppHasPermissionToPerformInTheConnectedOrganisationAsync(
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string xeroTenantId = "<string>";
try
{
    string result = await organisationController.RetrieveAListOfTheKeyActionsYourAppHasPermissionToPerformInTheConnectedOrganisationAsync(xeroTenantId);
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```

## Example Response

```
"\"{ \\\"Id\\\": \\\"f02c0dd1-1917-4d57-9853-997f6bcaf2bc\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Java OA2 dev 01\\\", \\\"DateTimeUTC\\\": \\\"/Date(1602883301013)/\\\", \\\"Actions\\\": [ { \\\"Name\\\": \\\"CreateApprovedInvoice\\\", \\\"Status\\\": \\\"ALLOWED\\\" }, { \\\"Name\\\": \\\"CreateDraftPurchaseOrder\\\", \\\"Status\\\": \\\"ALLOWED\\\" }, { \\\"Name\\\": \\\"CreateApprovedBill\\\", \\\"Status\\\": \\\"ALLOWED\\\" }, { \\\"Name\\\": \\\"AttachFilesIntoInvoice\\\", \\\"Status\\\": \\\"ALLOWED\\\" }, { \\\"Name\\\": \\\"UseMulticurrency\\\", \\\"Status\\\": \\\"ALLOWED\\\" }, { \\\"Name\\\": \\\"CreateDraftInvoice\\\", \\\"Status\\\": \\\"ALLOWED\\\" }, { \\\"Name\\\": \\\"CreateRepeatingInvoice\\\", \\\"Status\\\": \\\"ALLOWED\\\" }, { \\\"Name\\\": \\\"CreateRepeatingBill\\\", \\\"Status\\\": \\\"ALLOWED\\\" }, { \\\"Name\\\": \\\"CreateSentQuote\\\", \\\"Status\\\": \\\"ALLOWED\\\" }, { \\\"Name\\\": \\\"CreateInvoicePayment\\\", \\\"Status\\\": \\\"ALLOWED\\\" }, { \\\"Name\\\": \\\"CreateApprovedPurchaseOrder\\\", \\\"Status\\\": \\\"ALLOWED\\\" }, { \\\"Name\\\": \\\"CreateDraftQuote\\\", \\\"Status\\\": \\\"ALLOWED\\\" }, { \\\"Name\\\": \\\"CreateDraftBill\\\", \\\"Status\\\": \\\"ALLOWED\\\" } ] }\""
```


# Allows You to Verify If an Organisation Is Using Contruction Industry Scheme You Can Retrieve the CIS Settings for the Organistaion

```csharp
AllowsYouToVerifyIfAnOrganisationIsUsingContructionIndustrySchemeYouCanRetrieveTheCISSettingsForTheOrganistaionAsync(
    string organisationID,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `organisationID` | `string` | Template, Required | (Required) The unique Xero identifier for an organisation |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

[`Task<Models.SuccessReturnResponseOfTypeOrganisationArrayWithSpecifiedOrganisation>`](../../doc/models/success-return-response-of-type-organisation-array-with-specified-organisation.md)

## Example Usage

```csharp
string organisationID = "<uuid>";
string xeroTenantId = "<string>";
try
{
    SuccessReturnResponseOfTypeOrganisationArrayWithSpecifiedOrganisation result = await organisationController.AllowsYouToVerifyIfAnOrganisationIsUsingContructionIndustrySchemeYouCanRetrieveTheCISSettingsForTheOrganistaionAsync(
        organisationID,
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
  "CISContractorEnabled": false,
  "CISSubContractorEnabled": false,
  "Rate": -71607470.75860843
}
```

