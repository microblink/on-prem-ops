# Environment variables

The on-prem API is configured through container environment variables. This page lists every supported setting with its image default, followed by the variables the image sets for itself, which you must not change.

## Quick reference

Most deployments set only the license and, optionally, the mode:

```dotenv
LICENSE_KEY=<license-key>
LICENSE_APPLICATION_ID=<application-id>
DOCVER_WORKFLOW=ExtractAndVerify
```

A deployment that pins the admission limits instead of using the derived defaults adds, for example:

```dotenv
MicroblinkInflightLimit=3
MicroblinkQueueLimit=2
```

Names are case-sensitive: use them exactly as shown. The container reads them directly from its environment. Settings that belong to a section are written with a double underscore, as in `Api__CorsOrigins`.

Set only the variables in the deployment-setting tables below. The [image-owned variables](#image-owned-variables) are listed for reference and must not be overridden.

## License

| Variable                 | Default | Purpose                                                                            |
| ------------------------ | ------- | ---------------------------------------------------------------------------------- |
| `LICENSE_KEY`            | None    | License key. Keep it in a secret store, never in an image, a values file, or logs. |
| `LICENSE_APPLICATION_ID` | None    | Application ID for the license. Supply it from the same secret.                    |

Both are required. A container with a missing or invalid license stops at startup. See [Licensing](licensing.md).

## Workflow and capacity

| Variable                  | Image default      | Purpose                                                                                                                                                                                                                                                             |
| ------------------------- | ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `DOCVER_WORKFLOW`         | `ExtractAndVerify` | [Deployment mode](deployment-modes.md). `Extract` runs without loading the verification models and disables `/api/v3/verify` and `/api/v3/verify-generic-image`. Any other value stops startup.                                                                     |
| `WORKER_COUNT`            | Derived            | Ignored; existing values are accepted. The container derives its worker count from its CPU and memory limits; see [Instances and workers](scaling.md#instances-and-workers).                                                                                        |
| `MicroblinkInflightLimit` | Worker count + 1   | Maximum document requests processed at once, shared by all document endpoints. Each worker handles one request at a time; the extra slot lets the API read the next request while the workers are busy. Zero, negative, or invalid values fall back to the default. |
| `MicroblinkQueueLimit`    | `2`                | Maximum requests waiting for a free slot. The default absorbs a short burst, adding at most about two requests' processing time of waiting. `0` rejects excess requests at once with HTTP `429`.                                                                    |

The workers run in one process and share one copy of the verification models, but the worker count still reserves memory for each, so more workers need more memory as well as CPU. Size the container with a representative workload, as described in [Scaling](scaling.md), and add instances or replicas when one container is no longer enough.

In Kubernetes, keep `MicroblinkQueueLimit` small and add replicas for sustained load. The bundled chart keeps the image default. For durable buffering, put a shared queue or gateway in front of the instances. A single Docker Compose instance can use a larger bounded queue if callers have long enough timeouts, but keep it small enough that overload stays visible. See [Queueing and backpressure](scaling.md#queueing-and-backpressure).

## Memory limits

Memory use is mostly a fixed cost paid at startup, when the container loads the verification models its workers share. Always set a Docker or Kubernetes memory limit, because the container derives its worker count from it and runs a single worker without one. In `ExtractAndVerify`, a container whose limit is too small for its workers reports the shortfall at startup and exits with status `64`, rather than starting and then failing requests. Choose the limit with a representative load test; see [Sizing an instance](scaling.md#sizing-an-instance) and [Estimating capacity](scaling.md#estimating-capacity).

The concurrency limit covers all document endpoints, which share the container's workers.

Keep caller, ingress, load-balancer, and API timeouts consistent. Raising one timeout doesn't help if another layer closes the connection first.

## Health and shutdown

| Variable                            | Image default | Purpose                                                                                                                                                                                                                              |
| ----------------------------------- | ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `MICROBLINK_SHUTDOWN_GRACE_SECONDS` | `10`          | Seconds the container gives requests it has already admitted to finish after a termination signal, before it exits. New requests are refused from the signal on. A non-negative integer. Set the orchestrator's grace period higher. |

The API and its workers run in one process. If it fails, the container exits, so Docker or Kubernetes replaces the whole instance. The process answers `/health/live` as soon as it starts; `/health/ready` and the API answer HTTP `503` until the models are loaded.

Health checks and metrics are also answered on container port `8081` (`HEALTH_PORT`), by a listener of their own, so a check gets its answer however busy the API's port is. Point Kubernetes probes and metric scrapes at that port; the API's port serves the same paths.

The image has no shell or HTTP client. A check run inside the container uses `/app/native-api --probe [path]`, which asks on `HEALTH_PORT` and exits `0` when the path answers with a 2xx status; the path defaults to `/health/ready`. See the [Kubernetes probes](kubernetes.md#probes) and the [Docker Compose health check](docker-compose.md#compose-file).

`HEALTH_PORT_BASE` and `WorkerHealth__Path` from earlier releases no longer exist; values left set are ignored.

## Logging

| Variable            | Image default | Purpose                                                                                                                                                                                                                                                            |
| ------------------- | ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `LOG_FILES_ENABLED` | `0`           | Logs always go to standard output and standard error. Set to `1`, `TRUE`, `YES`, or `ON` to also write them to `/var/log/api.log`; `/var/log` must then be writable. The values are case-sensitive: `true` leaves file logging off. Use a volume to keep the file. |

Log verbosity is fixed in the image. The `Logging__LogLevel__*` variables of earlier releases are ignored, and the per-worker `/var/log/worker-N.*.log` files are no longer written.

For production, collect container output instead. See [Docker Compose logs](docker-compose.md#logs-and-status) and [Kubernetes logging](kubernetes.md#logging).

## API access and CORS

| Variable           | Image default | Purpose                                                                                                  |
| ------------------ | ------------- | -------------------------------------------------------------------------------------------------------- |
| `Api__CorsOrigins` | `*`           | Comma-separated allowed browser origins, or `*`. Set explicit origins if browsers call the API directly. |
| `Api__CorsMethods` | `*`           | Comma-separated allowed CORS methods, or `*`.                                                            |
| `Api__CorsHeaders` | `*`           | Comma-separated allowed CORS request headers, or `*`.                                                    |

CORS is a browser policy, not authentication or access control. Restrict access with your Service, Ingress, firewall, or gateway.

The API listens on container port `8080`. To use another port, change the host, Service, or Ingress mapping, not the container port:

```bash
docker run -p 9090:8080 ...
```

The image's health check and the deployment examples assume port `8080` for the API and `8081` for health checks.

## Model execution

The verification models run inside the container's single process, shared by its workers. There is no separate model service and no model-serving variables to tune: the runtime's execution settings are fixed in the image, so results don't depend on deployment tuning. The variables earlier versions used to tune the bundled TensorFlow Serving process and its readiness check are ignored and can be removed.

## Image-owned variables

The image sets or derives these values for itself. They are listed so you know what the container expects; they are not tuning controls. Changing the bundled resource paths or the internal ports produces an unsupported setup.

| Variable                      | Image value                          | Purpose                                                                                                                                                 |
| ----------------------------- | ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `API_PORT`                    | `8080`                               | Internal API port. Change the host, Service, or Ingress port mapping instead.                                                                           |
| `HEALTH_PORT`                 | `8081`                               | Internal port for health checks and metrics. `0` serves them on the API port only.                                                                      |
| `RESOURCES_PATH`              | `/app/res`                           | Bundled recognition resources.                                                                                                                          |
| `SCHEMA_PATH`                 | `/app/schemas`                       | Bundled API documents the container serves.                                                                                                             |
| `DOCVER_ONNX_INTRAOP_THREADS` | Derived                              | Inference threads: the container's CPU limit, shared by all workers.                                                                                    |
| `GLIBC_TUNABLES`              | malloc settings                      | Keeps freed memory mapped so repeated requests don't fault it in again. A value set on the container, even an empty one, replaces the image's settings. |
| `SSL_CERT_FILE`               | `/etc/ssl/certs/ca-certificates.crt` | CA bundle for native TLS clients.                                                                                                                       |
| `CURL_CA_BUNDLE`              | `/etc/ssl/certs/ca-certificates.crt` | CA bundle for curl-compatible HTTP clients.                                                                                                             |

For how to pass variables in each deployment, see [Docker Compose](docker-compose.md#compose-file) and [Kubernetes and Helm](kubernetes.md#chart-values). Keep license values in a secret as described in [Licensing](licensing.md).
