# blinkid-verify Helm chart

Deploys the Microblink on-prem API to Kubernetes. Each pod runs one container with the API, the processing workers, and the runtime models. The image runs only on Linux AMD64 nodes.

## Quick start

1. Create the license Secret as described in [Create the license object](../../../docs/kubernetes.md#create-the-license-object).
2. Install the chart from the repository root:

    ```bash
    helm install microblink-self-hosted \
      ./deploy/helm/blinkid-verify \
      --set-string blinkIdVerify.image.tag=<image-version>
    ```

If you omit the tag, the chart uses its `appVersion`.

For repeatable deployments, copy [values.yaml](values.yaml), change only what you need, and keep that file in your own configuration repository, without license credentials:

```bash
helm upgrade --install microblink-self-hosted \
  ./deploy/helm/blinkid-verify \
  --values /path/to/values.yaml
```

The [Kubernetes and Helm guide](../../../docs/kubernetes.md) walks through the whole install, testing the API, probes, security, upgrades, and rollback.

## Values

| Value                                                                  | Default                                                              | Purpose                                                                                                                                                      |
| ---------------------------------------------------------------------- | -------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `auth.license.secretName`                                              | `microblink-license`                                                 | Secret with `LICENSE_KEY` and `LICENSE_APPLICATION_ID`, loaded into the container environment.                                                               |
| `auth.license.createSecret`                                            | `false`                                                              | Create that Secret from `auth.license.licenseKey` and `auth.license.applicationId`. Prefer an externally managed Secret so the key stays out of Helm values. |
| `blinkIdVerify.replicaCount`                                           | `1`                                                                  | Number of pods.                                                                                                                                              |
| `blinkIdVerify.image.repository`                                       | `us-docker.pkg.dev/document-verification-public/on-prem/core`        | Image repository.                                                                                                                                            |
| `blinkIdVerify.image.tag`                                              | Chart `appVersion`                                                   | Image version.                                                                                                                                               |
| `blinkIdVerify.image.pullPolicy`                                       | `IfNotPresent`                                                       | Image pull policy.                                                                                                                                           |
| `blinkIdVerify.image.pullSecrets`                                      | `[]`                                                                 | Image pull Secrets.                                                                                                                                          |
| `blinkIdVerify.resources`                                              | Requests 2 CPU, 4 GiB; limits 4 CPU, 8 GiB                           | Container resources.                                                                                                                                         |
| `blinkIdVerify.env.DOCVER_WORKFLOW`                                    | `ExtractAndVerify`                                                   | [Deployment mode](../../../docs/deployment-modes.md).                                                                                                        |
| `blinkIdVerify.env.MicroblinkInflightLimit`                            | Not set                                                              | Requests processed at once per pod. The image derives it as one more than the worker count.                                                                  |
| `blinkIdVerify.env.MicroblinkQueueLimit`                               | `"2"`                                                                | Requests allowed to wait per pod. Matches the image default.                                                                                                 |
| `blinkIdVerify.extraEnv`                                               | `[]`                                                                 | More environment variables, as `name`/`value` pairs.                                                                                                         |
| `blinkIdVerify.extraSecrets`                                           | `[]`                                                                 | Names of extra Secrets whose keys are added to the environment.                                                                                              |
| `blinkIdVerify.logFiles.enabled`                                       | `false`                                                              | Also write log files to an `emptyDir` at `/var/log`.                                                                                                         |
| `blinkIdVerify.service.type`, `.port`                                  | `ClusterIP`, `8080`                                                  | Service type and port.                                                                                                                                       |
| `blinkIdVerify.ingress.enabled`                                        | `false`                                                              | Create an Ingress. Configure `className`, `annotations`, `tls`, `hosts`, and `pathType` next to it.                                                          |
| `blinkIdVerify.probes`                                                 | See [Probes](../../../docs/kubernetes.md#probes)                     | Startup, readiness, and liveness probe paths and timing.                                                                                                     |
| `blinkIdVerify.terminationGracePeriodSeconds`                          | `30`                                                                 | Pod termination grace period.                                                                                                                                |
| `blinkIdVerify.nodeSelector`                                           | `kubernetes.io/arch: amd64`                                          | Node selection.                                                                                                                                              |
| `blinkIdVerify.tolerations`, `.affinity`, `.topologySpreadConstraints` | Empty                                                                | Pod scheduling.                                                                                                                                              |
| `blinkIdVerify.podAnnotations`                                         | `{}`                                                                 | Pod annotations.                                                                                                                                             |
| `blinkIdVerify.podSecurityContext`                                     | `fsGroup: 65534`                                                     | Pod security context.                                                                                                                                        |
| `blinkIdVerify.containerSecurityContext`                               | Non-root UID/GID `65534`, read-only root filesystem, no capabilities | Container security context.                                                                                                                                  |
| `blinkIdVerify.volumes.tmp`, `.varTmp`, `.varLog`                      | No size limit                                                        | `sizeLimit` for the `/tmp`, `/var/tmp`, and `/var/log` volumes.                                                                                              |
| `blinkIdVerify.serviceAccount.create`                                  | `false`                                                              | Create a dedicated ServiceAccount. The container doesn't call the Kubernetes API.                                                                            |
| `blinkIdVerify.nameOverride`, `.fullnameOverride`                      | `blinkid-verify`, empty                                              | Resource names.                                                                                                                                              |

Only set variables listed in the [environment-variable reference](../../../docs/environment-variables.md) through `env`, `extraEnv`, or `extraSecrets`. The image already configures its internal transport, timeouts, metadata, and model execution.

The container derives its worker count from the CPU and memory limits in `blinkIdVerify.resources.limits`. For resource, replica, and queue sizing, see [Scaling](../../../docs/scaling.md) and [Queueing and backpressure](../../../docs/scaling.md#queueing-and-backpressure).
