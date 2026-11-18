# 1. Install and first run

## Requirements

| Item | Minimum |
|---|---|
| WordPress | 7.0 |
| WooCommerce | 11.2 |
| PHP | 8.1 |
| Order storage | High-Performance Order Storage (HPOS) or legacy post storage; both are supported |
| User role | Shop Manager or Administrator (the `manage_woocommerce` capability) |

## Install the free plugin

**From WordPress.org** (once published):

1. In WordPress go to **Plugins → Add New**.
2. Search for **WPEssential Shipping Margin Monitor for WooCommerce**.
3. Click **Install Now**, then **Activate**.

**From a ZIP file:**

1. Go to **Plugins → Add New → Upload Plugin**.
2. Choose `wpessential-shipping-margin-monitor-for-woocommerce.zip` and click **Install Now**.
3. Click **Activate Plugin**.

If WooCommerce is not active, WordPress will not activate the plugin and shows that it requires WooCommerce. Activate WooCommerce first.

## Install the Pro add-on

1. Make sure the free plugin is installed and active.
2. Upload `wpessential-shipping-margin-monitor-pro-for-woocommerce.zip` under **Plugins → Add New → Upload Plugin** and activate it.

Pro shows **"Shipping Margin Monitor Pro needs WPEssential Shipping Margin Monitor for WooCommerce and WooCommerce to be installed and active."** if either is missing, and stays inactive until they are.

On the **Plugins** screen the free plugin then shows **Required by: WPEssential Shipping Margin Monitor Pro for WooCommerce**. WordPress will not let you deactivate the free plugin while Pro is active; deactivate Pro first.

## Where to find it

**WooCommerce → Shipping Margin Monitor** opens the dashboard. On the **Plugins** screen each plugin also shows **Documentation** (this guide) next to **Deactivate**, and the free plugin shows **Dashboard**. The dashboard header has a **Documentation** button too. The cost fields are in every order's edit screen (**WooCommerce → Orders → open an order**).

## What you see on day one

Until you record costs, the dashboard shows what customers paid for shipping but no confirmed cost, so variance reads **Not available** and coverage is **0%**. That is expected: the plugin never guesses a cost.

Next: [Key ideas](Key-ideas-evidence-tax-and-currency) explains which costs count. Then [record your first cost](Recording-a-cost-on-an-order).

## Upgrading from an older build named "Shipping Cost Monitor"

Earlier builds were called "Shipping Cost Monitor" and used a different folder name. If one is still active, the new plugin pauses itself and shows **"WPEssential Shipping Margin Monitor for WooCommerce is paused because an older build of this plugin (named "Shipping Cost Monitor") is active."** Deactivate the older build; your cost records carry over because they are stored on the orders.

## Removing the plugin

- **Free:** deactivating or deleting keeps every cost record on your orders. Reinstalling shows them again. The free plugin stores no settings. Deleting it also removes a ShipStation key left by a pre-1.0 test build, unless Pro is installed.
- **Pro:** deleting Pro removes the stored ShipStation API key. Costs it saved stay on the orders. Pro is sold on the WooCommerce.com Marketplace: its subscription, renewals and updates are managed there, through the WooCommerce.com Update Manager. Pro never asks WordPress.org for updates.
