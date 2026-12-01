# Catalogs & Catalog Prices

A **catalog** in Shopify is how one store sells the same product at a different price to a different audience - a region, a country, or a B2B company location. Shopify stores this as a *catalog* attached to one or more *markets*, with a *price list* behind it.

Shopify Pro lets you build and maintain those catalogs from UnoPim, manage which products belong to each catalog, configure **B2B Quantity Rules (MOQ, Increments, Maximum Limits)** and **Volume Pricing Breaks**, and push or import prices seamlessly.

> [!IMPORTANT]
> Catalogs and catalog prices work with both **Manual** (custom app) and **SaaS** Shopify credentials.

---

## Where catalogs live

Catalogs belong to a credential, because a catalog belongs to one store.

Go to **Shopify → Credentials**, edit the credential for the store you want, and open the **Catalogs** tab.

![Catalogs tab on a Shopify credential](./images/pro-catalogs-list.png)

The grid shows the title, status, kind, currency, markets, pricing strategy, and whether the catalog has been synced to Shopify yet.

---

## Creating & editing a catalog

Click **Create Catalog**, enter a **Title**, and choose the **Catalog Kind** (`Region` or `B2B`). Newly created catalogs default to **Active** status with **Automatically include new products** enabled, and open straight into the catalog edit screen.

![Create Catalog modal with Title and Catalog Kind](./images/pro-catalog-create-modal.png)

The top bar includes **Back** and **Refresh Markets** (to pull the latest markets from Shopify live), along with **General** and **History** tabs to review audit changes.

![The catalog edit form, General, Pricing, and Markets](./images/pro-catalog-create-form.png)

### General

| Field | What to enter |
|---|---|
| **Store** | Read-only - the shop URL of the credential you are on. |
| **Title** | The catalog name, as it will appear in Shopify. Must be unique for the store. |
| **Status** | `Active`, `Draft` or `Archived`. Only an Active catalog prices products for buyers. |

### Markets

![Market settings on the catalog form](./images/pro-catalog-markets.png)

| Field | What to enter |
|---|---|
| **Catalog Kind** | `Region` prices a country or area. `B2B` prices a company location, unlocks B2B quantity rules & volume pricing, and limits the market list to B2B markets. |
| **Markets** | The markets this catalog prices for, read live from your store. One catalog can serve several markets. |
| **Automatically include new products** | When on, products added to the store later are included in this catalog automatically unless explicitly excluded. |

> [!NOTE]
> Once a catalog is set to **B2B** or synced to Shopify, **Catalog Kind** is locked and cannot be switched, because Shopify region catalogs and B2B company-location catalogs are distinct types.

### Pricing

![Pricing settings on the catalog form](./images/pro-catalog-pricing.png)

| Field | What to enter |
|---|---|
| **Set prices in** | The currency this catalog's price list is denominated in. Shopify requires one on every price list. |
| **Adjustment Type** | `Decrease` or `Increase`. |
| **Adjustment Percentage (%)** | How much, as a percentage of the product's base Shopify price (`0`–`100%` for Decrease, `0`–`1000%` for Increase). |
| **Include compare-at price** | When on, the same percentage adjustment is applied to the compare-at price too, and the **Compare-At Price** column appears in the Products grid below. Turn it off to omit compare-at prices. |

Click **Save Catalog** in the top bar to save catalog settings. Product-level inclusions, exclusions, quantity rules, and volume pricing breaks in the **Products** section below are saved directly as you apply them.

---

## Managing catalog products

Below the Pricing card, the **Products** datagrid lets you control which products belong to the catalog, preview calculated prices in the catalog's currency, expand configurable product variants, and configure B2B rules.

![Catalog Products datagrid with Included, Excluded, All tabs and B2B rules](./images/pro-catalog-products-grid.png)

### Inclusion & exclusion tabs

The Products grid is split into three tabs:

| Tab | What it shows |
|---|---|
| **Included** | Products that will be published to and priced in this catalog. |
| **Excluded** | Products explicitly excluded from this catalog (or newly added products when **Automatically include new products** is turned off). |
| **All** | Every root product in UnoPim, allowing bulk inclusion or exclusion from one view. |

- **Single & mass actions:** Use the row or mass-action menu (`Include` / `Exclude`, including **Select All**) to move products between **Included** and **Excluded**.
- **Configurable variants:** Including or excluding a configurable product automatically applies to the parent product and all of its child variants.
- **Variants accordion & search:** Configurable products display a clickable variant count (for example `3 variants`) to expand child variants inline with their individual prices and rules. Quick search matches both parent SKUs and child variant SKUs.

