# Icons in the Shop Navigation

A T-shirt next to “Clothing” or an envelope next to “Contact” helps customers recognize a menu item at a glance. Starting with **Smartstore 7**, you can choose these symbols using the **Icon Kit**. Smartstore uses **HugeIcons Free (Stroke Rounded)** by default and also includes **Bootstrap Icons** and **Font Awesome Free**. You can browse all three libraries in the administration area and compare their icons.

**Choose an icon** when you edit a menu item or category. You can then decide **where it appears and at what size** for each menu area. For example, you can show category icons in the mobile menu and keep the top navigation bar text-only.

## Where customers see icons

| Menu area               | Where icons appear                                                                                                                                                                                                                                        |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Main menu**           | Beside items in the top navigation bar, such as “Offers”.                                                                                                                                                                                                 |
| **Main menu dropdowns** | Beside links in an open submenu. You can turn these icons on or off independently of the top navigation bar.                                                                                                                                              |
| **Off-canvas menu**     | In the navigation panel that slides in from the side, commonly used on smartphones. The setting also applies to its submenus.                                                                                                                             |
| **Category menu**       | Beside categories in the shop sidebar.                                                                                                                                                                                                                    |
| **My Account**          | Beside account links such as “Orders”. This menu always displays its own icons. You can adjust their size.                                                                                                                                                |
| **Mega Menu**           | The paid [Mega Menu](../../manage/plugins/mega-menu.md) Enterprise plugin lets you configure icons for group headings and their links separately. Within a group, icons appear beside links in vertical lists. Links arranged side by side use text only. |

## Assign an icon

**Menu item.** Open **CMS → Menus** and choose the menu you want to edit. Open an item, such as “Contact”. On the **General** tab, find the **Icon** field, choose a symbol and save the menu item.

**Category.** Starting with Smartstore 7, you can assign an icon to each category. Go to **Catalog → Categories** and open the category you want to edit. Under **General → Icon**, choose a symbol and save the category.

This is especially useful when your shop builds its menus from the catalog. Assign a T-shirt to “Clothing” once and the main menu, mobile navigation and category menu can all use it wherever they show that category and have icons enabled. The symbol also appears in the category tree in the administration area.

## Use the icon browser

In the **Icon** field, choose a source on the left, then open the icon picker on the right. Search for a symbol or browse the grid. Use the **Preview size** dropdown to enlarge the icons and compare details. You can set the size customers see in the shop separately.

| Source      | When to use it                                                                                                                                                              |
| ----------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Kit**     | A kit is a selection of icons put together for the shop. Start here for familiar symbols such as a shopping cart or an envelope.                                            |
| **Library** | Browse icons from a particular provider, such as HugeIcons, Bootstrap Icons or Font Awesome. Choose a library when a kit is missing a symbol or you want a specific design. |

![Choose a collection under “Kits” or “Libraries” to decide which icons to browse.](../../.gitbook/assets/icon-browser-library-selection.jpg)

{% hint style="info" %}
**How does the choice affect your shop?** Smartstore combines the icons in a kit into a single image file called a _sprite_. A customer’s browser can reuse this file to display several icons. Choosing a library icon saves that specific design for the menu item. The kit itself stays the same, and the item keeps its chosen design even if you later change the shop’s default library.
{% endhint %}

![The icon browser with the T-shirt selected, the icon grid open and all three preview sizes visible.](../../.gitbook/assets/icon-browser-t-shirt.png)

### Customize the selected icon

After choosing an icon, use the **toolbar** to adjust its appearance. Menu items offer the full set of tools. For categories, you can adjust the color, flip, rotation and animation. In some views, the three-dot button opens additional tools.

| Tool                                | Effect in the shop                                                                                                                                                                   |
| ----------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Color**                           | Sets a color for the icon. For example, use an accent color for “Offers”.                                                                                                            |
| **Opacity**                         | Controls how much of the background shows through the icon. Lower the opacity for a subtler effect.                                                                                  |
| **Flip horizontally or vertically** | Mirrors the icon from left to right or top to bottom. For example, flip an arrow to point in the opposite direction.                                                                 |
| **Rotation**                        | Rotates the icon by the selected angle.                                                                                                                                              |
| **Size**                            | Sets the size of this particular icon in the shop. This takes precedence over the size set for the menu area.                                                                        |
| **Animation**                       | Adds movement to the icon. Choose **No animation** to keep it still.                                                                                                                 |
| **Stroke width**                    | With the included **HugeIcons Free (Stroke Rounded)** icons, you can make the lines thinner or thicker. **Bootstrap Icons** and **Font Awesome Free** use a fixed stroke appearance. |

## Configure icons for each menu area

Open **Configuration → Settings → Icons**. There are separate settings for **Main menu**, **Main menu dropdowns**, **Off-canvas menu** and **Category menu**. For example, you can turn off icons in the main menu and keep them visible in its dropdowns.

| Setting           | What it does                                                                                                                                                                                    |
| ----------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Display icons** | Shows or hides icons beside items in this menu area. Your icon choices are saved either way. Arrows for opening submenus remain visible.                                                        |
| **Icon size**     | Choose **16, 20 or 24 pixels** as the default size for this area. For example, use 16 pixels for a compact top navigation bar and 20 pixels to make icons easier to see in the off-canvas menu. |
| **Fallback icon** | Sets an optional shared symbol for items without their own icon. It fills gaps in a menu group when at least one item already has an icon. A group with no assigned icons remains a text list.  |

Under **My Account icon size**, you can also choose 16, 20 or 24 pixels. Size is the only setting for this menu area.

![Icon settings for the main menu dropdowns and the off-canvas menu. Each group has a display switch, an icon size and a fallback icon.](../../.gitbook/assets/icon-settings-main-menu-dropdowns-offcanvas.png)

**Which fallback icon should I choose?** A simple right arrow or right-pointing chevron works well in a list of links. Both suggest that the link leads somewhere without implying anything about its destination. If “Clothing” already has a T-shirt icon, for example, the other links in the group can use a small arrow. To highlight “Clothing” alone, leave the **Fallback icon** field empty.
