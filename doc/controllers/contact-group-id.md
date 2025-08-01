# Contact Group ID

```csharp
ContactGroupIDController contactGroupIDController = client.ContactGroupIDController;
```

## Class Name

`ContactGroupIDController`

## Methods

* [Allows You to Retrieve a Unique Contact Group by ID](../../doc/controllers/contact-group-id.md#allows-you-to-retrieve-a-unique-contact-group-by-id)
* [Allows You to Update a Contact Group](../../doc/controllers/contact-group-id.md#allows-you-to-update-a-contact-group)


# Allows You to Retrieve a Unique Contact Group by ID

```csharp
AllowsYouToRetrieveAUniqueContactGroupByIDAsync(
    string contactGroupID,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `contactGroupID` | `string` | Template, Required | (Required) Unique identifier for a Contact Group |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string contactGroupID = "<uuid>";
string xeroTenantId = "<string>";
try
{
    string result = await contactGroupIDController.AllowsYouToRetrieveAUniqueContactGroupByIDAsync(
        contactGroupID,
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
"\"{ \\\"Id\\\": \\\"079c14f6-2c2d-464e-a2c7-0edf7e465723\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1551746772976)\\\\/\\\", \\\"ContactGroups\\\": [ { \\\"ContactGroupID\\\": \\\"17b44ed7-4389-4162-91cb-3dd5766e4e22\\\", \\\"Name\\\": \\\"Oasis\\\", \\\"Status\\\": \\\"ACTIVE\\\", \\\"Contacts\\\": [ { \\\"ContactID\\\": \\\"4e1753b9-018a-4775-b6aa-1bc7871cfee3\\\", \\\"Name\\\": \\\"Noel Gallagher\\\", \\\"Addresses\\\": [], \\\"Phones\\\": [], \\\"ContactGroups\\\": [], \\\"ContactPersons\\\": [], \\\"HasValidationErrors\\\": false }, { \\\"ContactID\\\": \\\"430fa14a-f945-44d3-9f97-5df5e28441b8\\\", \\\"Name\\\": \\\"Liam Gallagher\\\", \\\"Addresses\\\": [], \\\"Phones\\\": [], \\\"ContactGroups\\\": [], \\\"ContactPersons\\\": [], \\\"HasValidationErrors\\\": false } ], \\\"HasValidationErrors\\\": false } ] }\""
```


# Allows You to Update a Contact Group

```csharp
AllowsYouToUpdateAContactGroupAsync(
    string contactGroupID,
    string xeroTenantId,
    Models.AllowsYouToUpdateAContactGroupRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `contactGroupID` | `string` | Template, Required | (Required) Unique identifier for a Contact Group |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | [`AllowsYouToUpdateAContactGroupRequest`](../../doc/models/allows-you-to-update-a-contact-group-request.md) | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
string contactGroupID = "<uuid>";
string xeroTenantId = "<string>";
AllowsYouToUpdateAContactGroupRequest body = new AllowsYouToUpdateAContactGroupRequest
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
    string result = await contactGroupIDController.AllowsYouToUpdateAContactGroupAsync(
        contactGroupID,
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
"\"{ \\\"Id\\\": \\\"b1ba6cdb-1637-4209-bb92-bd0c593f3243\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1551746288544)\\\\/\\\", \\\"ContactGroups\\\": [ { \\\"ContactGroupID\\\": \\\"13f47537-7c1d-4e62-966e-617d76558fc5\\\", \\\"Name\\\": \\\"Supplier Vendor\\\", \\\"Status\\\": \\\"ACTIVE\\\", \\\"Contacts\\\": [], \\\"HasValidationErrors\\\": false } ] }\""
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`AFailedRequestDueToValidationErrorException`](../../doc/models/a-failed-request-due-to-validation-error-exception.md) |

