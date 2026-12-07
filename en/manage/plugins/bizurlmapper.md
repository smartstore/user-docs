# BizUrlMapper

> Keep old SmartStore.biz URLs accessible

The **BizUrlMapper** plugin redirects old, static URLs from a **SmartStore.biz** installation to the corresponding pages in the new Smartstore shop. It is intended for migrations from SmartStore.biz to Smartstore.

{% hint style="info" %}
During migration, check whether existing shop URLs redirect after the move. Without suitable redirects, links from search engines, bookmarks, and other websites may lead nowhere, and search rankings may drop as a result.
{% endhint %}

## Which URLs are redirected?

The plugin handles old URLs ending in `.html` or `.htm`. For individual product, category, and other content URLs, the corresponding mappings must have been carried over during migration. When someone visits one of these old URLs, the plugin permanently redirects them to the stored new URL.

The plugin recognizes certain classic page URLs without them needing to be mapped individually:

| Old page | Destination in the new shop |
| --- | --- |
| `/suche.html` | Home page |
| URLs containing `/hersteller` | Manufacturer list |
| `agb.html`, `impressum.html`, `datenschutz.html` | Corresponding information page |
| `zahlarten.html` | Payment information |
| `kundeninfo.html`, `versandarten.html` | Shipping information |
| `kontakt.html`, `ueber-uns.html` | Corresponding information page |

These built-in redirects require the respective destination page to be accessible in the new shop. Check the information pages in particular after migration.

## Check the redirects

1. Visit a selection of important old product, category, and content URLs.
2. Check that the expected page appears in the new shop.
3. Also test the old URLs for terms and conditions, the legal notice, privacy information, and contact.
4. If you operate multiple shops, check the redirects in each shop.

A successful redirect returns the HTTP status **301 (Moved Permanently)**. If a URL does not redirect, first check whether a mapping for that old URL was carried over and whether the destination page is accessible. The plugin does not redirect URLs without a matching mapping or built-in destination.

Mappings are cached for up to **30 days**. If changes do not appear immediately, [clear the application cache](../system-maintenance/clearing-cache.md) and test again.

## Related topics

- [Installing Plugins](installing-plugins.md)
- [SEO](../../discover/common-concepts/seo.md)
- [Managing SEO Names](../system-maintenance/managing-seo-names.md)
- [LegacyUrlRewriter](legacyurlrewriter.md) for importing old product and category URLs
- [UrlRewriter](urlrewriter.md) for custom redirect rules
