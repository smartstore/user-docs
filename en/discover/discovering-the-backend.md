---
icon: gear
---

# Discovering the Backend

In the backend, you handle all the administrative tasks involved in running your store, such as maintaining the catalog, processing orders, and setting up payment and shipping methods. The main navigation takes you to the right area for each task. The [Actions menu](#actions-menu) gives you access to your account, help, and maintenance tools.

![The Smartstore backend](../.gitbook/assets/backend_dashboard.png)

Sign in to your store and choose **Admin** from the storefront navigation or **my account**. You can also open `<store-address>/admin` directly in your browser.

![Link to the backend in the storefront navigation](../.gitbook/assets/frontend_menu_navigation_admin.png)

## Main navigation

The main navigation menu consolidates all your daily shop tasks. Use **Catalog** to update products or **Sales** to process orders.

{% columns %}
{% column width="75%" %}
* **[Dashboard](the-dashboard.md):** Check new and incomplete orders, sales trends, and bestsellers at a glance. You can choose which cards appear when you [customize the dashboard](the-dashboard.md#customize-the-dashboard).
* **[Catalog](../manage/catalog/README.md):** Add [products](../manage/catalog/managing-products/creating-and-editing-products.md), change prices and images, or check inventory. You can also manage [categories](../manage/catalog/organizing-product-categories.md), variants, and reviews.
* **[Sales](../manage/sales/README.md):** Work through [orders](../manage/sales/managing-orders.md) from payment to shipment and handle returns. [Current carts, wishlists, and sales reports](../manage/sales/analyzing-sales-reports.md) show what customers are interested in and what sells.
* **[Customers](../manage/customers/README.md):** Update [customer accounts](../manage/customers/managing-customers.md), assign roles, and see who was recently active in your store. [Customer reports](../manage/customers/analyzing-customer-activity.md) include order values and registrations.
* **[Promotions](../manage/marketing-promotions/README.md):** Plan [discounts](../manage/marketing-promotions/managing-discounts.md) and [newsletter campaigns](../manage/marketing-promotions/managing-newsletter-campaigns.md). Manage subscribers and affiliates here too.
* **[CMS](../manage/content-management/README.md):** Edit [store pages](../manage/content-management/managing-pages-topics.md), [menus](../manage/content-management/edit-menu-items.md), and message templates. Widgets add content to designated places in the store.
* **[Configuration](../manage/configuration/README.md):** Set up [stores](../manage/configuration/managing-stores.md), languages, currencies, payment, shipping, and taxes. Create [import profiles](../manage/data-exchange/managing-import-profiles.md) and [export profiles](../manage/data-exchange/managing-export-profiles.md) for data exchange.
* **[System](../manage/system-maintenance/README.md):** Check logs, queued emails, and scheduled tasks. [Maintenance](../manage/system-maintenance/performing-common-maintenance-tasks.md) provides tools for day-to-day operations.
* **[Plugins](../manage/plugins/README.md):** See which extensions are installed and [manage or configure plugins](../manage/plugins/managing-plugins.md). You can also [install new ones](../manage/plugins/installing-plugins.md).
{% endcolumn %}

{% column width="25%" %}
![The main navigation](../.gitbook/assets/backend_menu_main.png)
{% endcolumn %}
{% endcolumns %}

{% hint style="info" %}
The menu items and functions you see depend on your permissions, store configuration, and installed plugins. Plugins can add further entries to the navigation.
{% endhint %}

## Actions menu <a href="#actions-menu" id="actions-menu"></a>

Click **Actions** (the gear icon) at the bottom of the navigation to access these options:

![The Actions menu](../.gitbook/assets/backend_menu_action.png)

| Button | What it does |
| --- | --- |
| **Stores** | Lists your stores. Select a store name to open its public storefront. **Preview mode** lets you check a theme or store in the [preview](common-concepts/previewing-themes-stores.md) without changing the live appearance. |
| **Languages** | Select another language for the backend interface. The page reloads after you make a selection. **Manage languages** takes you to the [language settings](../manage/configuration/managing-languages.md). This button appears only when more than one language is available. |
| **Help** | Contains **Documentation** for Smartstore guides, **Community** for the community, and **About Smartstore** for application information. |
| **Account** | Shows your own account in customer management, where you can edit the details available to you. |
| **Clear cache** | Clears cached application data. |
| **Clear database cache** | Clears the separate database cache if one is configured. Use only if you have the necessary expertise. |
| **Restart application** | Restarts the IIS-application. The store is briefly unavailable. |
| **Update available** | Appears when Smartstore detects a newer version and opens information about the update. |
| **Logout?** | The active user in the shop is logged out. |
