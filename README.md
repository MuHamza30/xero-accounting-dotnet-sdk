
# Getting Started with Xero

## Introduction

All the endpoints on the Accounting API.

To make requests you'll need a valid access_token and xero-tenant-id in your environment variables. These can be set by following the steps in the `Xero OAuth2.0` collection.

Note: access tokens expire after 30 minutes but can be refreshed using the POST Refresh token request in the `Xero OAuth2.0` collection.

## Install the Package

If you are building with .NET CLI tools then you can also use the following command:

```bash
dotnet add package XeroaccountingSDK --version 1.0.0
```

You can also view the package at:
https://www.nuget.org/packages/XeroaccountingSDK/1.0.0

## Test the SDK

The generated SDK also contain one or more Tests, which are contained in the Tests project. In order to invoke these test cases, you will need `NUnit 3.0 Test Adapter Extension` for Visual Studio. Once the SDK is complied, the test cases should appear in the Test Explorer window. Here, you can click `Run All` to execute these test cases.

## Initialize the API Client

**_Note:_** Documentation for the client can be found [here.](https://www.github.com/MuHamza30/xero-accounting-dotnet-sdk/tree/1.0.0/doc/client.md)

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| Environment | `Environment` | The API environment. <br> **Default: `Environment.Production`** |
| Timeout | `TimeSpan` | Http client timeout.<br>*Default*: `TimeSpan.FromSeconds(100)` |
| HttpClientConfiguration | [`Action<HttpClientConfiguration.Builder>`](https://www.github.com/MuHamza30/xero-accounting-dotnet-sdk/tree/1.0.0/doc/http-client-configuration-builder.md) | Action delegate that configures the HTTP client by using the HttpClientConfiguration.Builder for customizing API call settings.<br>*Default*: `new HttpClient()` |
| ImplicitAuth | [`ImplicitAuth`](https://www.github.com/MuHamza30/xero-accounting-dotnet-sdk/tree/1.0.0/doc/auth/oauth-2-implicit-grant.md) | The Credentials Setter for OAuth 2 Implicit Grant |

The API client can be initialized as follows:

```csharp
using Xero.Standard;
using Xero.Standard.Authentication;

XeroClient client = new XeroClient.Builder()
    .ImplicitAuth(
        new ImplicitAuthModel.Builder(
            "OAuthClientId",
            "OAuthRedirectUri"
        )
        .Build())
    .Environment(Xero.Standard.Environment.Production)
    .Build();
```

## Authorization

This API uses the following authentication schemes.

* [`oauth2 (OAuth 2 Implicit Grant)`](https://www.github.com/MuHamza30/xero-accounting-dotnet-sdk/tree/1.0.0/doc/auth/oauth-2-implicit-grant.md)

## List of APIs

* [File Name](https://www.github.com/MuHamza30/xero-accounting-dotnet-sdk/tree/1.0.0/doc/controllers/file-name.md)
* [Account ID](https://www.github.com/MuHamza30/xero-accounting-dotnet-sdk/tree/1.0.0/doc/controllers/account-id.md)
* [Batch Payment ID History](https://www.github.com/MuHamza30/xero-accounting-dotnet-sdk/tree/1.0.0/doc/controllers/batch-payment-id-history.md)
* [Batch Payments](https://www.github.com/MuHamza30/xero-accounting-dotnet-sdk/tree/1.0.0/doc/controllers/batch-payments.md)
* [Bank Transaction ID](https://www.github.com/MuHamza30/xero-accounting-dotnet-sdk/tree/1.0.0/doc/controllers/bank-transaction-id.md)
* [Bank Transactions](https://www.github.com/MuHamza30/xero-accounting-dotnet-sdk/tree/1.0.0/doc/controllers/bank-transactions.md)
* [Bank Transfer ID](https://www.github.com/MuHamza30/xero-accounting-dotnet-sdk/tree/1.0.0/doc/controllers/bank-transfer-id.md)
* [Bank Transfers](https://www.github.com/MuHamza30/xero-accounting-dotnet-sdk/tree/1.0.0/doc/controllers/bank-transfers.md)
* [Payment Services](https://www.github.com/MuHamza30/xero-accounting-dotnet-sdk/tree/1.0.0/doc/controllers/payment-services.md)
* [Branding Theme ID](https://www.github.com/MuHamza30/xero-accounting-dotnet-sdk/tree/1.0.0/doc/controllers/branding-theme-id.md)
* [Branding Themes](https://www.github.com/MuHamza30/xero-accounting-dotnet-sdk/tree/1.0.0/doc/controllers/branding-themes.md)
* [Contact ID](https://www.github.com/MuHamza30/xero-accounting-dotnet-sdk/tree/1.0.0/doc/controllers/contact-id.md)
* [Contact Group ID](https://www.github.com/MuHamza30/xero-accounting-dotnet-sdk/tree/1.0.0/doc/controllers/contact-group-id.md)
* [Contact Groups](https://www.github.com/MuHamza30/xero-accounting-dotnet-sdk/tree/1.0.0/doc/controllers/contact-groups.md)
* [Credit Note ID](https://www.github.com/MuHamza30/xero-accounting-dotnet-sdk/tree/1.0.0/doc/controllers/credit-note-id.md)
* [Credit Notes](https://www.github.com/MuHamza30/xero-accounting-dotnet-sdk/tree/1.0.0/doc/controllers/credit-notes.md)
* [Expense Claim ID](https://www.github.com/MuHamza30/xero-accounting-dotnet-sdk/tree/1.0.0/doc/controllers/expense-claim-id.md)
* [Expense Claims](https://www.github.com/MuHamza30/xero-accounting-dotnet-sdk/tree/1.0.0/doc/controllers/expense-claims.md)
* [Invoice ID](https://www.github.com/MuHamza30/xero-accounting-dotnet-sdk/tree/1.0.0/doc/controllers/invoice-id.md)
* [Item ID](https://www.github.com/MuHamza30/xero-accounting-dotnet-sdk/tree/1.0.0/doc/controllers/item-id.md)
* [Linked Transaction ID](https://www.github.com/MuHamza30/xero-accounting-dotnet-sdk/tree/1.0.0/doc/controllers/linked-transaction-id.md)
* [Linked Transactions](https://www.github.com/MuHamza30/xero-accounting-dotnet-sdk/tree/1.0.0/doc/controllers/linked-transactions.md)
* [Manual Journal ID](https://www.github.com/MuHamza30/xero-accounting-dotnet-sdk/tree/1.0.0/doc/controllers/manual-journal-id.md)
* [Manual Journals](https://www.github.com/MuHamza30/xero-accounting-dotnet-sdk/tree/1.0.0/doc/controllers/manual-journals.md)
* [Overpayment ID](https://www.github.com/MuHamza30/xero-accounting-dotnet-sdk/tree/1.0.0/doc/controllers/overpayment-id.md)
* [Payment ID](https://www.github.com/MuHamza30/xero-accounting-dotnet-sdk/tree/1.0.0/doc/controllers/payment-id.md)
* [Prepayment ID](https://www.github.com/MuHamza30/xero-accounting-dotnet-sdk/tree/1.0.0/doc/controllers/prepayment-id.md)
* [Purchase Order ID](https://www.github.com/MuHamza30/xero-accounting-dotnet-sdk/tree/1.0.0/doc/controllers/purchase-order-id.md)
* [Purchase Orders](https://www.github.com/MuHamza30/xero-accounting-dotnet-sdk/tree/1.0.0/doc/controllers/purchase-orders.md)
* [Quote ID](https://www.github.com/MuHamza30/xero-accounting-dotnet-sdk/tree/1.0.0/doc/controllers/quote-id.md)
* [Receipt ID](https://www.github.com/MuHamza30/xero-accounting-dotnet-sdk/tree/1.0.0/doc/controllers/receipt-id.md)
* [Repeating Invoice ID](https://www.github.com/MuHamza30/xero-accounting-dotnet-sdk/tree/1.0.0/doc/controllers/repeating-invoice-id.md)
* [Repeating Invoices](https://www.github.com/MuHamza30/xero-accounting-dotnet-sdk/tree/1.0.0/doc/controllers/repeating-invoices.md)
* [Tax Rates](https://www.github.com/MuHamza30/xero-accounting-dotnet-sdk/tree/1.0.0/doc/controllers/tax-rates.md)
* [Tracking Option ID](https://www.github.com/MuHamza30/xero-accounting-dotnet-sdk/tree/1.0.0/doc/controllers/tracking-option-id.md)
* [Tracking Category ID](https://www.github.com/MuHamza30/xero-accounting-dotnet-sdk/tree/1.0.0/doc/controllers/tracking-category-id.md)
* [Tracking Categories](https://www.github.com/MuHamza30/xero-accounting-dotnet-sdk/tree/1.0.0/doc/controllers/tracking-categories.md)
* [Attachments](https://www.github.com/MuHamza30/xero-accounting-dotnet-sdk/tree/1.0.0/doc/controllers/attachments.md)
* [Accounts](https://www.github.com/MuHamza30/xero-accounting-dotnet-sdk/tree/1.0.0/doc/controllers/accounts.md)
* [History](https://www.github.com/MuHamza30/xero-accounting-dotnet-sdk/tree/1.0.0/doc/controllers/history.md)
* [Contacts](https://www.github.com/MuHamza30/xero-accounting-dotnet-sdk/tree/1.0.0/doc/controllers/contacts.md)
* [Currencies](https://www.github.com/MuHamza30/xero-accounting-dotnet-sdk/tree/1.0.0/doc/controllers/currencies.md)
* [Employees](https://www.github.com/MuHamza30/xero-accounting-dotnet-sdk/tree/1.0.0/doc/controllers/employees.md)
* [Invoices](https://www.github.com/MuHamza30/xero-accounting-dotnet-sdk/tree/1.0.0/doc/controllers/invoices.md)
* [Items](https://www.github.com/MuHamza30/xero-accounting-dotnet-sdk/tree/1.0.0/doc/controllers/items.md)
* [Journals](https://www.github.com/MuHamza30/xero-accounting-dotnet-sdk/tree/1.0.0/doc/controllers/journals.md)
* [Organisation](https://www.github.com/MuHamza30/xero-accounting-dotnet-sdk/tree/1.0.0/doc/controllers/organisation.md)
* [Overpayments](https://www.github.com/MuHamza30/xero-accounting-dotnet-sdk/tree/1.0.0/doc/controllers/overpayments.md)
* [Payments](https://www.github.com/MuHamza30/xero-accounting-dotnet-sdk/tree/1.0.0/doc/controllers/payments.md)
* [Prepayments](https://www.github.com/MuHamza30/xero-accounting-dotnet-sdk/tree/1.0.0/doc/controllers/prepayments.md)
* [Quotes](https://www.github.com/MuHamza30/xero-accounting-dotnet-sdk/tree/1.0.0/doc/controllers/quotes.md)
* [Receipts](https://www.github.com/MuHamza30/xero-accounting-dotnet-sdk/tree/1.0.0/doc/controllers/receipts.md)
* [Reports](https://www.github.com/MuHamza30/xero-accounting-dotnet-sdk/tree/1.0.0/doc/controllers/reports.md)
* [Options](https://www.github.com/MuHamza30/xero-accounting-dotnet-sdk/tree/1.0.0/doc/controllers/options.md)
* [Users](https://www.github.com/MuHamza30/xero-accounting-dotnet-sdk/tree/1.0.0/doc/controllers/users.md)
* [Misc](https://www.github.com/MuHamza30/xero-accounting-dotnet-sdk/tree/1.0.0/doc/controllers/misc.md)

## SDK Infrastructure

### Configuration

* [HttpClientConfiguration](https://www.github.com/MuHamza30/xero-accounting-dotnet-sdk/tree/1.0.0/doc/http-client-configuration.md)
* [HttpClientConfigurationBuilder](https://www.github.com/MuHamza30/xero-accounting-dotnet-sdk/tree/1.0.0/doc/http-client-configuration-builder.md)
* [ProxyConfigurationBuilder](https://www.github.com/MuHamza30/xero-accounting-dotnet-sdk/tree/1.0.0/doc/proxy-configuration-builder.md)

### HTTP

* [HttpCallback](https://www.github.com/MuHamza30/xero-accounting-dotnet-sdk/tree/1.0.0/doc/http-callback.md)
* [HttpContext](https://www.github.com/MuHamza30/xero-accounting-dotnet-sdk/tree/1.0.0/doc/http-context.md)
* [HttpRequest](https://www.github.com/MuHamza30/xero-accounting-dotnet-sdk/tree/1.0.0/doc/http-request.md)
* [HttpResponse](https://www.github.com/MuHamza30/xero-accounting-dotnet-sdk/tree/1.0.0/doc/http-response.md)
* [HttpStringResponse](https://www.github.com/MuHamza30/xero-accounting-dotnet-sdk/tree/1.0.0/doc/http-string-response.md)

### Utilities

* [ApiException](https://www.github.com/MuHamza30/xero-accounting-dotnet-sdk/tree/1.0.0/doc/api-exception.md)
* [ApiHelper](https://www.github.com/MuHamza30/xero-accounting-dotnet-sdk/tree/1.0.0/doc/api-helper.md)

