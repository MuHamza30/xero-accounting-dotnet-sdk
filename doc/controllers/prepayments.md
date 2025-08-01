# Prepayments

```csharp
PrepaymentsController prepaymentsController = client.PrepaymentsController;
```

## Class Name

`PrepaymentsController`


# Allows You to Retrieve Prepayments

```csharp
AllowsYouToRetrievePrepaymentsAsync(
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
| `page` | `string` | Query, Required | e.g. page=1 – Up to 100 prepayments will be returned in a single API call with line items shown for each overpayment |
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
    string result = await prepaymentsController.AllowsYouToRetrievePrepaymentsAsync(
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
"\"{ \\\"Id\\\": \\\"d7a9ca0c-6159-4c26-ad2e-715440c50b7d\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1552489227595)\\\\/\\\", \\\"Prepayments\\\": [ { \\\"PrepaymentID\\\": \\\"ce0cddef-cf5a-4e59-b638-f225679115a7\\\", \\\"ID\\\": \\\"ce0cddef-cf5a-4e59-b638-f225679115a7\\\", \\\"Type\\\": \\\"RECEIVE-PREPAYMENT\\\", \\\"Reference\\\": \\\"INV-0011\\\", \\\"RemainingCredit\\\": 3450.00, \\\"Allocations\\\": [], \\\"Payments\\\": [], \\\"HasAttachments\\\": true, \\\"Contact\\\": { \\\"ContactID\\\": \\\"be392c72-c121-4f83-9512-03ac71e54c20\\\", \\\"Name\\\": \\\"Luke Skywalker\\\", \\\"Addresses\\\": [], \\\"Phones\\\": [], \\\"ContactGroups\\\": [], \\\"ContactPersons\\\": [], \\\"HasValidationErrors\\\": false }, \\\"DateString\\\": \\\"2019-03-13T00:00:00\\\", \\\"Date\\\": \\\"\\\\/Date(1552435200000+0000)\\\\/\\\", \\\"Status\\\": \\\"AUTHORISED\\\", \\\"LineAmountTypes\\\": \\\"Exclusive\\\", \\\"LineItems\\\": [], \\\"SubTotal\\\": 3000.00, \\\"TotalTax\\\": 450.00, \\\"Total\\\": 3450.00, \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1552489187730+0000)\\\\/\\\", \\\"CurrencyCode\\\": \\\"NZD\\\" } ] }\""
```

