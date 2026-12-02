# Installation

The UnoPim Shopify Connector ships as a single ZIP package. After you buy it from the [Webkul Store](https://store.webkul.com/unopim-shopify-connector.html), download the ZIP from your store account and follow the steps below.

---

## Install the connector

**Step 1 - Add the package files**

Unzip the package, rename the extracted folder to `Shopify`, and move it into your UnoPim project:

```
packages/Webkul/Shopify
```

**Step 2 - Update Composer autoload**

Open the root `composer.json` and add the following line under the `autoload > psr-4` section:

```json
"Webkul\\Shopify\\": "packages/Webkul/Shopify/src"
```

**Step 3 - Register the service provider**

Open the `bootstrap/providers.php` file and add the provider to the returned array:

```php
use Webkul\Shopify\Providers\ShopifyServiceProvider;

return [
    // ...existing providers...
    ShopifyServiceProvider::class,
];
```

> [!NOTE]
> This registers `ShopifyServiceProvider` in Laravel so the connector can bootstrap its services, routes, and package configuration during application startup.

**Step 4 - Run the setup commands**

Run the following commands in order:

```bash
composer dump-autoload
php artisan shopify-package:install
php artisan optimize:clear
```

| Command | Purpose |
|---|---|
| `composer dump-autoload` | Regenerates Composer's autoloader mapping to include the newly added namespace. |
| `php artisan shopify-package:install` | Runs the migrations, seeds the default export settings, publishes the assets, and creates a `shopify_taxonomy` attribute if it does not exist. |
| `php artisan optimize:clear` | Clears all cached files (bootstrap, configuration, routes, and views) to load the new changes. |

---

## Start the Queue Worker

Exports, imports, real-time pushes and the polling of Shopify bulk operations run on the Laravel queue. Keep a worker running:

```bash
php artisan queue:work
```

In production use Supervisor, systemd, or Horizon. After updating the connector, run `php artisan queue:restart` so running workers load the new code.

---

## Enable the Server Scheduler

This step is only needed for [Scheduled Exports](./pro-scheduled-exports). Add one entry to your server's crontab:

```bash
* * * * * cd /path-to-your-unopim && php artisan schedule:run >> /dev/null 2>&1
```

The connector registers its `shopify:exports:dispatch-scheduled` command to run every minute, which is what picks up a due schedule and queues the export. Without this cron entry the schedule is saved but never fires.

You can confirm the command is registered:

```bash
php artisan schedule:list
```

---

## Give Your Role Permission

Open **Settings → Roles**, edit the role, and tick the catalog permissions you want it to have:

- **Create Catalog** - add a catalog to a Shopify credential.
- **Edit Catalog** - open and update an existing catalog.
- **Delete Catalog** - remove a catalog.

These sit directly under the connector's **Catalogs** permission, which is what opens the tab in the first place. Without them the tab stays read-only or hidden.

---

## Verify the Installation

Log in to the UnoPim admin panel and check these things:

1. **Shopify menu appears.** A **Shopify icon** shows in the left sidebar.

   ![Shopify icon in UnoPim sidebar](./images/verify-installation.png)

2. **Catalogs tab appears.** Open **Shopify → Credentials** and edit a credential - a **Catalogs** tab sits beside the credential form, with a **Create Catalog** button.

3. **Schedule fields are live.** Open **Data Transfer → Exports → Create Export** and pick a Shopify export type - the **Schedule** card shows **Cron Expression**, **Timezone** and **Schedule Type** beside the preset dropdown.

4. **All job types appear.** The export type dropdown lists **Shopify Catalogs**, and the import type dropdown lists **Shopify Catalogs** and **Shopify Catalog Prices**.

If any of these are missing, run `php artisan optimize:clear` again, confirm the provider is registered, and check that the package files are present in `packages/Webkul/Shopify/`.

---

## Console Commands

| Command | Purpose |
|---|---|
| `php artisan shopify-package:install` | Runs migrations, seeds settings, publishes assets and creates the `shopify_taxonomy` attribute. |
| `php artisan shopify-mapping:products {shopUrl} [--onlynew=true]` | Links products that already exist in Shopify to UnoPim products with the same SKU, so the next export updates them instead of creating duplicates. `shopUrl` must match the credential's Shopify URL exactly, e.g. `https://your-store.myshopify.com`. With `--onlynew=true`, existing links are kept and only unlinked products are added. |
| `php artisan shopify:bulk-operations:poll {operationId?}` | Checks pending Shopify bulk operations and finishes the product sync for completed ones. Normally run automatically by queued jobs; use it to recover a stuck export. |
