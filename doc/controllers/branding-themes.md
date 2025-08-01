# Branding Themes

```csharp
BrandingThemesController brandingThemesController = client.BrandingThemesController;
```

## Class Name

`BrandingThemesController`


# Allows You to Retrieve All the Branding Themes

```csharp
AllowsYouToRetrieveAllTheBrandingThemesAsync(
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
    string result = await brandingThemesController.AllowsYouToRetrieveAllTheBrandingThemesAsync(xeroTenantId);
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```

## Example Response

```
"\"{ \\\"Id\\\": \\\"d1a1beea-bdfe-4ee4-9dbc-27226a26cd68\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Xero API Partner\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1550881711906)\\\\/\\\", \\\"BrandingThemes\\\": [ { \\\"BrandingThemeID\\\": \\\"dabc7637-62c1-4941-8a6e-ee44fa5090e7\\\", \\\"Name\\\": \\\"Standard\\\", \\\"SortOrder\\\": 0, \\\"CreatedDateUTC\\\": \\\"\\\\/Date(1464967643813+0000)\\\\/\\\" } ] }\""
```

