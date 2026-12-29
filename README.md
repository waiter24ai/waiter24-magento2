# waiter24 for Magento 2: AI waiter chat for restaurants

[waiter24.ai](https://waiter24.ai) answers guests' menu questions and takes orders. This module (`Waiter24_Export`) connects it to Magento 2: it sends your product catalog to your waiter24 account and shows the chat on your storefront, where guests can add dishes to the Magento cart.

## Features

- **Export Now**: a button in the admin that sends the catalog on demand.
- **Automatic Sync**: a daily export by cron. While it is on, product and stock changes are also sent within minutes.
- **Catalog mapping**: categories and subcategories, configurable products as variations, special prices and stock.
- **Only products guests can reach**: disabled and "Not Visible Individually" products are skipped.
- **Real cart**: the chat adds products to the visitor's own Magento cart. It works with Luma, Hyvä and custom themes.
- **Multi-store**: each store view can use its own waiter24 account.
- **Demo Mode**: preview the chat on a live store before guests see it.

## Requirements

- Magento Open Source or Adobe Commerce 2.4.x
- PHP 8.1 or newer
- Magento cron running
- Outbound HTTPS access from your server to `https://waiter24.ai`
- A [waiter24](https://waiter24.ai) account

## Installation

### Composer

The module is not on Packagist, so add this repository first. From the Magento root:

```bash
composer config repositories.waiter24 vcs https://github.com/waiter24ai/waiter24-magento2.git
composer require waiter24/module-export:dev-main
bin/magento module:enable Waiter24_Export
bin/magento setup:upgrade
bin/magento cache:flush
```

### Manual

1. Copy the contents of this repository to `app/code/Waiter24/Export`, so that `registration.php` is directly in that folder.
2. From the Magento root, run:

```bash
bin/magento module:enable Waiter24_Export
bin/magento setup:upgrade
bin/magento cache:flush
```

In production mode, also run these after either method:

```bash
bin/magento setup:di:compile
bin/magento setup:static-content:deploy -f
```

## Configuration

Open **Stores → Configuration → Waiter24 → Menu Export & Chat Widget**.

| Setting | What it does |
|---|---|
| **General → Import Token** | Secret token. Authorizes the catalog export. |
| **General → Widget Key** | Public key. Loads the chat on your storefront. |
| **Export → Automatic Sync** | Turns on the daily export. Off by default. |
| **Export → Simple Stock Mode** | Exports every product as available. On by default. |
| **Chat Widget → Enable Chat Widget** | Shows the chat on your storefront. Off by default. |
| **Chat Widget → Demo Mode** | Shows the chat only on links with `?waiter24_demo=1`. |

Both keys are in your waiter24 dashboard under **Site Integration**. The Import Token is in its **Menu auto-import** section.

First run:

1. Paste both keys and save.
2. Click **Export Now**. Nothing is exported before this.
3. Set **Enable Chat Widget** to Yes. To preview it privately first, set **Demo Mode** to Yes too.
4. Set **Automatic Sync** to Yes once the menu looks right.

For several stores, set a different Import Token and Widget Key per store view. Technical details are in [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md).

## Support

Visit [waiter24.ai](https://waiter24.ai).

## License

Proprietary. You may install and use the module to connect your own store to waiter24. See [LICENSE](LICENSE).

## Other integrations

- [waiter24 for WooCommerce](https://github.com/waiter24ai/waiter24-woocommerce)
- [waiter24 for Shopware 6](https://github.com/waiter24ai/waiter24-shopware)
- [waiter24 for Shopify](https://github.com/waiter24ai/waiter24-shopify)

## About

[waiter24.ai](https://waiter24.ai) is an AI waiter for restaurants and food delivery: it answers menu questions and takes orders on the website, in messengers and through QR menus.

Built by [IT Worker](https://itworker.info), a web studio for [Magento and Hyvä](https://itworker.info/services/magento-development/), [Laravel and CRM](https://itworker.info/services/crm-development/), [AI agents](https://itworker.info/services/ai-agents/) and [WordPress](https://itworker.info/services/wordpress-woocommerce-development/). See the [waiter24 case study](https://itworker.info/work/waiter24/).