![Expanded variant accordion showing child variants and individual rules](./images/pro-catalog-variant-accordion.png)
- **Automatic cleanup on Shopify:** On the next **Shopify Product** export, excluded products are automatically unpublished from the catalog's Shopify publication, and any catalog-specific fixed prices or volume breaks for those SKUs are removed from Shopify.

---

## B2B Quantity Rules & Volume Pricing

When **Catalog Kind** is set to **B2B**, the Products grid displays a **Rules** column where you can configure **Minimum Order Quantity (MOQ)**, **Quantity Increments**, **Maximum Order Limits**, and tiered **Volume Pricing Breaks** per product or per variant.

Each row's button reflects its current rule state:

| Button state | What it means |
|---|---|
| **Volume Rules** | No custom B2B rules or volume breaks are set yet. Click to configure them. |
| **● Applied** | Rules are configured. Click to open a quick summary popover showing Increment, Minimum, Maximum, and volume price tiers, with an **Edit** button. |
| **● Mixed** | On configurable products where child variants have different rules. Clicking prompts you to **Override** all child variants together, or you can expand the variants accordion to edit each variant individually. |

![Rules Applied popover showing Quantity Rules and Volume Pricing summary](./images/pro-catalog-rules-popover.png)

### Editing Quantity Rules and Volume Pricing

Click **Volume Rules** (or **Edit** inside the **Applied** popover) to open the configuration modal for a product or variant.

![Edit quantity rules and volume pricing modal](./images/pro-catalog-volume-pricing-modal.png)

#### Quantity Rules

| Field | Description |
|---|---|
| **Increment** | Quantity step buyers must order in (minimum `1`, default `1`). For example, an increment of `10` means buyers order `10, 20, 30...`. |
| **Minimum** | Minimum Order Quantity (MOQ) required per order (minimum `1`, default `1`). Must be a multiple of **Increment**. |
| **Maximum** | Optional upper limit per order. When filled, it must be greater than or equal to **Minimum** and a multiple of **Increment**. |

#### Volume Pricing

Click **+ Set volume pricing** to define quantity-based price tiers in the catalog's currency:

1. The first row displays the **Minimum** quantity (synced automatically from the **Minimum** rule above) paired with the catalog **Price** (base unit price at MOQ).
2. Add one or more discount tiers (**Break 1**, **Break 2**, ...) using **Add break**, entering a **Min Qty** and **Price** for each tier.
3. Use the delete icon beside any break to remove a single tier, or **Delete break** / **Delete all** to clear volume pricing while keeping quantity rules intact.

#### Validation rules

To keep Shopify B2B price lists valid, the modal and backend enforce these rules:

- **Increment** and **Minimum** must be at least `1`, and **Minimum** must be a multiple of **Increment**.
- **Maximum** (if provided) must be `>= Minimum` and a multiple of **Increment**.
- **Break 1 quantity** must be strictly greater than **Minimum (MOQ)**, and **Break 1 price** must be lower than the catalog base **Price**.
- Each subsequent break must have a strictly higher quantity and a strictly lower price than the previous break.
- Every break quantity must be a multiple of **Increment** and cannot exceed **Maximum** (when a maximum is set).

> [!NOTE]
> When editing a **configurable** parent product, rules and volume pricing apply across all child variants. You can customize any individual variant afterward by expanding the variants accordion in the grid.

### Mass Updating Quantity Rules

For B2B catalogs, you can set **Increment**, **Minimum**, and **Maximum** rules across many products at once:

1. Select products in the **Products** grid (or use **Select All**).
2. Open **Select Action** and choose **Update Quantity Rules**.
3. Enter **Increment**, **Minimum**, and optional **Maximum**, then click **Apply**.

![Mass update quantity rules modal](./images/pro-catalog-mass-quantity-rules.png)

The same multiple/limit validation applies, and rules propagate to all child variants of any selected configurable products.

---

## Percentage adjustment vs fixed & volume prices

- **Percentage adjustment** - Shopify calculates the catalog price from the product's base store price plus or minus your configured percentage.
- **Per-product fixed & volume prices** - Whenever you configure a catalog base price and volume pricing breaks on a product (or import fixed prices from Shopify), those fixed prices and breaks are pushed to the catalog's Shopify price list and override the percentage calculation for that variant.

