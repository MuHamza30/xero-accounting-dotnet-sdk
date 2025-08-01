# Contact Groups

```csharp
ContactGroupsController contactGroupsController = client.ContactGroupsController;
```

## Class Name

`ContactGroupsController`

## Methods

* [Allows You to Retrieve the Contact ID and Name of All the Contacts in a Contact Group](../../doc/controllers/contact-groups.md#allows-you-to-retrieve-the-contact-id-and-name-of-all-the-contacts-in-a-contact-group)
* [Allows You to Create a Contact Group](../../doc/controllers/contact-groups.md#allows-you-to-create-a-contact-group)


# Allows You to Retrieve the Contact ID and Name of All the Contacts in a Contact Group

```csharp
AllowsYouToRetrieveTheContactIDAndNameOfAllTheContactsInAContactGroupAsync(
    string mWhere,
    string order,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `mWhere` | `string` | Query, Required | Filter by an any element |
| `order` | `string` | Query, Required | Order by an any element |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string mWhere = "<string>";
string order = "<string>";
string xeroTenantId = "<string>";
try
{
    string result = await contactGroupsController.AllowsYouToRetrieveTheContactIDAndNameOfAllTheContactsInAContactGroupAsync(
        mWhere,
        order,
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
"\"{ \\\"Id\\\": \\\"b825df86-1a72-49c9-97dd-36afc7d04bd5\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1551746015603)\\\\/\\\", \\\"ContactGroups\\\": [ { \\\"ContactGroupID\\\": \\\"d7a86b80-8dac-4d89-a334-9dcf5753676c\\\", \\\"Name\\\": \\\"Suppliers\\\", \\\"Status\\\": \\\"ACTIVE\\\", \\\"Contacts\\\": [], \\\"HasValidationErrors\\\": false }, { \\\"ContactGroupID\\\": \\\"ab089fd4-012f-4043-a6e4-e7be01e87e50\\\", \\\"Name\\\": \\\"Old Group84262\\\", \\\"Status\\\": \\\"ACTIVE\\\", \\\"Contacts\\\": [], \\\"HasValidationErrors\\\": false } ] }\""
```


# Allows You to Create a Contact Group

```csharp
AllowsYouToCreateAContactGroupAsync(
    string xeroTenantId,
    Models.AllowsYouToCreateAContactGroupRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | [`AllowsYouToCreateAContactGroupRequest`](../../doc/models/allows-you-to-create-a-contact-group-request.md) | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
string xeroTenantId = "<string>";
AllowsYouToCreateAContactGroupRequest body = new AllowsYouToCreateAContactGroupRequest
{
    ContactGroups = new List<ContactGroup>
    {
        new ContactGroup
        {
            Name = "<string>",
            Status = "<string>",
            ContactGroupID = "<uuid>",
            Contacts = new List<Contact>
            {
                new Contact
                {
                    MValue = "<Error: Too many levels of nesting to fake this schema>",
                },
                new Contact
                {
                    MValue = "<Error: Too many levels of nesting to fake this schema>",
                },
            },
        },
        new ContactGroup
        {
            Name = "<string>",
            Status = "<string>",
            ContactGroupID = "<uuid>",
            Contacts = new List<Contact>
            {
                new Contact
                {
                    MValue = "<Error: Too many levels of nesting to fake this schema>",
                },
                new Contact
                {
                    MValue = "<Error: Too many levels of nesting to fake this schema>",
                },
            },
        },
    },
};

try
{
    string result = await contactGroupsController.AllowsYouToCreateAContactGroupAsync(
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
"\"{ \\\"Id\\\": \\\"5afe53f9-2271-45b8-9767-88d023b71d34\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1551745740920)\\\\/\\\", \\\"ContactGroups\\\": [ { \\\"ContactGroupID\\\": \\\"d7a86b80-8dac-4d89-a334-9dcf5753676c\\\", \\\"Name\\\": \\\"Suppliers\\\", \\\"Status\\\": \\\"ACTIVE\\\", \\\"Contacts\\\": [], \\\"HasValidationErrors\\\": false } ] }\""
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | `ApiException` |

