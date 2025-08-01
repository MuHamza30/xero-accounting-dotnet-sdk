# Users

```csharp
UsersController usersController = client.UsersController;
```

## Class Name

`UsersController`

## Methods

* [Allows You to Retrieve Users](../../doc/controllers/users.md#allows-you-to-retrieve-users)
* [Allows You to Retrieve a Specified User](../../doc/controllers/users.md#allows-you-to-retrieve-a-specified-user)


# Allows You to Retrieve Users

```csharp
AllowsYouToRetrieveUsersAsync(
    string mWhere,
    string order,
    string ifModifiedSince,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `mWhere` | `string` | Query, Required | Filter by an any element |
| `order` | `string` | Query, Required | Order by an any element |
| `ifModifiedSince` | `string` | Header, Required | Only records created or modified since this timestamp will be returned |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string mWhere = "<string>";
string order = "<string>";
string ifModifiedSince = "<dateTime>";
string xeroTenantId = "<string>";
try
{
    string result = await usersController.AllowsYouToRetrieveUsersAsync(
        mWhere,
        order,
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
"\"{ \\\"Id\\\": \\\"17932a4e-4948-4d50-8672-4ef0e1dd90c5\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1553880796393)\\\\/\\\", \\\"Users\\\": [ { \\\"UserID\\\": \\\"3c37ef1d-cd49-4589-9787-3c418ed8b6ac\\\", \\\"EmailAddress\\\": \\\"test@email.com\\\", \\\"FirstName\\\": \\\"Test\\\", \\\"LastName\\\": \\\"Xero\\\", \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1508523261613+0000)\\\\/\\\", \\\"IsSubscriber\\\": false, \\\"OrganisationRole\\\": \\\"FINANCIALADVISER\\\" }, { \\\"UserID\\\": \\\"d1164823-0ac1-41ad-987b-b4e30fe0b273\\\", \\\"EmailAddress\\\": \\\"api@xero.com\\\", \\\"FirstName\\\": \\\"API \\\", \\\"LastName\\\": \\\"Team\\\", \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1511957179217+0000)\\\\/\\\", \\\"IsSubscriber\\\": true, \\\"OrganisationRole\\\": \\\"FINANCIALADVISER\\\" } ] }\""
```


# Allows You to Retrieve a Specified User

```csharp
AllowsYouToRetrieveASpecifiedUserAsync(
    string userID,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `userID` | `string` | Template, Required | (Required) Unique identifier for a User |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string userID = "<uuid>";
string xeroTenantId = "<string>";
try
{
    string result = await usersController.AllowsYouToRetrieveASpecifiedUserAsync(
        userID,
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
"\"{ \\\"Id\\\": \\\"51250ce8-1b35-4ba4-b404-dc94ff75bd87\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1553880796732)\\\\/\\\", \\\"Users\\\": [ { \\\"UserID\\\": \\\"3c37ef1d-cd49-4589-9787-3c418ed8b6ac\\\", \\\"EmailAddress\\\": \\\"test@email.com\\\", \\\"FirstName\\\": \\\"Test\\\", \\\"LastName\\\": \\\"Xero\\\", \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1508523261613+0000)\\\\/\\\", \\\"IsSubscriber\\\": false, \\\"OrganisationRole\\\": \\\"FINANCIALADVISER\\\" } ] }\""
```

