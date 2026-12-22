# Microblink on-prem API

The Microblink on-prem API runs Microblink document extraction and verification in your own environment. It ships as one container image that holds the API, the processing workers, and the runtime models.

## Quick start

You need:

-   A Linux AMD64 host with Docker, or a Kubernetes cluster with AMD64 nodes.
-   The `LICENSE_KEY` and `LICENSE_APPLICATION_ID` values from your [license](licensing.md).
-   The image version listed in the product release.

1. Start the API with [Docker Compose](docker-compose.md) or [Kubernetes and Helm](kubernetes.md). The default mode, `ExtractAndVerify`, enables document verification; see [Deployment modes](deployment-modes.md) for the extraction-only mode. On Kubernetes, forward the Service to `localhost:8080` first, as described in [Access the API](kubernetes.md#access-the-api).
2. Wait until the API is ready. In `ExtractAndVerify` mode this includes loading the verification models, so repeat the check until it succeeds.

    ```bash
    curl --fail http://localhost:8080/health/ready
    ```

3. Download sample images and send a verification request:

    ```bash
    curl --fail --location --output sample-front.jpg \
      https://storage.googleapis.com/microblink-data-public/microblink-api/test-set/blinkid/SGP_ID_FRONT_new/SGP_ID_FRONT_sample.jpg
    curl --fail --location --output sample-back.jpg \
      https://storage.googleapis.com/microblink-data-public/microblink-api/test-set/blinkid/SGP_ID_BACK_new/SGP_ID_BACK_sample.jpg

    curl -X POST http://localhost:8080/api/v3/verify \
      -F "imageFirstSide=@sample-front.jpg" \
      -F "imageSecondSide=@sample-back.jpg"
    ```

4. If your license includes extraction, try an extraction request too. In `Extract` mode this is the request to send, because `/api/v3/verify` is disabled.

    ```bash
    curl -X POST http://localhost:8080/api/v3/extract \
      -F "imageFirstSide=@sample-front.jpg"
    ```

The running API serves its OpenAPI document at `GET /api/v3/schema.json`. Treat it as the API contract for the installed version.

## Distribution

| Artifact               | Location                                                                |
| ---------------------- | ----------------------------------------------------------------------- |
| Container image        | `us-docker.pkg.dev/document-verification-public/on-prem/core:<version>` |
| Docker Compose example | [`deploy/docker-compose`](../deploy/docker-compose/README.md)           |
| Helm chart             | [`deploy/helm/blinkid-verify`](../deploy/helm/blinkid-verify/README.md) |

Use the image version from the product release with the deployment files from the matching revision of this repository.

## Guides

### Deploy

-   [Docker Compose](docker-compose.md): run one instance on a single host.
-   [Kubernetes and Helm](kubernetes.md): run replicas with the bundled chart.

### Integrate

-   [API integration](api-integration.md): endpoints, multipart requests, limits, and error responses.
-   [Verify SDK and API integration](verify-sdk-api-integration.md): requests that start in a Verify SDK, the
    configuration the server owns, and injection-attack results.
-   [Deployment modes](deployment-modes.md): verification plus extraction, or extraction only.

### Configure

-   [Environment variables](environment-variables.md): every supported setting and its default.

### Operate

-   [Scaling](scaling.md): capacity testing, request queueing and `429` responses, replicas, and autoscaling.
-   [Licensing](licensing.md): license values, Kubernetes Secrets, and what the license allows.

## More documentation

Product documentation and release notes:

-   [docs.microblink.com/on-prem](https://docs.microblink.com/on-prem)
-   [docs.microblink.com/verify](https://docs.microblink.com/verify) and its [release notes](https://docs.microblink.com/verify/release-notes)
-   [docs.microblink.com/blinkid](https://docs.microblink.com/blinkid)
