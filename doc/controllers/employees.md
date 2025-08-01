# Employees

```csharp
EmployeesController employeesController = client.EmployeesController;
```

## Class Name

`EmployeesController`

## Methods

* [Allows You to Retrieve Employees Used in Xero Payrun](../../doc/controllers/employees.md#allows-you-to-retrieve-employees-used-in-xero-payrun)
* [Allows You to Create New Employees Used in Xero Payrun](../../doc/controllers/employees.md#allows-you-to-create-new-employees-used-in-xero-payrun)
* [Allows You to Create a Single New Employees Used in Xero Payrun](../../doc/controllers/employees.md#allows-you-to-create-a-single-new-employees-used-in-xero-payrun)
* [Allows You to Retrieve a Specific Employee Used in Xero Payrun](../../doc/controllers/employees.md#allows-you-to-retrieve-a-specific-employee-used-in-xero-payrun)


# Allows You to Retrieve Employees Used in Xero Payrun

```csharp
AllowsYouToRetrieveEmployeesUsedInXeroPayrunAsync(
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
    string result = await employeesController.AllowsYouToRetrieveEmployeesUsedInXeroPayrunAsync(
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
"\" { \\\"Id\\\": \\\"593cbccc-5cd2-4cd2-be5e-150f0843709e\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1552325082775)\\\\/\\\", \\\"Employees\\\": [ { \\\"EmployeeID\\\": \\\"972615c5-ad3d-47a0-b579-20370d374578\\\", \\\"Status\\\": \\\"ACTIVE\\\", \\\"FirstName\\\": \\\"Tony\\\", \\\"LastName\\\": \\\"Stark\\\", \\\"ExternalLink\\\": { \\\"Url\\\": \\\"http://twitter.com/#!/search/Stark+Industries\\\", \\\"Description\\\": \\\"Go to external link\\\" }, \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1552324681593+0000)\\\\/\\\" }, { \\\"EmployeeID\\\": \\\"ad3db144-6362-459c-8c36-5d31d196e629\\\", \\\"Status\\\": \\\"ACTIVE\\\", \\\"FirstName\\\": \\\"Bruce\\\", \\\"LastName\\\": \\\"Banner\\\", \\\"ExternalLink\\\": { \\\"Url\\\": \\\"http://twitter.com/#!/search/Nick+Fury\\\", \\\"Description\\\": \\\"Go to external link\\\" }, \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1552325081303+0000)\\\\/\\\" }, { \\\"EmployeeID\\\": \\\"e1ada26b-a10e-4065-a941-af34b53740e3\\\", \\\"Status\\\": \\\"ACTIVE\\\", \\\"FirstName\\\": \\\"Nick\\\", \\\"LastName\\\": \\\"Fury\\\", \\\"ExternalLink\\\": { \\\"Url\\\": \\\"http://twitter.com/#!/search/Nick+Fury\\\", \\\"Description\\\": \\\"Go to external link\\\" }, \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1552324737990+0000)\\\\/\\\" } ] }\""
```


# Allows You to Create New Employees Used in Xero Payrun

```csharp
AllowsYouToCreateNewEmployeesUsedInXeroPayrunAsync(
    bool summarizeErrors,
    string xeroTenantId,
    Models.AllowsYouToCreateNewEmployeesUsedInXeroPayrunRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `summarizeErrors` | `bool` | Query, Required | If false return 200 OK and mix of successfully created objects and any with validation errors |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | [`AllowsYouToCreateNewEmployeesUsedInXeroPayrunRequest`](../../doc/models/allows-you-to-create-new-employees-used-in-xero-payrun-request.md) | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
bool summarizeErrors = false;
string xeroTenantId = "<string>";
AllowsYouToCreateNewEmployeesUsedInXeroPayrunRequest body = new AllowsYouToCreateNewEmployeesUsedInXeroPayrunRequest
{
    Employees = new List<Employee>
    {
        new Employee
        {
            EmployeeID = "<uuid>",
            Status = "<string>",
            FirstName = "<string>",
            LastName = "<string>",
            ExternalLink = new ExternalLink
            {
                LinkType = "<string>",
                Url = "<string>",
                Description = "<string>",
            },
            StatusAttributeString = "<string>",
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
        },
        new Employee
        {
            EmployeeID = "<uuid>",
            Status = "<string>",
            FirstName = "<string>",
            LastName = "<string>",
            ExternalLink = new ExternalLink
            {
                LinkType = "<string>",
                Url = "<string>",
                Description = "<string>",
            },
            StatusAttributeString = "<string>",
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
        },
    },
};

try
{
    string result = await employeesController.AllowsYouToCreateNewEmployeesUsedInXeroPayrunAsync(
        summarizeErrors,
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
"\"{ \\\"Id\\\": \\\"0d6a08e7-6936-4828-a1bc-e4595e0ef778\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1552324736508)\\\\/\\\", \\\"Employees\\\": [ { \\\"EmployeeID\\\": \\\"e1ada26b-a10e-4065-a941-af34b53740e3\\\", \\\"Status\\\": \\\"ACTIVE\\\", \\\"FirstName\\\": \\\"Nick\\\", \\\"LastName\\\": \\\"Fury\\\", \\\"ExternalLink\\\": { \\\"Url\\\": \\\"http://twitter.com/#!/search/Nick+Fury\\\", \\\"Description\\\": \\\"Go to external link\\\" }, \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1552324736463+0000)\\\\/\\\" } ] }\""
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`AFailedRequestDueToValidationErrorException`](../../doc/models/a-failed-request-due-to-validation-error-exception.md) |


# Allows You to Create a Single New Employees Used in Xero Payrun

```csharp
AllowsYouToCreateASingleNewEmployeesUsedInXeroPayrunAsync(
    bool summarizeErrors,
    string xeroTenantId,
    Models.AllowsYouToCreateASingleNewEmployeesUsedInXeroPayrunRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `summarizeErrors` | `bool` | Query, Required | If false return 200 OK and mix of successfully created objects and any with validation errors |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | [`AllowsYouToCreateASingleNewEmployeesUsedInXeroPayrunRequest`](../../doc/models/allows-you-to-create-a-single-new-employees-used-in-xero-payrun-request.md) | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
bool summarizeErrors = false;
string xeroTenantId = "<string>";
AllowsYouToCreateASingleNewEmployeesUsedInXeroPayrunRequest body = new AllowsYouToCreateASingleNewEmployeesUsedInXeroPayrunRequest
{
    Employees = new List<Employee>
    {
        new Employee
        {
            EmployeeID = "<uuid>",
            Status = "<string>",
            FirstName = "<string>",
            LastName = "<string>",
            ExternalLink = new ExternalLink
            {
                LinkType = "<string>",
                Url = "<string>",
                Description = "<string>",
            },
            StatusAttributeString = "<string>",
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
        },
        new Employee
        {
            EmployeeID = "<uuid>",
            Status = "<string>",
            FirstName = "<string>",
            LastName = "<string>",
            ExternalLink = new ExternalLink
            {
                LinkType = "<string>",
                Url = "<string>",
                Description = "<string>",
            },
            StatusAttributeString = "<string>",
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
        },
    },
};

try
{
    string result = await employeesController.AllowsYouToCreateASingleNewEmployeesUsedInXeroPayrunAsync(
        summarizeErrors,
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
"\"{ \\\"Id\\\": \\\"0d6a08e7-6936-4828-a1bc-e4595e0ef778\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1552324736508)\\\\/\\\", \\\"Employees\\\": [ { \\\"EmployeeID\\\": \\\"e1ada26b-a10e-4065-a941-af34b53740e3\\\", \\\"Status\\\": \\\"ACTIVE\\\", \\\"FirstName\\\": \\\"Nick\\\", \\\"LastName\\\": \\\"Fury\\\", \\\"ExternalLink\\\": { \\\"Url\\\": \\\"http://twitter.com/#!/search/Nick+Fury\\\", \\\"Description\\\": \\\"Go to external link\\\" }, \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1552324736463+0000)\\\\/\\\" } ] }\""
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`AFailedRequestDueToValidationErrorException`](../../doc/models/a-failed-request-due-to-validation-error-exception.md) |


# Allows You to Retrieve a Specific Employee Used in Xero Payrun

```csharp
AllowsYouToRetrieveASpecificEmployeeUsedInXeroPayrunAsync(
    string employeeID,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `employeeID` | `string` | Template, Required | (Required) Unique identifier for a Employee |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string employeeID = "<uuid>";
string xeroTenantId = "<string>";
try
{
    string result = await employeesController.AllowsYouToRetrieveASpecificEmployeeUsedInXeroPayrunAsync(
        employeeID,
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
"\"{ \\\"Id\\\": \\\"417a529e-4f8d-4b1a-8816-7100245cf8b2\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1552325084085)\\\\/\\\", \\\"Employees\\\": [ { \\\"EmployeeID\\\": \\\"972615c5-ad3d-47a0-b579-20370d374578\\\", \\\"Status\\\": \\\"ACTIVE\\\", \\\"FirstName\\\": \\\"Tony\\\", \\\"LastName\\\": \\\"Stark\\\", \\\"ExternalLink\\\": { \\\"Url\\\": \\\"http://twitter.com/#!/search/Stark+Industries\\\", \\\"Description\\\": \\\"Go to external link\\\" }, \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1552324681593+0000)\\\\/\\\" } ] }\""
```

