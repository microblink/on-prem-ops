# Kubernetes and Helm

Deploy the on-prem API to Kubernetes with the bundled Helm chart. Each pod runs one container, a single process with the API, the processing workers, and the runtime models.

## Quick start

Prerequisites:

-   Kubernetes 1.19 or newer with at least one Linux AMD64 node
-   `kubectl` configured for the target cluster, and Helm 3
-   Your [license](licensing.md) key and application ID
-   The image version listed in the product release, and the chart from the matching revision of this repository

Run the commands from the repository root, in the namespace where the API will run.

### Create the license object

Create the license Secret `microblink-license` in that namespace, as described in [Licensing](licensing.md#kubernetes). The chart reads it by default.

### Configure the release

Create `values.yaml` with the values you must set:

```yaml
blinkIdVerify:
    image:
        tag: <image-version>

    env:
        DOCVER_WORKFLOW: ExtractAndVerify
```

Set `<image-version>` to the version from the product release. Keep `DOCVER_WORKFLOW: ExtractAndVerify` for document verification, or set `Extract` for extraction without verification; see [Deployment modes](deployment-modes.md).

Everything else uses the chart defaults: the `us-docker.pkg.dev/document-verification-public/on-prem/core` image, one replica, requests of 2 CPUs and 4 GiB, limits of 4 CPUs and 8 GiB, and AMD64 nodes only. The [chart README](../deploy/helm/blinkid-verify/README.md#values) lists them.

### Install the chart

```bash
helm install microblink-self-hosted \
  ./deploy/helm/blinkid-verify \
  --values values.yaml

helm status microblink-self-hosted
kubectl get pods --selector app.kubernetes.io/instance=microblink-self-hosted
```

### Access the API

The chart creates a ClusterIP Service on port `8080`. Forward it locally and keep the command running:

```bash
kubectl port-forward service/microblink-self-hosted-blinkid-verify 8080:8080
```

In another terminal, wait until the API is ready:

```bash
curl --fail http://localhost:8080/health/ready
```

Then send a test request with the sample images from steps 3 and 4 of the [quick start](README.md#quick-start).

If you override the generated resource names, find the Service by its release label:

```bash
kubectl get service --selector app.kubernetes.io/instance=microblink-self-hosted
```

To expose the API outside the cluster, connect the Service to your existing ingress or gateway, or enable the chart's Ingress with `blinkIdVerify.ingress.enabled`. Then continue with [API integration](api-integration.md).

## Chart values

To see every value and its default:

```bash
helm show values ./deploy/helm/blinkid-verify
```

The [chart README](../deploy/helm/blinkid-verify/README.md) describes the values. Set supported environment variables under `blinkIdVerify.env` or `blinkIdVerify.extraEnv`, and load extra environment variables from Secrets with `blinkIdVerify.extraSecrets`. The [environment-variable reference](environment-variables.md) lists what you can set.

The chart leaves `MicroblinkInflightLimit` unset, so the image derives it from the pod's CPU and memory, and sets `MicroblinkQueueLimit` to `2`, the image default, so each pod can absorb a short routing burst without building a large backlog. Read [Workflow and capacity](environment-variables.md#workflow-and-capacity) and [Queueing and backpressure](scaling.md#queueing-and-backpressure) before setting either.

## Probes

The chart checks the container on its `health` port (`8081`), where a listener of its own answers health checks however busy the API's port is:

| Probe     | Path            | Default timing                                                        |
| --------- | --------------- | --------------------------------------------------------------------- |
| Startup   | `/health/ready` | Every 10 seconds; restart after 60 failures (10 minutes)              |
| Readiness | `/health/ready` | Every 15 seconds, initial delay 30 seconds; unready after 10 failures |
| Liveness  | `/health/live`  | Every 30 seconds, initial delay 60 seconds; restart after 5 failures  |

`/health/live` answers as soon as the process starts. `/health/ready` succeeds once the models are loaded and every worker in the pod is ready, so a pod receives traffic only at full capacity. Change the timing under `blinkIdVerify.probes`.

## Security and writable storage

By default the container runs as non-root UID `65534` with a read-only root filesystem, all Linux capabilities dropped, privilege escalation disabled, and the `RuntimeDefault` seccomp profile. The pod `fsGroup` lets that user write to the mounted volumes. The chart disables Kubernetes API token mounting because the product doesn't call the Kubernetes API.

The chart mounts writable `emptyDir` volumes at `/tmp` and `/var/tmp`. Set size limits under `blinkIdVerify.volumes`.

The pod termination grace period defaults to 30 seconds. Keep it longer than `MICROBLINK_SHUTDOWN_GRACE_SECONDS` (default 10 seconds) so the container can finish the requests it is processing before Kubernetes sends `SIGKILL`. See [Health and shutdown](environment-variables.md#health-and-shutdown).

The image contains the API and the libraries it loads, and no shell or other tools, so `kubectl exec` has nothing to start. To delay termination while a load balancer stops routing to a pod, use the `sleep` lifecycle action (`lifecycle.preStop.sleep.seconds`, Kubernetes 1.34 or later) rather than an `exec` hook that runs `sleep`, which has nothing to run in this image.

## Logging

Logs go to standard output and standard error; collect them with your cluster logging system. If you also need log files under `/var/log`, set:

```yaml
blinkIdVerify:
    logFiles:
        enabled: true
```

This mounts another `emptyDir` at `/var/log`. Set `blinkIdVerify.volumes.varLog.sizeLimit` to bound its disk use. The container writes `/var/log/api.log`; see [Logging](environment-variables.md#logging).

## Update and roll back

Read the release notes for configuration or API changes first. Then set the new image version in `values.yaml` and upgrade:

```bash
helm upgrade microblink-self-hosted \
  ./deploy/helm/blinkid-verify \
  --values values.yaml
```

To return to an earlier Helm revision:

```bash
helm history microblink-self-hosted
helm rollback microblink-self-hosted <revision>
```

## Capacity

Set `blinkIdVerify.resources` and `blinkIdVerify.replicaCount` from the results of a representative load test. The container derives its worker count from the CPU and memory limits in `blinkIdVerify.resources.limits`; see [Sizing an instance](scaling.md#sizing-an-instance) and [Estimating capacity](scaling.md#estimating-capacity).
