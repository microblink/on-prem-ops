# API integration

The on-prem API accepts document and image uploads over HTTP on port `8080` and returns JSON. Use this guide to call its endpoints and handle their responses.

## Quick start

Start with the [quick start](README.md#quick-start): it downloads sample images and sends a first verification request. The examples in this guide reuse `sample-front.jpg` and `sample-back.jpg`.

## Endpoints

| Operation                  | Endpoint                            |
| -------------------------- | ----------------------------------- |
| Document verification      | `POST /api/v3/verify`               |
| Generic image verification | `POST /api/v3/verify-generic-image` |
| Document extraction        | `POST /api/v3/extract`              |
| Barcode extraction         | `POST /api/v3/extract-barcode`      |
| OpenAPI schema             | `GET /api/v3/schema.json`           |

Which endpoints work depends on the [deployment mode](deployment-modes.md) and on what the [license](licensing.md#license-behavior) allows.

`GET /api/v3/schema.json` is the authoritative request and response contract for the installed version. The limits below apply on top of what the schema can express.

Requests that start in a Verify SDK, including injection-attack settings and
results, are described in
[Verify SDK and API integration](verify-sdk-api-integration.md).

## Request format

V3 requests use `multipart/form-data`. Send images as file parts. Send request settings as one JSON object in a part named `configuration`, either inline or from a file:

```bash
-F 'configuration={"extraction":{"redactionSettings":{"globalMode":"FullResult"}}}'
-F "configuration=@config.json;type=application/json"
```

You can also send a `traceId` part (up to 256 characters). The response returns it as `runtime.traceId` so you can correlate requests.

Input limits:

| Limit                | Value                                                  |
| -------------------- | ------------------------------------------------------ |
| Image format         | JPEG or PNG                                            |
| Image file size      | 25 MiB per image                                       |
| Image dimensions     | At least 32 × 32 pixels, at most 60 megapixels decoded |
| Image aspect ratio   | At most 20:1                                           |
| `configuration` part | 1 MiB                                                  |
| Whole multipart body | 77 MiB                                                 |

These are technical limits only. For image quality guidance, see the [product documentation](https://docs.microblink.com/verify). How many requests a container admits at once is described under [Workflow and capacity](environment-variables.md#workflow-and-capacity), and its memory requirement under [Memory limits](environment-variables.md#memory-limits).

**Enum values in the schema are open.** The listed strings are the values the installed version knows. Clients should accept and preserve unknown strings that later versions return. Requests must still use a listed value.

## Document verification

`POST /api/v3/verify` extracts document data and runs the enabled verification checks.

```bash
curl -X POST http://localhost:8080/api/v3/verify \
  -F "imageFirstSide=@sample-front.jpg" \
  -F "imageSecondSide=@sample-back.jpg"
```

To choose a high-level policy, set `verification.useCase.verificationPolicy` to `HighConversion`, `Balanced`, or `HighAssurance`:

```bash
curl -X POST http://localhost:8080/api/v3/verify \
  -F 'configuration={"verification":{"useCase":{"verificationPolicy":"HighAssurance"}}}' \
  -F "imageFirstSide=@sample-front.jpg" \
  -F "imageSecondSide=@sample-back.jpg"
```

Supported image combinations:

-   `imageFirstSide`
-   `imageFirstSide` and `imageSecondSide`
-   `imageFirstSide`, `imageSecondSide`, and `imageBarcode`

Send `imageBarcode` and `sdkMetadata` only when a Microblink SDK such as BlinkID produces them.

The response contains the verdict, the failed checks, every check result, the image assessment, pipeline and runtime information, and the extraction result.

## Document extraction

`POST /api/v3/extract` extracts document data without verification.

```bash
curl -X POST http://localhost:8080/api/v3/extract \
  -F 'configuration={"extraction":{"redactionSettings":{"globalMode":"FullResult"}}}' \
  -F "imageFirstSide=@sample-front.jpg"
```

Supported image combinations:

-   `imageFirstSide`
-   `imageSecondSide`
-   `imageFirstSide` and `imageSecondSide`
-   `imageFirstSide`, `imageSecondSide`, and `imageBarcode`

As with verification, send `imageBarcode` only when a Microblink SDK such as BlinkID produces it. For a barcode on its own, use [`/api/v3/extract-barcode`](#barcode-extraction).

The response contains:

-   `imageAssessment`: image capture and quality.
-   `extraction`: document classification, extracted fields, per-side results, and requested images.
-   `runtime`: runtime information for the request.
-   `configurationUsed`: the explicit and default settings used for extraction.

## Barcode extraction

`POST /api/v3/extract-barcode` scans and parses one barcode image, without document extraction or verification.

```bash
curl -X POST http://localhost:8080/api/v3/extract-barcode \
  -F 'configuration={"extraction":{"barcodeSettings":{"pdf417ScanningEnabled":true,"qrScanningEnabled":true}}}' \
  -F "image=@/path/to/barcode.jpg"
```

The endpoint accepts the `image`, `configuration`, and `traceId` parts. PDF417 and QR scanning are on by default, and at least one must stay enabled.

The response contains `extraction.processingStatus`, the parsed barcode in `extraction.result.barcode`, the applied settings in `configurationUsed.extraction.barcodeSettings`, and runtime information. To also get the barcode image back, set `configuration.extraction.barcodeSettings.barcodeImageReturnEnabled` to `true`.

## Generic image verification

`POST /api/v3/verify-generic-image` runs the generative AI check on one image, which doesn't have to be an identity document.

```bash
curl -X POST http://localhost:8080/api/v3/verify-generic-image \
  -F 'configuration={"verification":{"settings":{"generativeAiSensitivity":"Level5"}}}' \
  -F "image=@/path/to/image.jpg"
```

The endpoint accepts the `image`, `configuration`, and `traceId` parts. `verification.settings.generativeAiSensitivity` takes `Level1` to `Level10` or `Disabled`.

The response contains `verification.verdict` (`Accept`, `Reject`, or `Unverifiable`), the check result in `verification.checks.visualCheck`, `configurationUsed`, and `runtime`. The endpoint needs `ExtractAndVerify` mode and a license that includes it.

## Configuration

Send all V3 settings inside the multipart `configuration` JSON object. An unsupported or misspelled setting returns HTTP `400` with the path of the offending field. So does a setting sent as its own multipart part, such as `-F verification.useCase.verificationPolicy=HighAssurance`.

| Endpoint                       | Top-level `configuration` sections              |
| ------------------------------ | ----------------------------------------------- |
| `/api/v3/verify`               | `verification`, `extraction`, `imageAssessment` |
| `/api/v3/extract`              | `extraction`, `imageAssessment`                 |
| `/api/v3/extract-barcode`      | `extraction.barcodeSettings`                    |
| `/api/v3/verify-generic-image` | `verification.settings.generativeAiSensitivity` |

Omitted settings use their defaults. The response reports the settings it applied in `configurationUsed`.

Verification settings go under `verification.settings` and `verification.useCase`. The OpenAPI schema lists every setting each endpoint accepts. For what the settings do, see [configuring verification](https://docs.microblink.com/verify/configuration).

## Errors

### Validation errors

An invalid V3 request returns HTTP `400` with a structured body:

```json
{
    "message": "Invalid parameter in request.",
    "errors": [
        {
            "code": "InvalidParameter",
            "path": "verification.settings.screenPresenceSensitivity",
            "reason": "This parameter is invalid for the V3 multipart request schema."
        }
    ]
}
```

Use `path` to find the invalid field and `reason` for the diagnostic text. The possible `code` values are `InvalidParameter`, `InvalidParameterValue`, `InvalidParameterCombination`, `DuplicateParameter`, and `InvalidRequestFormat`.

### Other responses

| Status | When                                                                                                                                                          |
| ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `400`  | `/api/v3/verify` or `/api/v3/verify-generic-image` is called in [`Extract` mode](deployment-modes.md#extraction).                                             |
| `401`  | The license check failed: the license is locked or its server permission was not granted. See [Licensing](licensing.md#license-behavior).                     |
| `403`  | The [license](licensing.md#license-behavior) doesn't allow the requested operation.                                                                           |
| `413`  | The request body or an image is too large, including an image over 60 megapixels after decoding.                                                              |
| `429`  | The instance is at capacity. The response includes `Retry-After` and a JSON `message`. See [Queueing and backpressure](scaling.md#queueing-and-backpressure). |
| `500`  | Internal error while processing the request. The body has an error message and no results.                                                                    |
| `503`  | The instance is not ready yet, because its models are still loading, or it is shutting down.                                                                  |
| `504`  | Processing didn't finish in time.                                                                                                                             |

On the verification endpoints, a `200` response means the request was processed, not that the document passed: check `verification.verdict`. To investigate a request, keep its `runtime.executionId` and your `traceId`.
