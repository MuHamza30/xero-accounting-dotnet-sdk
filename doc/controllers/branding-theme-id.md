# Branding Theme ID

```csharp
BrandingThemeIDController brandingThemeIDController = client.BrandingThemeIDController;
```

## Class Name

`BrandingThemeIDController`


# Allows You to Retrieve a Specific Branding Themes

```csharp
AllowsYouToRetrieveASpecificBrandingThemesAsync(
    string brandingThemeID,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `brandingThemeID` | `string` | Template, Required | (Required) Unique identifier for a Branding Theme |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string brandingThemeID = "<uuid>";
string xeroTenantId = "<string>";
try
{
    string result = await brandingThemeIDController.AllowsYouToRetrieveASpecificBrandingThemesAsync(
        brandingThemeID,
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
"\"{ \\\"Id\\\": \\\"df671650-cf14-4a7f-b609-4166933719bc\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Xero API Partner\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1550881713071)\\\\/\\\", \\\"BrandingThemes\\\": [ { \\\"BrandingThemeID\\\": \\\"dabc7637-62c1-4941-8a6e-ee44fa5090e7\\\", \\\"Name\\\": \\\"Standard\\\", \\\"SortOrder\\\": 0, \\\"CreatedDateUTC\\\": \\\"\\\\/Date(1464967643813+0000)\\\\/\\\" } ] }\""
```

