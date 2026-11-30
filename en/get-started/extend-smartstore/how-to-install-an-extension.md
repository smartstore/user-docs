# How do I install an extension?

{% hint style="info" %}
You can download purchased extensions again from their detail pages in the [Smartstore Community Marketplace](http://community.smartstore.com/marketplace).
{% endhint %}

Extensions let you customize your Smartstore:

- Plugins add functionality
- Themes change its appearance
- Language resources provide translated text.

You install extensions in the administration area. Plugins and themes require a **.zip** package. You can download language resources directly in the administration area or import them from an **.xml** file.

### Plugins

First, upload the plugin package. Then install the plugin in the plugin management area.

1. Go to **Plugins > Manage plugins** and click **Upload plugin**.
2. Select the **.zip** file you received and click **Upload & Install package file**. Smartstore extracts the package.
3. Under **Edit**, click **Reload list of plugins**. Find the new plugin and click **Install**.
4. Click **Execute tasks** to complete the installation. You can then configure the plugin if needed.

![Upload a plugin](../../.gitbook/assets/extend-smartstore_how-to-install_plugin.png)

### Themes

Smartstore installs a theme when you upload its package. You can then activate and customize it for the shop you want.

1. Go to **Configuration > Themes** and click **Upload theme**.
2. Select the **.zip** file you received and click **Upload & Install package file**.
3. Click **Reload themes**. If necessary, select the shop, then activate or configure the installed theme.

![Upload a theme](../../.gitbook/assets/extend-smartstore_how-to-install_theme.png)

### Language resources

You can download available languages directly in Smartstore. If you have received your own or previously exported language resources as an **.xml** file, import them into an existing language.

1. Go to **Configuration > Regional Settings > Languages**. Under **Available Languages**, click **Download** to install a listed language. If the language you want is not listed, click **Add new**, create the language, and save it.
2. To import an **.xml** file, open the language under **Installed Languages**. Select **Resources > Import resources**, leave the **Xml file** tab selected, choose the file, and click **Import resources**.
3. To make the language available for customers to select in your shop, select **Published** in the language settings and save your changes.

![Language management showing installed and available languages](../../.gitbook/assets/extend-smartstore_how-to-install_language.png)
