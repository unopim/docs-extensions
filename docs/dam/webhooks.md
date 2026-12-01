# Asset Webhooks

DAM adds two events to UnoPim's **Webhooks** module:

| Event | Fires when |
|---|---|
| **Asset Created** (`asset.created`) | An asset is uploaded (admin or API) or created by an [asset import](./asset-import.md) |
| **Asset Updated** (`asset.updated`) | The asset's file name, path, type, MIME type, extension or size changes |

Tags, comments and properties do not trigger `asset.updated`.

> [!IMPORTANT]
> Deliveries are queued on the **`webhooks`** queue. Run a worker that listens on it: `php artisan queue:work --queue=webhooks,default`.

## Set Up

1. Go to **Configuration → Webhooks** and create or edit a webhook.
2. Enter the **URL**, and under **Events** pick **Asset Created** and/or **Asset Updated**.
3. Optionally add a **Signing Secret** and **Custom Headers**, switch **Active** on, and **Save**.

![Edit Webhook form with Asset Created and Asset Updated selected under Events](./assets/webhooks/webhook-asset-events.png)

## Payload

```json
{
    "event": "asset.created",
    "timestamp": "2026-11-30 10:42:17",
    "data": [
        {
            "id": 412,
            "file_name": "summer-sale.jpg",
            "path": "assets/Root/Marketing/Banners/summer-sale.jpg",
            "file_type": "image",
            "mime_type": "image/jpeg",
            "extension": "jpg",
            "file_size": 284113,
            "preview_url": "https://pim.example.com/admin/dam/file/preview?path=...",
            "directories": [{ "id": 7, "name": "Banners" }],
            "tags": ["summer", "sale"],
            "created_at": "2026-11-30T10:42:16+00:00",
            "updated_at": "2026-11-30T10:42:16+00:00"
        }
    ]
}
```

Headers: `X-Unopim-Event`, `X-Unopim-Webhook-Id`, your custom headers, and, when a secret is set, `X-Unopim-Signature: sha256=<HMAC-SHA256 of the raw body>`.

An asset import sends **one request per batch** listing all its assets, logged with the SKU `bulk (N assets)`.

## Logs and Retries

Every delivery is recorded under **Configuration → Webhooks → Logs**. Click the eye icon to see the payload and response.

![Webhook Log Details modal showing the sent JSON payload](./assets/webhooks/webhook-log-details.png)

A failed delivery (non-2xx or unreachable) is retried **3 times**, 30 seconds apart, then moved to `failed_jobs`. Each subscribed webhook retries separately. With `QUEUE_CONNECTION=sync` failures are only logged.

> [!TIP]
> With DAM installed, the core **Product** webhooks send asset attribute values as paths (`assets/Root/...`) instead of IDs.
