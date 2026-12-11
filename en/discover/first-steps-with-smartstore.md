---
icon: shoe-prints
---

# First Steps with Smartstore

Your store is installed, and you want to prepare it for its first orders? This guide walks you through the most important steps in the administration area. Follow them in order and check the result in your storefront after each step.

{% stepper %}
{% step %}
### Find your way around the administration area

Sign in with your administrator account and open the backend. The **Dashboard** will later show new orders and key figures for your store. The main navigation takes you to **Catalog**, **Sales**, **CMS**, and **Configuration**. For an introduction to the interface, see [Discovering the Backend](discovering-the-backend.md).
{% endstep %}

{% step %}
### Check the basic settings

Start with your store details. Under [Configuration](../manage/configuration/), check that the store name and contact details, as well as the required [languages](../manage/configuration/managing-languages.md) and [currencies](../manage/configuration/managing-currencies.md), match your business.

Next, set up an [email account](../manage/configuration/setting-up-email-accounts.md) for store messages. Send a test message and make sure it arrives. Also check the text and sender details in the [message templates](../manage/content-management/customizing-message-templates.md).
{% endstep %}

{% step %}
### Create categories and your first product

Start with a simple structure containing a few [categories](../manage/catalog/organizing-product-categories.md). Then create a [product](../manage/catalog/managing-products/creating-and-editing-products.md) under **Catalog > Manage Products**. Add at least a clear name, a description, a price, and a product image. Assign the product to a category and check its publication status and availability.

If you already have a product catalog, you can import the data instead of creating each product individually. To learn how to set up an import profile and check the imported products, see [Importing & Exporting Products](../manage/catalog/managing-products/importing-exporting-products.md).

Open the product page in your storefront. Are the text, image, and price displayed correctly? Does the product appear in the intended category? Fix these basics before adding a larger catalog.
{% endstep %}

{% step %}
### Set up checkout

Set up the [tax calculation](../manage/configuration/setting-up-tax-calculation.md) and assign the appropriate tax classes to your products. Set up [shipping methods and costs](../manage/configuration/setting-up-shipping-methods.md) for the countries you ship to. Enable and configure the [payment methods](../manage/configuration/setting-up-payment-methods.md) you want to offer. The options shown at checkout depend on your settings and the plugins you use.

Check combinations of destination country, shipping method, and payment method from a customer's perspective, including checkout as a guest without signing in. This helps you spot missing options or unexpected charges early.
{% endstep %}

{% step %}
### Complete your store content

Add the information customers need before placing an order. You can edit your own pages under **CMS > Topics**. Check your contact information and the details you provide about shipping and payment. The guide [Managing Pages & Topics](../manage/content-management/managing-pages-topics.md) explains how to create and edit pages.

Review and complete your store's legal content, such as terms and conditions, privacy policy and information on the right of withdrawal. Include any specific legal notices or disclaimers your offering requires. Make sure customers can find these pages easily.

Then view your storefront on a phone and on a larger screen. Check the navigation, readability, and appearance of your product images.
{% endstep %}

{% step %}
### Place a test order

Go through the entire buying process as a customer: find a product, add it to the cart, enter an address, choose a shipping and payment method, and place the order. Repeat the test as a guest without a customer account. If possible, use a payment method such as prepayment that does not charge you during the test. If you test a payment provider that charges immediately, a real payment may be made.

Then check:

* Are the product price, shipping costs, taxes, and total correct?
* Are the expected payment and shipping methods available?
* Does the customer receive the expected emails?
* Does the order appear under **Sales > Orders** with the correct details?
{% endstep %}
{% endstepper %}

The [Managing Orders](../manage/sales/managing-orders.md) guide shows you how to review and process an incoming order. If you ship physical goods, [Managing Shipments](../manage/sales/managing-shipments.md) explains how to record and track the shipment in the backend.

## Ready to launch?

Your store is ready for its first real orders when customers can see your products, checkout works for your target customers, store messages arrive, and you can follow a test order through the backend. After launch, check the [Dashboard](the-dashboard.md) and new orders regularly. To learn how to evaluate customer behavior, see [Analyzing Customer Activity](../manage/customers/analyzing-customer-activity.md).

{% hint style="info" %}
**Need help?** The [Getting Support](../get-started/getting-support.md) page explains the available services and support options.
{% endhint %}

{% hint style="info" %}
**Want to extend your store?** You can add functionality with plugins. [Extend Smartstore](../get-started/extend-smartstore/README.md) explains where to find plugins and how to install them.
{% endhint %}
