# The Dashboard

The dashboard is the home page of the Smartstore administration area. It gives you an at-a-glance view of what matters in your store: new orders, outstanding work, sales trends, and customer activity. This helps you see where action may be needed and explore developments in more detail. The information shown depends on your permissions and how your dashboard is arranged. Figure 1 shows an example.

![The home page of the administration area](../.gitbook/assets/backend_dashboard_overview.png)

{% hint style="info" %}
**Chart colors:** The colors used in dashboard line and pie charts are controlled by the **theme configuration**. The default colors are **red**, **sunflower yellow**, **blue**, **green**, and **gray**. If the theme configuration has been changed, the colors may differ.
{% endhint %}

## Dashboard widgets

The default layout contains the following widgets. You can add other available widgets through **Widgets**.

### Incomplete orders

See how many orders are still incomplete and their total value. The periods **Today**, **Last 7 days**, **Last 28 days**, and **This year** help you see whether outstanding orders are increasing. Figure 2 shows the widget.

![Incomplete orders shown as pie charts](../.gitbook/assets/backend_dashboard_widget_incomplete-orders.png)

Incomplete orders are shown as pie charts. The colors indicate their status: red represents orders that have not been shipped, sunflower yellow represents unpaid orders, and blue represents new orders.

### Orders

The chart shows how your orders change over time. Switch between **Today**, **Yesterday**, **Last 7 days**, **Last 28 days**, and **This year** to put recent results in context. Figure 3 shows the line chart.

![Orders shown as colored lines](../.gitbook/assets/backend_dashboard_widget_orders.png)

Colored lines distinguish the order statuses: blue represents completed orders, green represents orders being processed, sunflower yellow represents pending orders, and gray represents canceled orders.

{% columns %}
{% column width="50%" %}
### Bestsellers

Which products sell most often, and which generate the highest sales amount? Switch between **By quantity** and **By amount** to see both views. This can help you plan your product range and promotions. Under **Configure widget**, choose how many products to display, from 1 to 50. Figure 4 shows the bestseller list.

{% hint style="info" %}
Click a product name to open its product details page.
{% endhint %}
{% endcolumn %}

{% column %}
![Bestsellers sorted by quantity sold](../.gitbook/assets/backend_dashboard_widget_bestsellers.png)
{% endcolumn %}
{% endcolumns %}

### Top customers

This widget shows customers with the most orders or the highest order totals, helping you keep important customer relationships in view. Switch between **By quantity** and **By amount**. Under **Configure widget**, choose how many customers to display, from 1 to 50. Figure 5 shows the customer list.

![Top customers with order counts and order totals](../.gitbook/assets/backend_dashboard_widget_top-customers.png)

{% hint style="info" %}
Click a customer name to open the customer page.
{% endhint %}

### Customer registrations

The chart shows how the number of new customer accounts changes over time. For example, you can check whether registrations increased after a promotion. Switch between **Today**, **Yesterday**, **Last 7 days**, **Last 28 days**, and **This year**. This widget has no settings of its own. Figure 6 shows the registration chart.

![Chart of customer registrations](../.gitbook/assets/backend_dashboard_widget_customer-registrations.png)

### Latest orders

This table is a quick way to review recently placed orders. It shows details such as status, amount, and customer. Click an order number to open the order. Under **Configure widget**, choose how many orders to display, from 1 to 50. Figure 7 shows the order list.

![List of the latest orders](../.gitbook/assets/backend_dashboard_widget_latest-orders.png)

{% hint style="info" %}
Click the order number or status to open the order page. The customer name links to the customer page.
{% endhint %}

### Statistics

Store statistics bring together figures for products, customers, orders, media, shopping carts, and wish lists. They provide a quick view of your store's size and activity. Figure 8 shows the figures in the widget.

![Key figures for the catalog, customers, and orders](../.gitbook/assets/backend_dashboard_widget_statistics.png)

### Contact inquiries

Keep track of new contact inquiries and open the corresponding message directly. The widget shows newly recorded inquiries whose email is still available. Under **Configure widget**, choose how many inquiries to display, from 1 to 50. Figure 9 shows the inquiry list.

![Contact inquiries with links to their messages](../.gitbook/assets/backend_dashboard_widget_contact-inquiries.png)

{% columns %}
{% column width="50%" %}
### Payment methods

See which active payment methods your customers use and the order amounts associated with them. Switch between **By quantity** and **By amount** to compare usage. Under **Configure widget**, choose how many payment methods to display, from 1 to 50. You can also enter payment fee rates there. Figure 10 shows the report.

{% hint style="info" %}
The displayed fees are estimates for paid orders.
{% endhint %}
{% endcolumn %}

{% column %}
![Payment methods ranked by order count](../.gitbook/assets/backend_dashboard_widget_payment-methods.png)
{% endcolumn %}
{% endcolumns %}

### Newsfeed

This widget shows current news from Smartstore so you can stay informed about the platform. It is a fixed part of the dashboard and cannot be changed.

## Customize the dashboard

If you have the required permission, open the dashboard and click **Customize dashboard**. In edit mode, you can:

1. Use **Widgets** to add a widget or show a hidden widget again.
2. Move widgets and change their width or height, where the widget allows it.
3. Use **Configure widget** to change the settings of a configurable widget.
4. Undo or redo a change.

Use the **Layout width** buttons to check the arrangement at different screen sizes. **Hide in this view** hides a widget only at the selected layout width. **Remove from all views** removes it from every layout width. Figure 11 shows the controls in edit mode.

![Dashboard editing toolbar](../.gitbook/assets/backend_dashboard_toolbar.png)

Click **Save** to apply your changes. Click **Cancel** to leave edit mode without saving.

## My dashboard and the shared dashboard

With the **Customize own dashboard** permission, you can edit **My dashboard**. These changes apply to your own dashboard.

With the **Manage shared dashboard** permission, you can also edit the **Shared dashboard** and choose **Save for everyone**. It serves as the shared default. Existing personal dashboards remain in place when you save the shared default.

Use **Reset to the shared layout** to remove your personal customization. **Reset to the system default** removes the customization of the shared dashboard. Resetting discards unsaved changes.
