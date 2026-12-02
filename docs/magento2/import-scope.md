# Import Scope

The **Import Scope** tab lets you limit which Magento attribute sets, attributes, and product attribute values UnoPim imports from a store. Open it from **Magento2 > Credentials**, click a credential, and choose **Import Scope**.

![Import Scope tab](./assets/mapping/import-scope.png)

By default, every field is empty and UnoPim imports the entire Magento catalog. Pick entries only when you want to bring in a subset of families or attributes.

## Rules Shown on the Tab

- **Leave empty to import everything**: an empty list places no restriction on that section.
- **Core fields always import**: product values always include the identifier field (`sku`), attributes mapped on the [Attributes](./attribute-mapping) tab (and their UnoPim targets), `name`, `price`, `status`, and `type_id`. During attribute import, a mapped attribute is kept only if it has options.
- **Narrowing never deletes existing data**: removing a family or attribute from the scope stops future imports from updating or adding it, without deleting anything already saved in UnoPim.

A summary line at the top shows how many families and distinct attributes currently restrict the import, for example `Import limited to 2 family(ies) and 10 attribute(s)`.

## Scope Sections

### 1. Families

**Families** lists the Magento attribute sets from your connected store.

- Only the selected Magento attribute sets (and products belonging to them) are imported.
- Leave it empty to allow products and families from all Magento attribute sets.

> [!NOTE]
> When you select **Families** without picking any **Product attributes**, product imports automatically narrow imported attribute values to the attributes belonging to those selected Magento attribute sets.

### 2. Attributes

**Attributes** lists Magento attributes that carry options (`select`, `multiselect`, `swatch`, and `yes/no`).

- Only the selected option attributes are created or updated when you run the [Magento Attribute](./import-attribute) import job.
- Mapped option attributes from the [Attributes](./attribute-mapping) tab are also kept during attribute import.
- Leave it empty to import all eligible attributes (or all attributes of the selected families if **Families** is set).

### 3. Product attributes

**Product attributes** lists Magento attributes (both user-defined and system attributes, excluding internal flags and media/category fields handled elsewhere) whose values can be stored on products.

- Only the values of the selected attributes are written to UnoPim products during [Magento Simple Product](./import-product) and **Magento Model Product** imports.
- Core fields (`sku`, `name`, `price`, `status`, `type_id`), mapped attributes, and configurable variation axis attributes are always included so products and variants remain valid.
- Leave it empty to import every attribute value (or every attribute value belonging to the selected **Families**).

## How Import Scope Affects Import Jobs

| Import Job | Effect of Import Scope |
|---|---|
| **Magento Attribute** | Imports only attributes matching **Attributes** (plus mapped option attributes). |
| **Magento Attribute Set** | Imports only attribute sets selected in **Families**. |
| **Magento Attribute Group** | Imports groups only for attribute sets selected in **Families**. |
| **Magento Product Attribute Mapping** | Maps attributes only for sets in **Families** and attributes allowed by **Attributes**. |
| **Magento Simple Product** | Imports only products belonging to **Families**, and saves values only for **Product attributes** (plus always-included fields). |
| **Magento Model Product** | Imports only configurable parents belonging to **Families**, and saves values for **Product attributes** (plus always-included fields and variation axes). |

## Cached Lists & Permissions

- The dropdowns cache Magento attribute sets and attributes for faster loading. If a new attribute set or attribute was just added in Magento and does not appear yet, retry or reload the list after cache expiry.
- Access to the **Import Scope** tab follows the **Attribute Mapping** view and edit permissions under **Settings > Roles** (or Credential **Edit** permission). Without edit permission, the tab opens in read-only mode.