> [!WARNING]
> With fixed catalog prices, Shopify stores prices on the **variant**, not the configurable parent. Make sure variants carry valid prices in the catalog's currency; variants missing a price in that currency are skipped and logged during export.

---

## Sending catalogs to Shopify

Catalogs reach Shopify through an export job of type **Shopify Catalogs**.

1. Go to **Data Transfer → Exports → Create Export**.
2. Enter a **Code** (for example `shopify-catalog-export`) and set **Type** to `Shopify Catalogs`.
3. Pick the **Shopify credentials** for the store whose catalogs you want to publish.
4. Click **Save Export**, then **Export Now**.

The job creates or updates the catalog, its publication and its price list in Shopify, attaches the chosen markets, syncs `Include compare-at price` and `Automatically include new products` settings, and marks the catalog as **Synced** in the grid.

If Shopify refuses something, the reason is written back onto the catalog and shown in a red strip at the bottom of the edit form.

---

## Sending catalog prices, rules & exclusions

Catalog **prices**, **B2B quantity rules**, **volume pricing breaks**, and **excluded-product unpublishing** are synced automatically during the **Shopify Product** export when **Export with Catalog Pricing** is enabled in the export's **Output** settings (enabled by default).

Run your **Shopify Product** export for the same credential. After core products finish syncing, Pro runs follow-up phases to:

- Unpublish excluded SKUs from each catalog's Shopify publication and delete their fixed prices/breaks from the catalog price list.
- Push fixed prices, B2B quantity rules (`minimum`, `increment`, `maximum`), and volume price breaks (`quantityPriceBreaks`) to Shopify.
- Clean up removed volume breaks when breaks are deleted from a product in UnoPim.

The job log reports any skipped SKUs or Shopify validation errors:

```
Catalog india-market skipped SKU sku-003-green-l: it has no price in INR.
Catalog b2b-us skipped quantity rules for SKU sku-004: minimum 5 must be a multiple of increment 2.
Shopify rejected the prices for catalog india-market: <reason from Shopify>
```

> [!TIP]
> To run a faster product sync that updates core product data without touching Shopify catalog prices, B2B rules, or catalog publications, toggle **Export with Catalog Pricing** off in the export profile's **Output** panel.

---

## Importing catalogs from Shopify

If the catalogs already exist in Shopify, you can pull them into UnoPim instead of re-entering them.

1. Go to **Data Transfer → Imports → Create Import**.
2. Set **Type** to `Shopify Catalogs` and pick the **Shopify credentials**.
3. Save and run the import.

Each Shopify catalog lands in the **Catalogs** tab of that credential, already marked as synced.

---

## Importing catalog prices & B2B rules

The **Shopify Catalog Prices** import type pulls fixed prices, **B2B quantity rules** (`minimum`, `increment`, `maximum`), and **volume pricing breaks** from Shopify's catalog price lists and writes them back onto your UnoPim products.

| Field | What to do |
|---|---|
| **Shopify credentials** | The store to read from. Channel and locale are resolved automatically from the credential's store locale mapping. |
| **On Existing Price** | `Keep the UnoPim price` leaves existing values and breaks unchanged. `Overwrite with the Shopify price` replaces them with Shopify's values. |

The import uses the price attribute configured on the catalog or the **import mapping** - without one, price-attribute writes are skipped and logged:

```
Catalog price import was skipped: the import mapping has no price attribute.
```

A SKU that does not exist in UnoPim is skipped and named in the log too.

---

## Troubleshooting

| What you see | What it means |
|---|---|
| `Shopify returned no usable response while pricing catalog :name.` | Run the catalog export first and confirm that its price list was created successfully. |
| `Catalog :name has no market, so Shopify has nothing to price for.` | Pick at least one market on the catalog. |
| `Catalog :name has no currency, and Shopify requires one on every price list.` | Set **Set prices in**. |
| `Catalog :name uses a percentage adjustment but has no adjustment type.` | Choose `Decrease` or `Increase`. |
| `This store already has a catalog with that title.` | Titles are unique per store - rename it. |
| `Catalog kind cannot be changed once established as B2B.` | B2B and synced catalogs cannot switch kind after creation/sync. Create a new catalog instead. |
| `minimum :minimum must be a multiple of increment :increment` | Adjust MOQ so `minimum % increment === 0` (for example MOQ `10` with Increment `5`). |
| `it has no price in <currency>` | The variant carries no value for the catalog's currency. Fill it on the variant. |
