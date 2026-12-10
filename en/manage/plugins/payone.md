# PAYONE

With **PAYONE**, you can offer credit card, SEPA Direct Debit, PayPal, and Wero as payment methods in your store. Customers select a payment method during checkout and complete the payment on a page provided by PAYONE. They then return to the store, where Smartstore completes the order process and records the payment status on the order.

The four PAYONE payment methods can be enabled and sorted independently in Smartstore. Credentials and basic settings are shared across all PAYONE payment methods.

## Pay with PAYONE

After selecting **PAYONE Credit Card**, **PAYONE SEPA Direct Debit**, **PAYONE PayPal**, or **PAYONE Wero**, the customer initially remains in Smartstore checkout. Smartstore redirects them to the payment page provided by PAYONE only after they click **Pay now**. There, the customer enters the information required for the selected payment method and confirms the payment. After completing it successfully, they return to the store.

For credit card, PayPal, and Wero, you can choose whether PAYONE captures the amount immediately or only authorizes it. You can capture an authorized payment later in order management. The order then shows the payment status **Authorized** or **Paid**, respectively.

## Account Setup

To set up the plugin, you need a PAYONE account and access to the PAYONE Merchant Portal. If a payment method you want to offer is missing there, contact PAYONE.

1. In Smartstore, open one of the PAYONE payment methods under **Configuration > Payment Methods**. Enable **Use test environment** if you are using the PAYONE test portal.
2. In the PAYONE Merchant Portal, open **Technical Settings > Payment API** and select **Add API Key**. You can choose a label such as your store name.
3. Enter the **API Key Label**, **API key**, and **API secret** in the Smartstore configuration you opened earlier.
4. In the PAYONE Merchant Portal, create a webhook key under **Webhooks**. Enter the **Webhook ID** and **Webhook secret** in Smartstore.
5. Copy the **Webhook URL** shown in Smartstore and add a webhook endpoint with that address in the PAYONE Merchant Portal.
6. Save the Smartstore configuration. Finally, use **Test connection** to check whether Smartstore can reach PAYONE with the API credentials in the selected environment.

## Configuration

| Setting | Description |
|---|---|
| **Use test environment** | Connects Smartstore to the PAYONE preproduction environment. Use the corresponding test credentials. For live operation, disable this setting and enter your production credentials. |
| **API Key Label** | The label chosen for the API key in the PAYONE Merchant Portal. PAYONE uses it as the merchant identifier. |
| **API key** | The key used to authenticate API requests. |
| **API secret** | The secret used to sign API requests. |
| **Test connection** | Checks the API Key Label and credentials in the selected environment without creating a payment. |
| **Webhook URL** | The address displayed by Smartstore for PAYONE status notifications. Add it as a webhook endpoint in the PAYONE Merchant Portal so Smartstore can update the payment status of the associated order. |
| **Webhook ID** | The identifier of the webhook key created in the PAYONE Merchant Portal. It is distinct from the API key. |
| **Webhook secret** | The secret used to verify incoming webhook notifications. It is distinct from the API secret. |
| **Transaction mode** | Shared by credit card, PayPal, and Wero. **Immediately charge** requests capture when the order is placed. With **Authorize immediately, charge later**, PAYONE initially authorizes the amount. You can capture it later in order management. For Wero, the selection must match the operating mode of the PAYONE account: **SingleImmediate** for immediate capture and **EventDependent** for later capture. |
| **Wero capture timing** | Available only for Wero. Tells the customer when a later capture is intended. This selection does not trigger or schedule capture. |
| **Recover missing orders** | Allows an order to be recovered from the remaining cart data after a confirmed PAYONE payment if the usual return to the store and order completion were interrupted. |
| **Recover missing order x seconds after payment** | Minimum delay before attempting recovery. It gives the regular checkout process time to complete the order. Default: **10 seconds**. |
| **Recover missing orders only up to x hours after payment** | Limits the age of a payment for which recovery may still be attempted. Default: **24 hours**. Set it to `0` to remove the time limit. |
| **Create order notes** | Records relevant PAYONE status changes and any completed order recovery on the order. |
| **Additional fee** | Adds a fixed or percentage surcharge for the payment method. |

## Managing payments

You can capture an authorized payment in order management or cancel it before capture. The plugin supports full and partial refunds for payments that have already been captured.

PAYONE also informs Smartstore about later status changes. This includes refunds initiated directly in the PAYONE portal. If PAYONE subsequently rejects a refund requested in Smartstore, the plugin corrects the refund amount recorded on the order.

For more information about the available actions, see [Managing Orders](../sales/managing-orders.md) and [Payment Plugin Features](../configuration/setting-up-payment-methods.md#payment-plugin-features).

{% include "../../.gitbook/includes/consultation_request_plugin.md" %}

## Further information

* [Payment Providers and Payment Methods](paymentproviders.md)
* [Setting up Payment Methods](../configuration/setting-up-payment-methods.md)
* [Managing Orders](../sales/managing-orders.md)
