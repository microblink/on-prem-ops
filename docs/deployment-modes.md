# Deployment modes

`DOCVER_WORKFLOW` selects whether the container loads the verification models and which endpoints are enabled.

| Mode                      | `DOCVER_WORKFLOW`            | Enabled endpoints                                                                              | Verification models |
| ------------------------- | ---------------------------- | ---------------------------------------------------------------------------------------------- | ------------------- |
| Extraction + Verification | `ExtractAndVerify` (default) | `/api/v3/verify`, `/api/v3/verify-generic-image`, `/api/v3/extract`, `/api/v3/extract-barcode` | Loaded              |
| Extraction                | `Extract`                    | `/api/v3/extract`, `/api/v3/extract-barcode`                                                   | Not loaded          |

Any other value stops the container at startup.

Set the mode in `.env` for [Docker Compose](docker-compose.md) or under `blinkIdVerify.env` for [Helm](kubernetes.md#configure-the-release):

```dotenv
DOCVER_WORKFLOW=ExtractAndVerify
```

Use `ExtractAndVerify` for document or generic image verification, and `Extract` when you only need extraction. `ExtractAndVerify` needs more memory, because the container loads the verification models; see [Estimating capacity](scaling.md#estimating-capacity).

## Extraction + Verification

`ExtractAndVerify` loads the verification models and enables every endpoint in the table. See [API integration](api-integration.md) for each request.

## Extraction

`Extract` runs [document](api-integration.md#document-extraction) and [barcode](api-integration.md#barcode-extraction) extraction without loading the verification models. The models stay in the image, but the container doesn't load them, and the container skips the startup memory check that `ExtractAndVerify` makes for them. `POST /api/v3/verify` and `POST /api/v3/verify-generic-image` return HTTP `400` because they are disabled in this mode.

```dotenv
DOCVER_WORKFLOW=Extract
```

## Mode and license

The mode and the license do different jobs:

-   `DOCVER_WORKFLOW` decides whether the verification models are loaded and which endpoints are enabled.
-   The [license](licensing.md#license-behavior) decides which operations the API may perform. An enabled endpoint still returns HTTP `403` when the license doesn't include its operation.

Configure both to match what the deployment should do. The variable is also listed under [Workflow and capacity](environment-variables.md#workflow-and-capacity).
