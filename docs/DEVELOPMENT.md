# Developer notes: waiter24 for Magento 2

For installation and settings, see the [README](../README.md).

The export uses the same JSON format as the other waiter24 integrations. See
[`examples/menu-import-sample.json`](../examples/menu-import-sample.json).

## How it works

- **Mapping** (`Model/MenuExporter`): Magento categories are hierarchical, so the
  shallowest category → `category` and the next level → `subcategory`. Simple
  products map directly; configurable products expose their children as
  `variations`. `special_price` below `price` becomes `sale_price`. Stock drives
  `is_available` (unless Simple Stock Mode is on).
- **What is exported**: enabled products that are visible individually
  (`VISIBILITY_BOTH | IN_CATALOG | IN_SEARCH`) in the store view being pushed.
  Configurable variants carry "Not Visible Individually", so they are excluded —
  the assistant must not offer a product whose page does not exist.
- **Sync**: **Export Now** pushes on demand, and a daily cron
  (`waiter24_export_menu`, 03:00) pushes on its own **once
  `export/auto_sync` is switched on** — it is off by default, so a store that has
  only just installed the module never exports until someone asks it to. Stores
  configured before 1.2.0 are switched on explicitly by
  `Setup\Patch\Data\EnableAutoSyncForConfiguredStores` (any scope with a token
  saved), so their nightly push survives the upgrade. The catalogue goes out in slices of
  200 products that share one `import_session`, ending with a `final` call —
  neither side holds the whole catalogue, and only that closing call hides what
  the store no longer sells, so an export that dies half way leaves the previous
  menu alone.
- **Realtime sync** (1.3.0+, rides the same `auto_sync` switch): saving a product
  (`catalog_product_save_after`) or its stock (`cataloginventory_stock_item_save_after`)
  queues it for a debounced push, flushed by a per-minute cron
  (`waiter24_realtime_push`) that reuses the same per-store token/auto_sync gate
  as the daily export. A product that just became disabled, "Not Visible
  Individually", or unassigned from the store's website is pushed as
  `is_available: false` rather than silently dropped — `upsert` never hides an
  absent item on its own. A hard delete has nothing left to re-read at flush
  time, so it is only picked up by the next scheduled export.
- **Widget**: a frontend block injects `widget.js` (with the public widget key)
  before `</body>` on every storefront page when enabled — except in Demo Mode,
  where the tag is rendered only on requests carrying `?waiter24_demo=1`.
- **Cart bridge** (`Controller/Cart`): two storefront endpoints implementing the
  platform-neutral contract the chat widget speaks on every CMS. They act on the
  visitor's own quote via the session cookie, so add-to-cart from chat works the
  same on Luma, Hyvä, or any custom theme:
  - `POST /waiter24/cart/add` — body `{"product_id": "123", "qty": 2}` →
    `{"success": true}`. `product_id` may be a configurable's child (the
    variation picked in chat); the simple product is added directly.
  - `GET /waiter24/cart` — → `{"items": [{"name", "qty", "price"}]}`, read-only,
    feeds the AI's cart-aware upsell.
  Both return 404 while **Enable Chat Widget** is off. The export announces them
  via `site_config` (`platform_preset: magento2`, `ajax_add_url`,
  `cart_read_url`), so the tenant panel is prefilled automatically.

## Endpoint URLs

**General → Import Endpoint URL** and **General → Widget Script URL** have working
defaults in `etc/config.xml`. They can be changed only at the default config scope.

## Limitations

- Configurable children added through the bridge appear in the cart as their
  simple product (name/SKU of the child), not as "parent + selected options" —
  functionally identical at checkout, just rendered differently.
- The header mini-cart refresh relies on the widget's after-add snippet
  (customer-data reload on Luma, `reload-customer-section-data` event on Hyvä);
  custom themes may need their own snippet in Site Integration → DOM selectors → After-add JavaScript.
