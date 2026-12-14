# Channable

> Product data for every channel.

The **Channable** plugin lets you provide Smartstore product data as a CSV, XML, or JSON feed for import into [Channable](https://www.channable.com/). An export profile determines which products and fields appear in the feed.

{% hint style="info" %}
For an introduction to providing catalog data to external services, see [Exporting Product Feeds](../catalog/managing-products/exporting-product-feeds.md).
{% endhint %}

## Create an Export Profile

Create a separate export profile for each file format you need. This also lets you use different product selections or languages for different Channable imports.

![Creating an export profile](../../.gitbook/assets/module_channable_export_profile_provider-selection.png)

1. Open **Configuration > Export** and select **Add New**.
2. Choose **Channable CSV product feed**, **Channable XML product feed**, or **Channable JSON product feed**.
3. Give the profile a descriptive name under **General** and save it.
4. Use the **Filter** and **Projection** tabs to select products and configure the feed data.

For general profile functions, including file names, execution, and deployment, see [Managing Export Profiles](../data-exchange/managing-export-profiles.md).

## Configure the Feed

The following settings are available in the export profile. On the **Projection** tab, you determine how Smartstore prepares the selected product data for the feed. These settings are particularly relevant to Channable:

| Setting | Description |
| --- | --- |
| **Store**, **Language**, and **Currency** | Set the context for links, translated text, and prices. |
| **Export attribute combinations** | Outputs variants as separate feed entries, including their product and attribute data. |
| **Do not export grouped products** | Omits grouped products from the feed. |
| **Product price** | Selects the price type used in the feed. |
| **Shipping time**, **Shipping costs**, and **Free shipping threshold** | Set fallback values and a threshold for shipping information. |
| **Number of pictures** and **Product picture size** | Control the number of pictures and the size of the main picture. |
| **Manufacturer\\Brand** | Supplies a fallback value when no brand can be determined for a product. |
| **Product description** | Controls how the full product description is prepared. |

## Product Data in the Feed

The feed includes, among other fields, the product ID, SKU, GTIN, manufacturer part number, brand, title, descriptions, category, product URL, images, price, currency, stock, availability, shipping time, and shipping costs. Which fields contain values depends on the product data and export profile settings.

For a discounted product, the feed outputs the regular price as `price` and the current sale price as `sale_price`. Smartstore outputs the condition as `new`, `used`, or `refurbished`. Depending on the product and stock settings, availability is `in_stock`, `out_of_stock`, `backorder`, or `preorder`.

## Map Variants

Enable **Export attribute combinations** on the **Projection** tab if variants with their own data should appear in the feed. Smartstore then outputs them as separate entries and automatically associates them with the parent product.

Color, size, material, gender, and age group can come from the attributes selected for each variant. Add the required mapping to the product attribute, for example **Color**. It then applies to variants of products using that attribute.

1. Open **Catalog > Product Attributes** and edit the attribute.
2. Enter the matching value under **Mappings to export fields**. Use a separate line for each mapping.
3. Save the attribute.

| Entry | Feed value |
| --- | --- |
| `channable:color` | Color |
| `channable:size` | Size |
| `channable:material` | Material |
| `channable:gender` | Gender |
| `channable:age_group` | Age group |

Smartstore uses the selected value of each variant in the language specified by the export profile. The selected variant attributes also appear together in the feed, for example as `Color=Blue|Size=M`.

To set up attributes and assign them to products, see [Understanding Product Variants](../catalog/managing-products/understanding-product-variants.md).

## Provide the Feed

When you create a Channable export profile, Smartstore adds an active **Public folder** deployment. The **Deployment** tab shows the publishing destination and, after a successful export, the public feed file. Use its URL to let Channable retrieve the feed.

![Deploying the Channable feed](../../.gitbook/assets/module_channable_export_profile_tab_deployment.png)

Start the first export with **Run Now** in the profile list or **Export** in the open profile. Then use the output file and **Activity Log** to confirm that the expected products and data were exported. If Channable needs to retrieve the feed repeatedly from the same URL, use a file name pattern without a changing timestamp or random value.

To keep the file up to date, enable the scheduled task associated with the export profile and set its schedule. The profile must also be active. The feed is updated when the task runs, rather than immediately after each product change. For scheduling instructions, see [Managing Scheduled Tasks](../system-maintenance/managing-scheduled-tasks.md).

{% include "../../.gitbook/includes/consultation_request_plugin.md" %}

## Further Information

- [Exporting Product Feeds](../catalog/managing-products/exporting-product-feeds.md)
- [Managing Export Profiles](../data-exchange/managing-export-profiles.md)
- [Understanding Product Variants](../catalog/managing-products/understanding-product-variants.md)
- [Managing Scheduled Tasks](../system-maintenance/managing-scheduled-tasks.md)
