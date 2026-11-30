# Importing Assets

The **Assets** import type loads files into the asset library in bulk, with their folders, tags and properties. To link existing assets to products or categories, see [Importing Products & Categories with Assets](./import-assets.md).

You can upload:

- **A CSV / XLSX**, where each `path` is a public URL or a file on the server.
- **A ZIP with a CSV at its root**, where each `path` points to a file inside the ZIP.
- **A ZIP of media only**, where every file is imported and the ZIP's folders become DAM folders under **Destination directory**.

An [asset export](./asset-export.md) with **With Media** produces a ZIP you can import as-is.

## Data File

| Column | Notes |
|---|---|
| `path` | **Required.** A public `http(s)` URL, or a path under the import's images folder or ZIP |
| `directory` | **Required** for create/update. Folder tree such as `Root/Marketing`, created if missing. Separate several trees with commas. |
| `file_name` | Optional, defaults to the name in `path` |
| `tags` | Optional, comma-separated. Added to the asset's existing tags. |
| `properties` | Optional JSON list of `{name, type, language, value}` objects |

Export columns (`file_type`, `file_size`, `mime_type`, `extension`) are accepted and ignored.

## ZIP Bundles

ZIPs follow the [bundle size limits](./configuration.md#asset-bundle-imports-env-only), and blocked file types inside them are skipped. Sample ZIPs can be downloaded from the import form.

## Create the Import

1. Go to **Data Transfer → Imports → Create Import**, set **Type** to **Assets**, and upload the file.
2. Choose **Action**: **Create/Update** or **Delete**.
3. Set the **Asset Import Options**:
   - **When an asset already exists:** skip it, overwrite the file and metadata, or update metadata only.
   - **Destination directory:** where to put the files from a ZIP with no CSV.
   - **Auto-tag imported images:** run [AI tagging](./ai-tagging.md) on the imported images.
4. **Save**, then **Validate** and **Import Now**. A queue worker must be running.

![Create Import form with Type set to Assets, the sample CSV/ZIP links, Settings and Asset Import Options](./assets/asset-import/import-assets-type.png)

![Job Tracker page for a completed Assets import](./assets/asset-import/import-completed.png)

## Good to Know

- **Permissions:** the import runs as the admin who started it, so rows aimed at folders that admin's role cannot use are rejected.
- **Rows are all-or-nothing:** a failed row is rolled back completely and can simply be imported again.
- **Delete action:** rows are matched by `directory` + `file_name`, or by `path`. Assets still linked to products or categories are reported and kept.
- **Errors** such as a missing `path`, an unreachable URL, invalid `properties` JSON or a blocked file type are listed per row in the import's error report.
