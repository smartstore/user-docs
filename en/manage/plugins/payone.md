# PAYONE

The **PAYONE** plugin integrates the PAYONE payment provider with Smartstore. It provides credit card, SEPA Direct Debit, PayPal, and Wero as separate payment methods. The plugin supports authorization and later capture for eligible payment methods, full and partial refunds, and payment status updates through webhooks.

{% hint style="info" %}
Payment methods must be enabled both in the PAYONE account and in Smartstore. For a comparison with other payment plugins, see [Payment Providers and Payment Methods](paymentproviders.md).
{% endhint %}

## Supported payment methods

The plugin provides four payment methods:

- PAYONE Credit Card
- PAYONE SEPA Direct Debit
- PAYONE PayPal
- PAYONE Wero.

Each payment method can be enabled, sorted, and restricted separately under **Configuration > Payment Methods**. The credentials and basic PAYONE settings are shared. For more information, see [Setting up Payment Methods](../configuration/setting-up-payment-methods.md).

## Requirements

To use the plugin, you need a PAYONE account, the desired payment methods enabled for that account, and access to the PAYONE Merchant Portal. In the portal, create an API key and a webhook key. To process webhooks, the store must be publicly accessible over HTTPS.

{% hint style="info" %}
You can use the PAYONE preproduction environment for testing. Use the credentials and webhook key for the selected test or live environment.
{% endhint %}

## Configuration

The configuration connects Smartstore to PAYONE and controls webhook processing and optional payment fees. The following table lists settings shown for all four payment methods.

![Configuration of the PAYONE Wero payment method](../../.gitbook/assets/module_payone_configuration.png)

| Setting | Description |
|---|---|
| **Use test environment** | Uses the PAYONE preproduction environment. This option is enabled after installation. For live payments, turn it off and enter the corresponding live credentials. |
| **API Key Label** | The label assigned when the API key was created. PAYONE uses it as the merchant identifier in API requests. |
| **API key** | The key used to authenticate API requests. |
| **API secret** | The secret used to sign API requests. |
| **Test connection** | Checks the API Key Label and credentials against the selected environment without creating a payment. |
| **Webhook URL** | The address shown by Smartstore for PAYONE notifications. Copy it into the webhook configuration in the PAYONE portal. |
| **Webhook ID** | The identifier of the webhook key created in the PAYONE portal. It is distinct from the API key. |
| **Webhook secret** | The secret used to validate incoming webhook signatures. It is distinct from the API secret. |
| **Recover missing orders** | Allows an order to be recovered from a successful payment webhook if the normal return flow did not place it. |
| **Recover missing order x seconds after payment** | Minimum delay before attempting recovery. The default is **10 seconds**. |
| **Recover missing orders only up to x hours after payment** | Maximum age for recovery. The default is **24 hours**; `0` removes the age limit. |
| **Create order notes** | Records processed payment events as internal order notes. |
| **Additional fee** | A payment surcharge entered as a fixed amount in the store's primary currency or as a percentage. |

### Settings by payment method

#### Credit card and PayPal

For both payment methods, **Transaction mode** offers **Authorize immediately, charge later** and **Immediately charge**.

#### Wero

In addition to **Transaction mode**, Wero shows **Wero capture timing**. You can select shipment, delivery, availability, service fulfilment, or another time. This setting informs the buyer of the intended capture, but does not trigger or schedule it. The transaction mode must match the Wero operating mode configured at PAYONE: **SingleImmediate** corresponds to **Immediately charge**, and **EventDependent** corresponds to **Authorize immediately, charge later**. Changing the setting in Smartstore does not change the operating mode at PAYONE.

{% hint style="info" %}
**Transaction mode** is a shared PAYONE setting for credit card, PayPal, and Wero. Changing it on the configuration page for one of these payment methods also affects the other two.
{% endhint %}

### Set up the PAYONE Merchant Portal

1. Sign in to the PAYONE test or live portal.
2. Create an API key. Enter its **API Key Label**, **API key**, and **API secret** in Smartstore, then save the configuration.
3. Check the credentials with **Test connection**.
4. Under **Webhooks**, create a webhook key. Enter its **Webhook ID** and **Webhook secret** in Smartstore.
5. Add a webhook endpoint in the PAYONE portal using the **Webhook URL** shown in Smartstore.
6. Enable the desired payment methods in the PAYONE portal.

{% hint style="info" %}
If you operate multiple stores, select the appropriate store scope before configuring the plugin. For more information, see [Defining the Scope of Settings](../configuration/general-settings-preferences/defining-the-scope-of-settings.md).
{% endhint %}

### Authorization and capture

For credit card, PayPal, and Wero, **Immediately charge** requests capture during payment. With **Authorize immediately, charge later**, the payment is authorized first and can then be captured in Smartstore's order management. The available actions depend on the actual payment status. For general automatic capture settings, see [Payment](../configuration/general-settings-preferences/payment.md).

{% hint style="warning" %}
Payment surcharges may be restricted or prohibited depending on the country, customer group, and payment method. Check the requirements that apply to your store before enabling an additional fee.
{% endhint %}

## Checkout and payment status

After the customer selects a PAYONE payment method, Smartstore redirects them to the PAYONE hosted checkout. The order then initially receives the payment status **Pending**, **Authorized**, or **Paid**. A canceled or rejected payment does not result in a successful payment completion.

PAYONE reports later changes by webhook, including authorizations, captures, rejected or canceled payments, and refunds. To process these notifications, enter the **Webhook ID** and **Webhook secret** and configure the endpoint in the PAYONE portal.

When **Recover missing orders** is enabled, a matching payment webhook can recover an order that was not placed during the normal return flow from the available cart data. The minimum delay gives the normal order process priority; no recovery is attempted after the configured maximum age. If order notes are enabled, they record relevant webhook events and successful order recovery.

## Managing payments

Depending on the current payment status, the plugin supports these actions in Smartstore's order management:

- capturing a previously authorized payment
- issuing a full refund
- issuing a partial refund
- canceling a payment that has not yet been captured.

PAYONE webhooks reconcile confirmed refunds with the order, including refunds initiated in the PAYONE portal. If a refund requested through Smartstore is rejected later, the plugin corrects the refund amount recorded locally.

For more information about payment actions, see [Managing Orders](../sales/managing-orders.md) and [Payment Plugin Features](../configuration/setting-up-payment-methods.md#payment-plugin-features).

## Cookies and privacy

Payment takes place on PAYONE's hosted payment page. After the redirect, the cookie and privacy notices of PAYONE and, where applicable, the selected payment method apply.

When initiating a payment, Smartstore sends PAYONE the amount, currency, and references used to associate the customer and order with the payment. Include the payment process and data transfer in your store's privacy notice. For general information about cookie notices, see [Cookie Manager](../configuration/cookie-manager.md).

## Further information

- [Payment Providers and Payment Methods](paymentproviders.md)
- [Setting up Payment Methods](../configuration/setting-up-payment-methods.md)
- [Payment settings](../configuration/general-settings-preferences/payment.md)
- [Managing Orders](../sales/managing-orders.md)
- [Defining the Scope of Settings](../configuration/general-settings-preferences/defining-the-scope-of-settings.md)
- [Cookie Manager](../configuration/cookie-manager.md)
