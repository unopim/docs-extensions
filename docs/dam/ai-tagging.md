# AI Tagging

DAM suggests tags for **images** using a UnoPim **Magic AI** platform. Tags are added in the background and never replace existing ones.

## Set Up

1. Add a platform with an image-capable model under **Settings → Magic AI → Platforms**.
2. In **DAM → Configuration → AI Tagging**, turn on **Auto-tag assets with AI** and choose the **Platform**, **Model**, **Max tags** and **Rate limit**. See [Configuration](./configuration.md#ai-tagging).
3. Run a queue worker.

![DAM Configuration AI Tagging card](./assets/ai-tagging/config-ai-tagging.png)

AI tagging works only while it is enabled. The buttons below appear only for roles with both **Asset → Update** and **Tags → Create**.

## Ways to Tag

| Where | Tags |
|---|---|
| Upload | New images, automatically |
| Asset edit page → **Generate AI Tags** | One image; new tags appear without a refresh |
| Assets grid → **Select Action → Generate AI Tags**, or the Explorer toolbar | The selected images |
| [Asset import](./asset-import.md) → **Auto-tag imported images** | The imported images |
| API → [`POST /tags/ai`](./tag.md#post-generate-ai-tags) | Up to 1,000 assets per call |

![Asset edit page with the Generate AI Tags button](./assets/ai-tagging/generate-ai-tags-button.png)

![Assets grid with the Select Action menu showing Generate AI Tags](./assets/ai-tagging/mass-action-generate-ai-tags.png)

When more than one image is queued, the run appears in **Data Transfer → Job Tracker** as a single **DAM Asset** job.

![Job Tracker listing DAM Asset jobs](./assets/ai-tagging/job-tracker-dam-asset.png)

## Notes

- Selected assets that are not images are skipped.
- Images larger than `DAM_AI_TAGGING_MAX_FILE_SIZE` (10 MB by default) are skipped.
- If the AI call fails, the asset is left unchanged and the error goes to `storage/logs/laravel.log`.
- To check progress through the API, poll [`GET /assets/{id}/tags`](./assets.md#get-asset-tags) until `ai_tagging_pending` is `false`.
