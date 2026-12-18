# Docker Compose

Run the on-prem API as a single container on one host with the bundled Compose file. The container holds the API, the processing workers, and the runtime models.

## Quick start

Prerequisites:

-   A Linux AMD64 host
-   Docker 20.10.5 or newer and Docker Compose 2.22.0 or newer
-   Your [license](licensing.md) key and application ID
-   The image version listed in the product release

1. Copy [`docker-compose.yaml`](../deploy/docker-compose/docker-compose.yaml) and [`.env.example`](../deploy/docker-compose/.env.example) into a deployment directory and rename `.env.example` to `.env`.
2. In `.env`, set `BLINKID_VERIFY_IMAGE_TAG` to the release's image version and set `LICENSE_KEY` and `LICENSE_APPLICATION_ID`. Leave `BLINKID_VERIFY_IMAGE` unchanged unless Microblink gives you a different registry.
3. Start the container and wait until it is ready:

    ```bash
    docker compose --file docker-compose.yaml up -d
    curl --fail http://localhost:8080/health/ready
    ```

    The workers and models take a while to load. Repeat the readiness check until it succeeds.

4. Send a test request with the sample images from steps 3 and 4 of the [quick start](README.md#quick-start).

Keep `.env` out of version control and restrict who can read it: it contains the license key.

More request examples are in [API integration](api-integration.md).

## Compose file

The Compose file reads its settings from `.env`:

| `.env` variable                            | Default            | Sets                                                                                                                 |
| ------------------------------------------ | ------------------ | -------------------------------------------------------------------------------------------------------------------- |
| `BLINKID_VERIFY_IMAGE`                     | Required           | Image repository.                                                                                                    |
| `BLINKID_VERIFY_IMAGE_TAG`                 | Required           | Image version.                                                                                                       |
| `BLINKID_VERIFY_API_PORT`                  | `8080`             | Host port mapped to the API's container port `8080`.                                                                 |
| `LICENSE_KEY`                              | Required           | License key.                                                                                                         |
| `LICENSE_APPLICATION_ID`                   | Required           | License application ID.                                                                                              |
| `DOCVER_WORKFLOW`                          | `ExtractAndVerify` | [Deployment mode](deployment-modes.md). Use `Extract` for extraction without verification.                           |
| `BLINKID_VERIFY_INFLIGHT_LIMIT`            | empty              | `MicroblinkInflightLimit`: requests admitted at once. Empty uses the image default.                                  |
| `BLINKID_VERIFY_QUEUE_LIMIT`               | empty              | `MicroblinkQueueLimit`: requests allowed to wait. Empty uses the image default; `0` rejects excess requests at once. |
| `LOG_FILES_ENABLED`                        | `0`                | Also write log files under `/var/log`.                                                                               |
| `LIMITS_CPUS`, `LIMITS_MEMORY`             | `4`, `8G`          | Container CPU and memory limits.                                                                                     |
| `RESERVATIONS_CPUS`, `RESERVATIONS_MEMORY` | `2`, `4G`          | Container CPU and memory reservations.                                                                               |

Every other setting uses the image default. To set another supported variable, add it under `environment:` in `docker-compose.yaml`. The [environment-variable reference](environment-variables.md) lists them all.

Keep a memory limit set: the container derives its worker count from the CPU and memory limits and runs one worker without a memory limit; see [Instances and workers](scaling.md#instances-and-workers). Choose CPU and memory with [Estimating capacity](scaling.md#estimating-capacity).

### Admission limits

The Compose file keeps the [image defaults](environment-variables.md#workflow-and-capacity): the container admits one more request than its worker count and lets two more wait, and answers any request beyond that with HTTP `429`. To change them, set `BLINKID_VERIFY_INFLIGHT_LIMIT` and `BLINKID_VERIFY_QUEUE_LIMIT` in `.env`.

A `.env` copied from an earlier release sets them to `1` and `0`, which keeps all but one worker idle and rejects every concurrent request. Clear both values to use the defaults.

Read [Queueing and backpressure](scaling.md#queueing-and-backpressure) before you raise the queue limit.

The container health check polls `/health/ready` every 30 seconds after a 90-second start period and marks the container unhealthy after 5 failures. It runs the check from inside the container with `/app/native-api --probe /health/ready`, because the image has no shell or HTTP client of its own. The container restarts unless you stop it.

## Logs and status

```bash
docker compose --file docker-compose.yaml ps
docker compose --file docker-compose.yaml logs -f blinkid-verify
```

The container logs to standard output and standard error. To also write log files, see [Logging](environment-variables.md#logging).

## Stop

```bash
docker compose --file docker-compose.yaml down
```

## Update

Read the release notes for configuration or API changes first. Then set `BLINKID_VERIFY_IMAGE_TAG` to the new version and recreate the container:

```bash
docker compose --file docker-compose.yaml pull
docker compose --file docker-compose.yaml up -d
```
