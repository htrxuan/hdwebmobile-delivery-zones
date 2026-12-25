=== HDWebmobile Delivery Zones ===
Contributors: htrxuan
Donate link: https://paypal.me/htrxuan/20
Tags: delivery zones, local delivery, local pickup, delivery fee, postcode
Requires at least: 6.4
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 1.0.4
Requires Plugins: woocommerce
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Add a delivery fee and a checkout note, such as pickup instructions, for the postcodes you choose, on both the Classic and the Block checkout.

== Description ==

HDWebmobile Delivery Zones lets you add a fee (or a free local-pickup note) for orders shipping to postcodes you choose. There is nothing for a shopper to select at checkout -- the matching zone, and its fee, are resolved automatically from their own shipping address.

= What makes it different =
* **It works alongside your shipping methods, not instead of them.** Keep your WooCommerce shipping zones and rates as they are; a delivery zone adds its own fee line and note on top, for example a surcharge for outlying districts or pickup instructions for one neighbourhood.
* **Wildcard postcodes.** One pattern like "7001*" covers every postcode with that prefix, so a whole district is one line, not a long list.
* **A note at checkout, not just a fee.** Each zone can show its own message in the order summary, and it updates as the shopper edits their address -- including on the block-based checkout.
* **Nothing to choose, nothing to tamper with.** The zone is matched from the shipping postcode on the server, so there is no field at checkout for a shopper to pick a cheaper zone.
* **Free, with every feature included.** There is no paid tier or upgrade.

= Technical & Security Highlights =
* There is no zone-selection field on the checkout form at all. The applicable zone is always looked up from the shipping postcode WooCommerce's own customer object is currently tracking -- never a value read from the request.
* The fee actually charged is always re-read fresh from the matched zone's own saved configuration by its id, right before it's applied -- never a number supplied by anything else.
* **HPOS compatible.** Declared compatible with WooCommerce High-Performance Order Storage. Order data, where used, goes through the WooCommerce order API.

= Key Features =
* Any number of zones, each matched by exact postcodes or a wildcard prefix (e.g. "9021*")
* An optional fee per zone, and an optional note shown at checkout (e.g. pickup instructions)
* Works identically on classic and block-based checkout

= Scope & Limitations =
* Postcode-based matching only -- no city/state or radius-based zones in this version
* One fee per matched zone; the first matching zone wins if postcode patterns overlap

= Enjoying this plugin? =
If it helps your site, please consider [leaving an honest review on WordPress.org](https://wordpress.org/support/plugin/hdwebmobile-delivery-zones/reviews/#new-post) -- it helps other WordPress users find it. Found a problem or have an idea? Please [open a support topic](https://wordpress.org/support/plugin/hdwebmobile-delivery-zones/) first so it can be fixed.

= Need help with your store? =
This plugin is made by [HD Web Mobile](https://hdwebmobile.com/), a small WordPress and WooCommerce studio. If you'd like it set up or customised for your site, or your site has a speed, checkout or PHP update problem, there are [fixed-price fixes and custom work](https://hdwebmobile.com/pricing/). Questions about the plugin itself are always answered for free here in the support forum.

== External services ==

This plugin can connect to the WordPress.org Plugin Directory API (api.wordpress.org), but only after an administrator clicks "Look up on WordPress.org" on the WooCommerce > HDWebmobile page. The lookup asks which plugins by the author "htrxuan" are listed on WordPress.org, so newly released HDWebmobile plugins can be installed from that page. It runs at most twice a day, only while an administrator who can install plugins views that page, and it can be turned off again with "Stop looking up". The request contains only the author name, plus the information WordPress sends with every request (your site's address and WordPress version in the user agent). No store, order or customer data is sent. WordPress.org privacy policy: https://wordpress.org/about/privacy/

== Installation ==

1. Upload the plugin files to the `/wp-content/plugins/hdwebmobile-delivery-zones` directory, or install the plugin through the WordPress plugins screen directly.
2. Activate the plugin through the 'Plugins' screen in WordPress. WooCommerce must already be installed and active.
3. Go to **WooCommerce > HDWebmobile > Delivery Zones** to add your zones.

== Frequently Asked Questions ==

= Does it work with High-Performance Order Storage (HPOS)? =
Yes. The plugin declares HPOS compatibility and uses the WooCommerce order API, so it works with both HPOS and the older posts-based order storage.

= Does it work with the block-based Cart and Checkout? =
Yes. The fee and note update as the shopper edits their address, on both the block-based and the classic Checkout.

= Will it work with my theme? =
It extends WooCommerce's own cart and checkout, so it follows your theme's styling on both classic and block themes.

= Does it send data to external services? =
No store, order or customer data is sent anywhere, and there is no tracking. The only remote request is an optional WordPress.org plugin lookup that an administrator can turn on; see the External services section.

== How to Use ==

= 1. Add a zone =
Give it a name, a comma-separated list of postcodes or wildcard patterns, a fee, and an optional note.

= 2. It applies automatically =
When a shopper's shipping postcode matches, the fee and note appear at checkout with nothing for them to select.

== Screenshots ==

1. The delivery zones table under WooCommerce > HDWebmobile.
2. A matched zone's fee and note shown at checkout.

== Changelog ==

= 1.0.4 =
* Fixed: no zone fee or note on carts that hold only virtual products.

= 1.0.3 =
* New: an optional "Look up on WordPress.org" button on the WooCommerce > HDWebmobile page. When an administrator turns it on, newly released HDWebmobile plugins can be installed from that page. It is off by default; see External services in this readme.

= 1.0.2 =
* Improved: on the WooCommerce > HDWebmobile page, other HDWebmobile plugins that are on WordPress.org open WordPress's own plugin details window, where they can be installed. Plugins that are installed but inactive can be activated from their card.

= 1.0.1 =
* Declares compatibility with the WooCommerce Cart and Checkout blocks.
* The WooCommerce > HDWebmobile page is now a card grid with one card per plugin; each card opens its own view, and the page's styles and scripts load only on that page.

= 1.0.0 =
* Initial release: postcode-based delivery zone fees and checkout notes, resolved entirely server-side from the shopper's own shipping address, on classic and block checkout.

== Upgrade Notice ==

= 1.0.4 =
Fixed: no zone fee or note on carts that hold only virtual products.
