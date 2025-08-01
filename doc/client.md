
# Client Class Documentation

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| Environment | `Environment` | The API environment. <br> **Default: `Environment.Production`** |
| Timeout | `TimeSpan` | Http client timeout.<br>*Default*: `TimeSpan.FromSeconds(100)` |
| HttpClientConfiguration | [`Action<HttpClientConfiguration.Builder>`](../doc/http-client-configuration-builder.md) | Action delegate that configures the HTTP client by using the HttpClientConfiguration.Builder for customizing API call settings.<br>*Default*: `new HttpClient()` |
| ImplicitAuth | [`ImplicitAuth`](auth/oauth-2-implicit-grant.md) | The Credentials Setter for OAuth 2 Implicit Grant |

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

## XeroClient Class

The gateway for the SDK. This class acts as a factory for the Controllers and also holds the configuration of the SDK.

### Controllers

| Name | Description |
|  --- | --- |
| FileNameController | Gets FileNameController controller. |
| AttachmentsController | Gets AttachmentsController controller. |
| AccountIDController | Gets AccountIDController controller. |
| AccountsController | Gets AccountsController controller. |
| BatchPaymentIDHistoryController | Gets BatchPaymentIDHistoryController controller. |
| BatchPaymentsController | Gets BatchPaymentsController controller. |
| HistoryController | Gets HistoryController controller. |
| BankTransactionIDController | Gets BankTransactionIDController controller. |
| BankTransactionsController | Gets BankTransactionsController controller. |
| BankTransferIDController | Gets BankTransferIDController controller. |
| BankTransfersController | Gets BankTransfersController controller. |
| PaymentServicesController | Gets PaymentServicesController controller. |
| BrandingThemeIDController | Gets BrandingThemeIDController controller. |
| BrandingThemesController | Gets BrandingThemesController controller. |
| ContactIDController | Gets ContactIDController controller. |
| ContactsController | Gets ContactsController controller. |
| ContactGroupIDController | Gets ContactGroupIDController controller. |
| ContactGroupsController | Gets ContactGroupsController controller. |
| CreditNoteIDController | Gets CreditNoteIDController controller. |
| CreditNotesController | Gets CreditNotesController controller. |
| CurrenciesController | Gets CurrenciesController controller. |
| EmployeesController | Gets EmployeesController controller. |
| ExpenseClaimIDController | Gets ExpenseClaimIDController controller. |
| ExpenseClaimsController | Gets ExpenseClaimsController controller. |
| InvoiceIDController | Gets InvoiceIDController controller. |
| InvoicesController | Gets InvoicesController controller. |
| ItemIDController | Gets ItemIDController controller. |
| ItemsController | Gets ItemsController controller. |
| JournalsController | Gets JournalsController controller. |
| LinkedTransactionIDController | Gets LinkedTransactionIDController controller. |
| LinkedTransactionsController | Gets LinkedTransactionsController controller. |
| ManualJournalIDController | Gets ManualJournalIDController controller. |
| ManualJournalsController | Gets ManualJournalsController controller. |
| OrganisationController | Gets OrganisationController controller. |
| OverpaymentIDController | Gets OverpaymentIDController controller. |
| OverpaymentsController | Gets OverpaymentsController controller. |
| PaymentIDController | Gets PaymentIDController controller. |
| PaymentsController | Gets PaymentsController controller. |
| PrepaymentIDController | Gets PrepaymentIDController controller. |
| PrepaymentsController | Gets PrepaymentsController controller. |
| PurchaseOrderIDController | Gets PurchaseOrderIDController controller. |
| PurchaseOrdersController | Gets PurchaseOrdersController controller. |
| QuoteIDController | Gets QuoteIDController controller. |
| QuotesController | Gets QuotesController controller. |
| ReceiptIDController | Gets ReceiptIDController controller. |
| ReceiptsController | Gets ReceiptsController controller. |
| RepeatingInvoiceIDController | Gets RepeatingInvoiceIDController controller. |
| RepeatingInvoicesController | Gets RepeatingInvoicesController controller. |
| ReportsController | Gets ReportsController controller. |
| TaxRatesController | Gets TaxRatesController controller. |
| TrackingOptionIDController | Gets TrackingOptionIDController controller. |
| OptionsController | Gets OptionsController controller. |
| TrackingCategoryIDController | Gets TrackingCategoryIDController controller. |
| TrackingCategoriesController | Gets TrackingCategoriesController controller. |
| UsersController | Gets UsersController controller. |
| MiscController | Gets MiscController controller. |

### Properties

| Name | Description | Type |
|  --- | --- | --- |
| HttpClientConfiguration | Gets the configuration of the Http Client associated with this client. | [`IHttpClientConfiguration`](../doc/http-client-configuration.md) |
| Timeout | Http client timeout. | `TimeSpan` |
| Environment | Current API environment. | `Environment` |
| ImplicitAuth | Gets the credentials to use with ImplicitAuth. | [`IImplicitAuth`](auth/oauth-2-implicit-grant.md) |

### Methods

| Name | Description | Return Type |
|  --- | --- | --- |
| `GetBaseUri(Server alias = Server.Server1)` | Gets the URL for a particular alias in the current environment and appends it with template parameters. | `string` |
| `ToBuilder()` | Creates an object of the XeroClient using the values provided for the builder. | `Builder` |

## XeroClient Builder Class

Class to build instances of XeroClient.

### Methods

| Name | Description | Return Type |
|  --- | --- | --- |
| `HttpClientConfiguration(Action<`[`HttpClientConfiguration.Builder`](../doc/http-client-configuration-builder.md)`> action)` | Gets the configuration of the Http Client associated with this client. | `Builder` |
| `Timeout(TimeSpan timeout)` | Http client timeout. | `Builder` |
| `Environment(Environment environment)` | Current API environment. | `Builder` |
| `ImplicitAuth(Action<ImplicitAuthModel.Builder> action)` | Sets credentials for ImplicitAuth. | `Builder` |

