# Mesh

The **mimic mesh** makes the sidecar of a caller pick the pod that serves a call, instead of leaving
the choice to kube-proxy. Today (milestone M1) it does client-side **load balancing**; retries,
routing, outlier detection and the rest come in later milestones (see [What is coming](#what-is-coming)).
It works the same in modes `none` and `discovery` (see [Concepts](Concepts)); in `mock` the mock
answers and nothing is sent to a pod. It is on by default and has its own kill switches (below).

## What it does today

The controller builds, for each deployment, a **view**: the Services of its namespace (and the
declared destinations) with their ports and their ready pod IPs. Each sidecar follows its view by
long polling the controller, and keeps the last accepted one in `<MIMIC_TRUST_DIR>/state/mesh.json`.
A call from the app to the ClusterIP and port of a Service in the view is **in scope**; any other call
is **unscoped** and goes to its destination exactly as without the mesh.

For an in-scope call the sidecar waits up to 50 ms for the client's first bytes, then:

| First bytes of the connection | What the sidecar does |
|---|---|
| HTTP/1 request head (not `Upgrade`, not `CONNECT`) or the HTTP/2 preface (`h2c`) | **Per request**: each request goes to a pod, over a pooled connection to `<pod IP>:<target port>`. |
| TLS that mimic intercepts ([TLS interception](TLS-interception)) | Decrypted, balanced per request, then **re-originated over TLS** to the pod. SNI is the one the app sent (none: `<name>.<namespace>.svc`) and the pod's certificate is verified against that name, never the pod IP. Hostname verification cannot be turned off, and a pod is never spoken to in cleartext. |
| Anything else client-first (binary protocols, TLS that is not intercepted) | **L4, per connection**: one pod is chosen, the bytes are relayed untouched. |
| Silence for 50 ms, a first request with `Upgrade` or `CONNECT`, an opaque port, mode `mock` | The plain byte relay to the original destination, as without the mesh. |

**Choosing a pod**: power of two choices, least request. Two distinct endpoints are drawn at random
and the one with the lower `(in_flight + 1) / weight` is taken; `in_flight` counts the requests of
this sidecar to that pod whose response is not complete (an L4 connection counts as one for its whole
life). **Slow start**: a pod that joins a Service port after the sidecar first saw it has weight
`max(0.1, min(1, age / window))`, the window being `policy.loadBalancer.slowStartSeconds` (default
30 s, 0 disables). A pod that leaves and comes back is new again.

**Pools** are per (pod IP, port, protocol, and server name for TLS): at most 1024 HTTP/1 connections
and 16 HTTP/2 connections per pod; idle ones close after `MIMIC_MESH_POOL_IDLE_TIMEOUT`; the pool of a
pod that leaves the view is dropped.

Discovery records one exchange per request under the authority the app sent (never the pod's address).
No header is added to a request or a response.

## Scope

- Every Service of the **own namespace**.
- The Services listed in `spec.destinations` of the winning `MimicConfig` of the deployment (at most
  256 `{namespace, name}`). A destination in another namespace needs a `ReferenceGrant` in **that**
  namespace: `from: {group: mimic.platform.io, kind: MimicConfig, namespace: <yours>}`, `to: {group: "",
  kind: Service}` with `name` absent, empty or the Service's. Without it (or without the
  `ReferenceGrant` CRD) the destination is left out and the `MimicConfig` shows `ResolvedRefs: False`,
  reason `RefNotPermitted`. A namespace that did not consent contributes nothing to the view.
- **Opaque ports** keep the byte relay with no wait: `25, 587, 3306, 4444, 5432, 6379, 9300, 11211,
  22, 21` by default (server-first protocols or never HTTP). Replace the list with
  `MIMIC_MESH_OPAQUE_PORTS`.
- The view is bounded: 1024 Services, 10000 endpoints, 4Mi. A Service that does not fit is skipped
  (the Services of the namespace come first, in name order) and counted in
  `mimic_mesh_view_truncated_total`.

## Failure behaviour

| Situation | Result |
|---|---|
| Connecting to the chosen pod fails | The pod is **avoided** for 5 s. One other pod is tried (if there is one), then the **ClusterIP** (kube-proxy chooses; counted in `mimic_mesh_fallbacks_total`, access line `upstream` is the ClusterIP). |
| Every try failed | `503` with `x-mimic-error: connect-failed` and `content-length: 0`. L4: the connection is closed without a byte. |
| The Service port has no ready or serving-terminating endpoint | `503` with `x-mimic-error: no-endpoint`, empty body, answered at once. No ClusterIP fallback (kube-proxy would have no endpoint either). Not recorded by discovery; counted as `mimic_discovery_exchanges_total{result="synthetic"}` and `mimic_mesh_requests_total{reason="no-endpoint"}`. |
| All endpoints terminating (none ready) | The serving, terminating pods keep being used until the rollout ends. |
| **Controller down** | Nothing visible: the last view and mode are kept, and the long-poll retries after 1, 2, 4 … 30 s (jittered, never below 1 s). Balancing, pools and the avoidance of failing pods go on. Becomes a stale view after `MIMIC_MESH_STALE_AFTER`. |
| Intercepted TLS: the pod's certificate does not verify | A connect failure on that pod (same steps), then the ClusterIP verified the same way; the warn line `tls verification failed` has `upstream` and `tls_error`. |
| **Stale view** (no contact with the controller for `MIMIC_MESH_STALE_AFTER`) | Pod addresses are not used: new connections keep the byte relay and each request of an already routed connection goes to the ClusterIP (counted as a fallback). A dead controller never turns pod churn into errors. One WARN `mesh view stale` per streak; no pod IP older than the bound is used; back to the pods at the next applied view. |
| Rolling restart of the callee | Endpoints leave the view within about a second; the e2e `msh_87` saw 0 errors in 392 calls during a rollout and none after it ended (the baseline for retries, M2). |
| A pooled connection the pod had closed before the request was written | Sent once more on a new connection (`mimic_mesh_reconnects_total`). A request that was written is never sent again. |

Kill switches: the chart value `mesh.enabled: false` (the cluster), `MimicConfig.spec.mesh.enabled:
false` (one workload). Then connections keep the byte relay; a connection already routed sends each
request to the ClusterIP.

## Configuration

**Helm** (`mesh.*`, chart `deploy/helm/mimic`):

| Value | Default | Env variable | Notes |
|---|---|---|---|
| `mesh.enabled` | `true` | `MIMIC_MESH` (`on`/`off`) | `false`: the controller serves no view (`404`), watches nothing and asks for no Service, EndpointSlice, Deployment, `MimicConfig` or `ReferenceGrant`; sidecars keep the plain relay. |
| `mesh.clusterName` | `local` | `MIMIC_CLUSTER_NAME` | Name of the cluster in the view. |
| `mesh.watchTimeout` | `30s` | `MIMIC_MESH_WATCH_TIMEOUT` | A held view request ends `304` after this; 100ms to 10m. |
| `mesh.debounce` | `100ms` | `MIMIC_MESH_DEBOUNCE` | Changes coalesced, doubled up to 1s while they keep arriving; 10ms to 1s. |
| `mesh.viewCacheBytes` | `64Mi` | `MIMIC_MESH_VIEW_CACHE_BYTES` | Cache of built views per replica; at least `maxViewBytes`, at most 4Gi. |
| `mesh.maxServices` | `1024` | `MIMIC_MESH_MAX_SERVICES` | 1 to 100000. |
| `mesh.maxEndpoints` | `10000` | `MIMIC_MESH_MAX_ENDPOINTS` | 1 to 1000000. |
| `mesh.maxViewBytes` | `4Mi` | `MIMIC_MESH_MAX_VIEW_BYTES` | 64Ki to 256Mi. |
| `mesh.maxWatches` | `10000` | `MIMIC_SIDECAR_API_MAX_WATCHES` | Held view requests per replica; over it `503` with `Retry-After`. |
| `mesh.staleAfter` | `60s` | `MIMIC_MESH_STALE_AFTER` | 1s to 1h. Handed to the injected sidecars. |
| `mesh.startupWait` | `2s` | `MIMIC_MESH_STARTUP_WAIT` | A sidecar without a view is ready after this long anyway; 0s to 1m. Handed to the sidecars. |

Sidecar-only variables (the webhook does not set them):

| Variable | Default | Meaning |
|---|---|---|
| `MIMIC_MESH_CONNECT_TIMEOUT` | `2s` | Time allowed to connect to a pod; 100ms to 10s. The original destination keeps the relay's 10 s. |
| `MIMIC_MESH_POOL_IDLE_TIMEOUT` | `90s` | Idle pooled connection to a pod is closed; 1s to 1h. |
| `MIMIC_MESH_OPAQUE_PORTS` | `25,587,3306,4444,5432,6379,9300,11211,22,21` | Comma-separated, at most 256 ports, or `none`. |
| `MIMIC_METRICS_MAX_ENDPOINTS` | `256` | Pods with a metrics label of their own; the rest are `other`; 1 to 10000. |

An invalid value exits the process with code 2 (see [Configuration](Configuration)). The avoidance
time of a failed pod (5 s) is not configurable.

**`MimicConfig`** (`mimic.platform.io/v1alpha1`, namespaced; see [Configuration](Configuration) for
the other CRDs) attaches to Deployments or Services of its own namespace with `spec.targetRefs`
(1 to 16):

```yaml
apiVersion: mimic.platform.io/v1alpha1
kind: MimicConfig
metadata: {name: cart, namespace: shop}
spec:
  targetRefs:
    - {group: apps, kind: Deployment, name: cart}
    - {group: "", kind: Service, name: cart}
  destinations:              # Deployment target: other Services this workload calls
    - {namespace: risk, name: scoring}
  mesh:
    enabled: true            # Deployment target: false = byte relay for this workload
  loadBalancer:
    slowStart: 30s           # Service target: <n>s, 0 to 3600 s, 0s disables
```

Several configs for the same target: the oldest (`creationTimestamp`, then name) wins as a whole, the
others get `Accepted: False`, reason `Conflicted`. Other `Accepted: False` reasons: `TargetNotFound`,
`Invalid`. Without any `MimicConfig`: slow start 30 s, mesh on, no declared destinations.

## Observability

Sidecar metrics (only with `MIMIC_MESH=on`; `service` is `<namespace>/<name>`, `backend` is
`<namespace>/<name>:<port>`):

| Metric | Labels |
|---|---|
| `mimic_mesh_requests_total` (per mesh-routed request) | `service`, `route` (`none` for now), `backend`, `status_class` (`1xx` to `5xx`, `none`), `reason` |
| `mimic_mesh_request_duration_seconds` (until the response head) | `service`, `backend`, `status_class` |
| `mimic_mesh_endpoint_requests_total` | `backend`, `endpoint` (`ip:port` or `other`), `status_class` |
| `mimic_mesh_endpoint_in_flight` | `backend`, `endpoint` |
| `mimic_mesh_reconnects_total`, `mimic_mesh_fallbacks_total` | `backend` |
| `mimic_mesh_unscoped_connections_total` | none |
| `mimic_mesh_view_pulls_total` | `result` (`ok`, `not_modified`, `older`, `invalid`, `error`) |
| `mimic_mesh_view_age_seconds`, `mimic_mesh_view_services`, `mimic_mesh_view_endpoints` | none |

Series of a pod that left the view are removed 5 minutes later. No label carries a path, header or
other caller-controlled string.

Controller metrics: `mimic_mesh_objects` (`kind`), `mimic_mesh_view_builds_total` (`result`),
`mimic_mesh_view_build_duration_seconds`, `mimic_mesh_watches`, `mimic_mesh_view_truncated_total`,
`mimic_mesh_view_cache_bytes`. See [Monitoring](Monitoring).

Access lines of mesh-routed requests and L4-balanced connections gain `backend` and `upstream` (the pod
`ip:port`; the ClusterIP after a fallback). `dst` stays the original destination. Lines of relayed
connections have neither.

Warnings to know: `mesh view stale` (once per stale period), `mesh view rejected` (a view that does not
parse, once per streak), `tls verification failed`.

## Limits

- Mesh-routed HTTP/1 goes through `hyper`, so it is not byte-exact: header order across different
  names is not kept (case and the order of fields of one name are), chunk extensions are dropped,
  `Connection`, `Keep-Alive`, `Proxy-Connection` and `TE` are consumed per hop, pipelined requests are
  serialised, a response with neither length nor `chunked` reaches the app `chunked`.
- A request head the sidecar cannot frame (bad tokens, bare `CR`, `obs-fold`, conflicting
  `Content-Length`, a `Transfer-Encoding` not ending in `chunked`, over 64 KiB or 256 lines) is
  answered `400` `x-mimic-error: invalid-request` and the connection closes; the byte relay would have
  forwarded it.
- The **first request** of a connection with `Upgrade` or `CONNECT` keeps the byte relay for the whole
  connection. A later one leaves `hyper`: a pod is chosen, the head is written as received and the
  connection becomes a byte relay to that pod. An HTTP/2 `CONNECT` is answered `501` `unsupported`.
- A client silent for 50 ms after connecting, or whose first request head is not whole within the first
  16 KiB, stays on the byte relay for the life of that connection: per-request balancing holds for
  clients that send at once.
- Intercepted TLS: the app is answered `http/1.1` when it offered it, else `h2`, and the pod is offered
  only that protocol. A pod that **requests a client certificate** fails the handshake (`503`): exclude
  that destination in [TLS interception](TLS-interception).
- Answers of the sidecar itself (`503 no-endpoint`, `503 connect-failed`, `502 invalid-response`,
  `400`, `501`) are not recorded by discovery.
- Balancing is per caller sidecar: each one counts only its own in-flight requests.
- Not yet: retries, routing by path or header, outlier ejection, circuit breaking, admission control.

## What is coming

- **M2**: retries of proxy-level failures and a retry budget.
- **M3**: Gateway API `HTTPRoute` (routing, canary, timeouts, mirror).
- **M4**: outlier detection, circuit breaker and fault injection.
- **M5**: admission contract, failure signalling and HPA.
- **M6**: north-south gateway.
