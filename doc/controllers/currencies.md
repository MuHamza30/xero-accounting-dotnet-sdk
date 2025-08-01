# Currencies

```csharp
CurrenciesController currenciesController = client.CurrenciesController;
```

## Class Name

`CurrenciesController`

## Methods

* [Allows You to Retrieve Currencies for Your Organisation](../../doc/controllers/currencies.md#allows-you-to-retrieve-currencies-for-your-organisation)
* [Create Currency](../../doc/controllers/currencies.md#create-currency)


# Allows You to Retrieve Currencies for Your Organisation

```csharp
AllowsYouToRetrieveCurrenciesForYourOrganisationAsync(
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
    string result = await currenciesController.AllowsYouToRetrieveCurrenciesForYourOrganisationAsync(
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
"\"{ \\\"Id\\\": \\\"e6803fc8-8035-4251-b3e4-39d6b2de0f4a\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1552322853043)\\\\/\\\", \\\"Currencies\\\": [ { \\\"Code\\\": \\\"NZD\\\", \\\"Description\\\": \\\"New Zealand Dollar\\\" } ] }\""
```


# Create Currency

```csharp
CreateCurrencyAsync(
    string xeroTenantId,
    Models.CreateCurrencyRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | [`CreateCurrencyRequest`](../../doc/models/create-currency-request.md) | Body, Required | - |

## Response Type

[`Task<Models.UnsupportedReturnResponseIncorrectExceptionAPIIsNotAbleToCreateNewCurrency>`](../../doc/models/unsupported-return-response-incorrect-exception-api-is-not-able-to-create-new-currency.md)

## Example Usage

```csharp
string xeroTenantId = "<string>";
CreateCurrencyRequest body = new CreateCurrencyRequest
{
    Code = "<string>",
    Description = "<string>",
};

try
{
    UnsupportedReturnResponseIncorrectExceptionAPIIsNotAbleToCreateNewCurrency result = await currenciesController.CreateCurrencyAsync(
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

## Example Response *(as JSON)*

```json
{
  "Currencies": [
    {
      "Code": "<string>",
      "Description": "<string>"
    },
    {
      "Code": "<string>",
      "Description": "<string>"
    }
  ]
}
```

