# Exporting Assets

The **Assets** export type writes the asset library to CSV, XLS or XLSX, optionally with the files in a ZIP. To export products or categories with their assets, see [Exporting Assets with Products & Categories](./export-assets.md).

## Create the Export

1. Go to **Data Transfer → Exports → Create Export** and set **Type** to **Assets**.
2. Choose a **File Format** and, optionally, filter by **File Type**, **Directories** (includes sub-folders) and **Tags**.
3. Turn **With Media** on to get a ZIP with the files as well.
4. **Save**, then **Export Now**, and download the file when it completes.

![Edit Export form with Type Assets, the Asset Filters card and With Media on](./assets/asset-export/export-asset-filters.png)

![Job Tracker page for a completed Assets export with the Download Exported Files button](./assets/asset-export/export-completed.png)

Only assets in folders the user's role can view are exported.

## Output

Columns: `path`, `directory`, `file_name`, `tags`, `properties` (JSON), `file_type`, `file_size`, `mime_type`, `extension`, the same columns the [asset import](./asset-import.md) reads.

With **With Media**, the ZIP holds the data file at the root and each file at its `path` (`assets/Root/...`). Import that ZIP on another instance to recreate the library.
