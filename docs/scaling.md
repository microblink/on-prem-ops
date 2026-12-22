# Scaling

How much one instance can process depends on the deployment mode, document types, image sizes, request settings, and the CPU and memory you give it. No single replica count or throughput figure fits every deployment, so size from a load test with your own traffic.

## Quick start

1. Start from the defaults in the [Docker Compose file](docker-compose.md#compose-file) or the [Helm chart](kubernetes.md#configure-the-release): 2 to 4 CPUs and 4 to 8 GiB of memory per instance, which gives 2 workers.
2. Run a [representative load test](#estimating-capacity).
3. Add instances or replicas until the test's peak traffic no longer causes sustained HTTP `429` responses.
4. Keep the per-instance queue small, and make clients retry `429` responses with backoff.

## Instances and workers

Each instance is one process that runs its own API, workers, and models. Its workers share one copy of the models.

-   Each instance sizes itself from its CPU and memory limits. It runs `min(CPU / 2, (memory − 700 MiB) / 1000 MiB)` workers, from 1 to 8. The memory term reserves what a worker needed when each held its own copy of the verification models, so it is conservative now that they share one. Without a memory limit it runs one worker. `WORKER_COUNT` is accepted and ignored.
-   Give an instance CPU and memory together. More memory alone adds nothing; more CPU adds workers only if there is memory to hold them.
-   Add instances or Kubernetes replicas when one instance's limits are no longer enough.

## Queueing and backpressure

Each instance limits how many requests it processes at once (`MicroblinkInflightLimit`) and how many more may wait in memory for a free slot (`MicroblinkQueueLimit`). See [Workflow and capacity](environment-variables.md#workflow-and-capacity) for the defaults.

When both are full, the API returns HTTP `429 Too Many Requests` with a `Retry-After` header. It does the same when the requests it has admitted already hold 256 MiB of request bodies and downloaded images. Clients should retry with bounded exponential backoff and jitter.

Keep the in-memory queue small. A small queue smooths a brief routing burst. A large one hides overload inside one instance, uses memory, and increases tail latency.

Occasional `429` responses during short bursts are normal. Sustained `429` responses mean the deployment needs more capacity: add replicas or reduce the load instead of growing the queue. For durable buffering, put an external queue in front; see [External queue-based scaling](#external-queue-based-scaling).

The Helm chart and the Docker Compose file both keep the image defaults: each instance admits up to its worker count plus one requests at once, and lets two more wait (queue `2`) to absorb short routing bursts. [Admission limits](docker-compose.md#admission-limits) shows how to change them for Compose.

## Capacity signals

Look at these together:

-   Sustained HTTP `429` responses: the instance is at capacity.
-   CPU and memory use close to the configured limits.
-   Rising response times under representative concurrency.
-   Failed readiness checks or frequent container restarts.

The health endpoints and probes are described in [Kubernetes probes](kubernetes.md#probes). The admission limits that shed overload are under [Workflow and capacity](environment-variables.md#workflow-and-capacity), and the container's memory requirement under [Memory limits](environment-variables.md#memory-limits).

## Sizing an instance

These figures were measured on one instance verifying a mixed set of identity documents through `POST /api/v3/verify`, without returned images. The test offered 2 requests per second; sustained throughput is the share of that load the instance accepted, so 2.0 req/s is the most the test could show. Treat the figures as a starting point and confirm them with your own documents and hardware; see [Estimating capacity](#estimating-capacity).

| CPU | Memory | Workers | Sustained throughput |
| --- | ------ | ------- | -------------------- |
| 2   | 2Gi    | 1       | ~1.0 req/s           |
| 4   | 2Gi    | 1       | ~1.4 req/s           |
| 8   | 2Gi    | 1       | ~1.7 req/s           |
| 4   | 4Gi    | 2       | ~1.3 req/s           |
| 4   | 8Gi    | 2       | ~1.6 req/s           |
| 8   | 8Gi    | 4       | ≥2.0 req/s           |

Only the 8 CPU, 8Gi instance with four workers accepted the whole test load.

These figures were measured when each worker ran as its own process with its own copy of the models. Workers now share one process and one copy, so an instance with more than one worker uses less memory than shown below, while the worker count each allocation derives is unchanged.

-   **Memory caps the worker count.** Peak usage was about 1.6 GiB with one worker, 2.5 GiB with two, and 4.3 GiB with four, and didn't grow with a larger limit. With one worker at 4 CPUs, raising the limit from 2Gi to 8Gi left throughput at about 1.4 req/s. Memory helps only when it lets the instance run another worker.
-   **CPU shortens each request, up to about four cores.** A request uses several cores for inference. With one worker and no waiting, the 95th-percentile response time was about 1.6 s at 2 CPUs, 1.0 s at 4, and 0.9 s at 8. Going from 2 to 4 CPUs cut it by about 38%, from 4 to 8 by only about 12%, so beyond four cores CPU is better spent on another worker.
-   **Throughput comes mostly from workers, response time from CPU.** If requests are rejected, add memory, with two CPUs per extra worker, so the instance can run more workers. If each request is too slow, add CPU.

Each configuration was measured once. The two 4 CPU instances with two workers peaked at the same memory but differ in throughput (1.3 and 1.6 req/s), so expect similar differences between your own runs.

`2Gi` is the smallest supported memory limit for `ExtractAndVerify`. An instance without enough memory for its workers reports the shortfall and stops at startup instead of starting and then rejecting requests.

## Estimating capacity

Run a load test that matches production:

-   Use the document types and image sizes you expect.
-   Use the intended [deployment mode](deployment-modes.md) and [request configuration](api-integration.md#configuration).
-   Measure throughput and response time at the expected concurrency.
-   Push past capacity and confirm clients handle [`429` responses](#queueing-and-backpressure) correctly.

Keep the image version, input mix, and request settings the same between runs so results are comparable. Use the results to choose instance resources and the number of instances. Apply them with the [Docker Compose settings](docker-compose.md#compose-file) or the [Helm values](kubernetes.md#configure-the-release).

## Horizontal scaling strategies

### Fixed replicas

Run at least two instances for redundancy, and add replicas when load tests show sustained traffic exceeds capacity. This is the simplest strategy and the right starting point for most deployments.

### CPU-based autoscaling

Document processing is CPU-heavy, so CPU utilization is a useful Kubernetes autoscaling signal. Set a minimum replica count above zero, leave headroom for new pods to start, and check the target utilization against real traffic. Processing time varies by document and configuration, so CPU only approximates request rate.

### External queue-based scaling

For large or concentrated bursts, put a gateway and a durable queue in front of the API, and scale consumers on queue depth or message rate with a tool such as KEDA. This gives more direct control over bursts, but you then own retries, timeouts, and request correlation outside the on-prem API.

Keep the [per-instance queue](#queueing-and-backpressure) small with every strategy. It smooths brief routing bursts; it doesn't replace an external durable queue.
