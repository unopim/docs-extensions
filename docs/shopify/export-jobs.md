# Creating an Export Job

Once your products are ready in UnoPim and your mappings are configured, you can export everything to Shopify by creating an export job.

Go to **Data Transfer → Exports → Create Export**.

![Create Export Profile Button](./images/Export-job.png)

![Export Job Form](./images/create-export.png)

There are four types of export jobs available:

- **Shopify Category** - exports UnoPim categories to Shopify as Collections
- **Shopify Product** - exports simple or configurable products to Shopify
- **Shopify Metafields Definition** - exports your metafield definitions to Shopify
- **Shopify Metaobjects** - exports metaobject definitions and entries (see [Metaobjects](./metaobjects#exporting-importing-metaobjects))

Jobs run on the queue, so a queue worker (`php artisan queue:work`) must be running.

---

## Export Categories

Exporting categories first is a good idea - it means your products can be assigned to the right collections as soon as they land in Shopify.

1. Click **Create Export**.

![Export Job Form](./images/create-export.png)


2. Enter a unique **Code** to identify this job (e.g., `shopify-category-export`), set the **Type** to `Shopify Category` & select your **shopify credentials**.

![Category Export Form](./images/shopify-category-fields.png)


3. Click **Save Export**.

![Export Now Button](./images/save-export.png)

4. Click **Export Now** to start the export immediately.

![Export Now Button](./images/export-now.png)

![Export Progress](./images/export-successfully.png)

Your UnoPim categories will appear as **Collections** in your Shopify store once the job completes.

---

## Export Products

This job handles both simple products and configurable products with variants.

1. Click **Create Export**.

![Export Job Form](./images/create-export.png)


2. Enter a unique **Code** (e.g., `shopify-product-export`) &  set the **Type** to `Shopify Product`..

![Product Export Form](./images/export-product-fields.png)

4. In the **Filters** panel, configure the following:

| Filter | What to do |
|---|---|
| **Shopify Credential** | Select which store to export to |
| **Channel** | Select the channel your products belong to |
| **Currency** | Choose the currency for the exported product prices |
| **Identifiers** *(optional)* | Enter one or more SKUs to export only those products |
| **Status** *(optional)* | Export only enabled products, only disabled products, or all |

Other filters on this form (locales, attributes, families, categories, completeness, dates, attribute conditions, media and associations, schedule) are covered in [Advanced Export Filters](./advanced-export-filters) and [Scheduled Exports](./scheduled-exports).

5. Click **Save Export**.

![Save Export Button](./images/save-export.png)

6. Click **Export Now** to start the export immediately.

![Export Now Button](./images/export-now-products.png)

![Export Progress](./images/export-pro-complete.png)

The export will begin immediately. You can watch the progress in real time - once it's done, the status will update to **Completed** and you'll see a count of how many products were successfully exported.

Click **Download Log** to get a detailed report of everything that was exported, skipped, or flagged.

> **Note:** Product inventory is only added to Shopify on the **first export**. Re-running the job later will update product details but will not override the inventory quantity in Shopify.

---

## Export Metafield Definitions

If you've set up metafield definitions in UnoPim and want to push them to Shopify:

1. Click **Create Export Profile**.

![Export Job Form](./images/create-export.png)


2. Enter a unique **Code** (e.g., `shopify-metafields-export`), set the **Type** to `Shopify Metafields Definition` & Select your **Shopify Credential**.

![Metafield Export Form](./images/export-meta-fields.png)

3. Click **Save**.

![Export Now Button](./images/save-meta-export.png)

4. Click **Export Now** to start the export immediately.

![Export Now Button](./images/export-now-meta.png)

![Export Progress](./images/export-completed.png)

---

## Viewing Exported Products in Shopify

Once the export job completes, log in to your **Shopify admin panel** and go to **Products**. You'll find all the exported products there, complete with their details, images, prices, and descriptions - exactly as they were set up in UnoPim.

![Shopify Products Page](./images/shopify-product.png)

You can edit or update any product directly in Shopify if needed.

If you exported products with **multi-language content**, switch to the relevant locale in Shopify to verify that the translated values came through correctly.