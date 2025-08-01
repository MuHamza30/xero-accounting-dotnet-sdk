# Payment ID

```csharp
PaymentIDController paymentIDController = client.PaymentIDController;
```

## Class Name

`PaymentIDController`

## Methods

* [Allows You to Retrieve a Specified Payment for Invoices and Credit Notes](../../doc/controllers/payment-id.md#allows-you-to-retrieve-a-specified-payment-for-invoices-and-credit-notes)
* [Allows You to Update a Specified Payment for Invoices and Credit Notes](../../doc/controllers/payment-id.md#allows-you-to-update-a-specified-payment-for-invoices-and-credit-notes)


# Allows You to Retrieve a Specified Payment for Invoices and Credit Notes

```csharp
AllowsYouToRetrieveASpecifiedPaymentForInvoicesAndCreditNotesAsync(
    string paymentID,
    string xeroTenantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `paymentID` | `string` | Template, Required | (Required) Unique identifier for a Payment |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |

## Response Type

`Task<string>`

## Example Usage

```csharp
string paymentID = "<uuid>";
string xeroTenantId = "<string>";
try
{
    string result = await paymentIDController.AllowsYouToRetrieveASpecifiedPaymentForInvoicesAndCreditNotesAsync(
        paymentID,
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
"\"{ \\\"Id\\\": \\\"4876f9ee-3a17-47d8-8c1b-84377c8f2998\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"Provider Name Example\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1552431874852)\\\\/\\\", \\\"Payments\\\": [ { \\\"PaymentID\\\": \\\"99ea7f6b-c513-4066-bc27-b7c65dcd76c2\\\", \\\"BatchPaymentID\\\": \\\"b54aa50c-794c-461b-89d1-846e1b84d9c0\\\", \\\"BatchPayment\\\": { \\\"Account\\\": { \\\"AccountID\\\": \\\"5690f1e8-1d02-4893-90c2-ee1a69eff942\\\" }, \\\"BatchPaymentID\\\": \\\"b54aa50c-794c-461b-89d1-846e1b84d9c0\\\", \\\"Date\\\": \\\"\\\\/Date(1543449600000+0000)\\\\/\\\", \\\"Type\\\": \\\"RECBATCH\\\", \\\"Status\\\": \\\"AUTHORISED\\\", \\\"TotalAmount\\\": \\\"50.00\\\", \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1541176592690+0000)\\\\/\\\", \\\"IsReconciled\\\": \\\"false\\\" }, \\\"Date\\\": \\\"\\\\/Date(1543449600000+0000)\\\\/\\\", \\\"BankAmount\\\": 46.00, \\\"Amount\\\": 46.00, \\\"CurrencyRate\\\": 1.000000, \\\"PaymentType\\\": \\\"ACCRECPAYMENT\\\", \\\"Status\\\": \\\"AUTHORISED\\\", \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1541176592690+0000)\\\\/\\\", \\\"HasAccount\\\": true, \\\"IsReconciled\\\": false, \\\"Account\\\": { \\\"AccountID\\\": \\\"5690f1e8-1d02-4893-90c2-ee1a69eff942\\\", \\\"Code\\\": \\\"970\\\", \\\"Name\\\": \\\"Owner A Funds Introduced\\\" }, \\\"Invoice\\\": { \\\"Type\\\": \\\"ACCREC\\\", \\\"InvoiceID\\\": \\\"046d8a6d-1ae1-4b4d-9340-5601bdf41b87\\\", \\\"InvoiceNumber\\\": \\\"INV-0002\\\", \\\"Reference\\\": \\\"Red Fish, Blue Fish\\\", \\\"Payments\\\": [ { \\\"PaymentID\\\": \\\"99ea7f6b-c513-4066-bc27-b7c65dcd76c2\\\", \\\"Date\\\": \\\"\\\\/Date(1543449600000+0000)\\\\/\\\", \\\"Amount\\\": 46.00, \\\"CurrencyRate\\\": 1.000000, \\\"HasAccount\\\": false, \\\"HasValidationErrors\\\": false } ], \\\"Prepayments\\\": [], \\\"Overpayments\\\": [], \\\"AmountDue\\\": 0.00, \\\"AmountPaid\\\": 46.00, \\\"SentToContact\\\": true, \\\"CurrencyRate\\\": 1.000000, \\\"HasErrors\\\": false, \\\"IsDiscounted\\\": false, \\\"Contact\\\": { \\\"ContactID\\\": \\\"a3675fc4-f8dd-4f03-ba5b-f1870566bcd7\\\", \\\"Name\\\": \\\"Barney Rubble-83203\\\", \\\"ContactPersons\\\": [], \\\"HasValidationErrors\\\": false }, \\\"DateString\\\": \\\"2018-10-20T00:00:00\\\", \\\"Date\\\": \\\"\\\\/Date(1539993600000+0000)\\\\/\\\", \\\"DueDateString\\\": \\\"2018-12-30T00:00:00\\\", \\\"DueDate\\\": \\\"\\\\/Date(1546128000000+0000)\\\\/\\\", \\\"Status\\\": \\\"PAID\\\", \\\"LineAmountTypes\\\": \\\"Exclusive\\\", \\\"LineItems\\\": [ { \\\"Description\\\": \\\"Acme Tires\\\", \\\"UnitAmount\\\": 20.00, \\\"TaxType\\\": \\\"OUTPUT2\\\", \\\"TaxAmount\\\": 6.00, \\\"LineAmount\\\": 40.00, \\\"AccountCode\\\": \\\"200\\\", \\\"Tracking\\\": [], \\\"Quantity\\\": 2.0000, \\\"LineItemID\\\": \\\"878d1688-a905-4866-ae91-5a772c2540c7\\\", \\\"ValidationErrors\\\": [] } ], \\\"SubTotal\\\": 40.00, \\\"TotalTax\\\": 6.00, \\\"Total\\\": 46.00, \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1541176592690+0000)\\\\/\\\", \\\"CurrencyCode\\\": \\\"NZD\\\", \\\"FullyPaidOnDate\\\": \\\"\\\\/Date(1543449600000+0000)\\\\/\\\" }, \\\"HasValidationErrors\\\": false } ] }\""
```


# Allows You to Update a Specified Payment for Invoices and Credit Notes

```csharp
AllowsYouToUpdateASpecifiedPaymentForInvoicesAndCreditNotesAsync(
    string paymentID,
    string xeroTenantId,
    Models.AllowsYouToUpdateASpecifiedPaymentForInvoicesAndCreditNotesRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `paymentID` | `string` | Template, Required | (Required) Unique identifier for a Payment |
| `xeroTenantId` | `string` | Header, Required | (Required) Xero identifier for Tenant |
| `body` | [`AllowsYouToUpdateASpecifiedPaymentForInvoicesAndCreditNotesRequest`](../../doc/models/allows-you-to-update-a-specified-payment-for-invoices-and-credit-notes-request.md) | Body, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
string paymentID = "<uuid>";
string xeroTenantId = "<string>";
AllowsYouToUpdateASpecifiedPaymentForInvoicesAndCreditNotesRequest body = new AllowsYouToUpdateASpecifiedPaymentForInvoicesAndCreditNotesRequest
{
    Status = "DELETED",
};

try
{
    string result = await paymentIDController.AllowsYouToUpdateASpecifiedPaymentForInvoicesAndCreditNotesAsync(
        paymentID,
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
"\"{ \\\"Id\\\": \\\"ee23328c-4a8b-4ee7-8fb6-9796ffab9cb0\\\", \\\"Status\\\": \\\"OK\\\", \\\"ProviderName\\\": \\\"provider-name\\\", \\\"DateTimeUTC\\\": \\\"\\\\/Date(1583945852489)\\\\/\\\", \\\"Payments\\\": [ { \\\"PaymentID\\\": \\\"c94c996b-1ab3-4ff3-ad19-1cdc77f30817\\\", \\\"Date\\\": \\\"\\\\/Date(1567382400000+0000)\\\\/\\\", \\\"BankAmount\\\": 2.00, \\\"Amount\\\": 2.00, \\\"Reference\\\": \\\"foobar\\\", \\\"CurrencyRate\\\": 1.000000, \\\"PaymentType\\\": \\\"APCREDITPAYMENT\\\", \\\"Status\\\": \\\"DELETED\\\", \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1583945852373+0000)\\\\/\\\", \\\"HasAccount\\\": true, \\\"IsReconciled\\\": false, \\\"Account\\\": { \\\"AccountID\\\": \\\"57f261f0-e32d-4a7f-be82-22cd992c6367\\\", \\\"Code\\\": \\\"033\\\", \\\"Name\\\": \\\"Checking account\\\" }, \\\"Invoice\\\": { \\\"Type\\\": \\\"ACCPAYCREDIT\\\", \\\"InvoiceID\\\": \\\"dba68ebc-c05a-4e2d-b97d-964349e5b8d6\\\", \\\"InvoiceNumber\\\": \\\"\\\", \\\"Reference\\\": \\\"\\\", \\\"Prepayments\\\": [], \\\"Overpayments\\\": [], \\\"AmountDue\\\": 22.00, \\\"AmountPaid\\\": 0.00, \\\"SentToContact\\\": false, \\\"CurrencyRate\\\": 1.000000, \\\"IsDiscounted\\\": false, \\\"HasErrors\\\": false, \\\"Contact\\\": { \\\"ContactID\\\": \\\"216830cb-9a68-487e-928b-c1a7ccc4fc81\\\", \\\"Name\\\": \\\"FooBar73005\\\", \\\"ContactPersons\\\": [], \\\"HasValidationErrors\\\": false }, \\\"DateString\\\": \\\"2017-01-02T00:00:00\\\", \\\"Date\\\": \\\"\\\\/Date(1483315200000+0000)\\\\/\\\", \\\"Status\\\": \\\"AUTHORISED\\\", \\\"LineAmountTypes\\\": \\\"Exclusive\\\", \\\"LineItems\\\": [ { \\\"Description\\\": \\\"Sample Item72716\\\", \\\"UnitAmount\\\": 20.00, \\\"TaxType\\\": \\\"INPUT\\\", \\\"TaxAmount\\\": 2.00, \\\"LineAmount\\\": 20.00, \\\"AccountCode\\\": \\\"400\\\", \\\"Tracking\\\": [], \\\"Quantity\\\": 1.0000, \\\"ValidationErrors\\\": [] } ], \\\"SubTotal\\\": 20.00, \\\"TotalTax\\\": 2.00, \\\"Total\\\": 22.00, \\\"UpdatedDateUTC\\\": \\\"\\\\/Date(1583945852363+0000)\\\\/\\\", \\\"CurrencyCode\\\": \\\"AUD\\\" }, \\\"HasValidationErrors\\\": false } ] }\""
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`AFailedRequestDueToValidationErrorException`](../../doc/models/a-failed-request-due-to-validation-error-exception.md) |

