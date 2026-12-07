# Off-Cluster Live State Pipeline Plan (OTel Collector → Kafka → PostgreSQL → Read-Only State API)

## 1. Objective & Core Principle

Maintain an accurate, off-cluster **live state store** of OpenShift Virtualization and core Kubernetes objects so diagnostic agents can inspect cluster state **without ever touching the cluster directly** (no kubeconfig, no Kubernetes API client, zero write privileges).

- **In-cluster:** OTel Collector pushes targeted `watch` + `pull` snapshots and `/readyz` heartbeats out to Kafka, while routing `Event`s and logs to Splunk.
- **Off-cluster:** A Kafka consumer maintains latest-known object state and cluster liveness in PostgreSQL (`JSONB`).
- **Agent boundary:** Agents query a bounded, read-only **State API / MCP Server** in front of PostgreSQL (alongside Splunk for logs/events and Prometheus for metrics).

---

## 2. End-to-End Architecture

```mermaid
flowchart LR
    subgraph Cluster["OpenShift Virtualization Cluster (Push-Only Egress)"]
        API["kube-apiserver"]
        OTel["OTel Collector (k8sobjectsreceiver + httpcheck + transform)"]
        Prom["Prometheus / kube-state-metrics / KubeVirt Metrics"]
        API -->|"watch + 30-60m pull"| OTel
        API -->|"/readyz every 30s"| OTel
    end

    subgraph Streaming["Messaging & Log Layer"]
        KafkaState["Kafka Topic: k8s.state (partitioned by object key)"]
        KafkaHB["Kafka Topic: k8s.heartbeat"]
        Splunk["Splunk (Logs & K8s Events)"]
    end

    OTel -->|"Stateful Objects (managedFields stripped)"| KafkaState
    OTel -->|"API Liveness Metric"| KafkaHB
    OTel -->|"K8s Events & Container Logs"| Splunk

    subgraph Backend["Off-Cluster State Backend"]
        Consumer["Kafka-to-DB Consumer + Stale Reaper"]
        PG[("PostgreSQL (k8s_objects JSONB + cluster_health)")]
        Consumer -->|"Conditional Upsert (uid + resourceVersion)"| PG
    end

    KafkaState --> Consumer
    KafkaHB --> Consumer

    subgraph Access["Agent Boundary (Zero Cluster Access)"]
        StateAPI["Read-Only State API / MCP Server"]
        Agent["Diagnostic Agent"]
        PG --> StateAPI
        StateAPI -->|"Bounded JSON + Freshness Flags"| Agent
        Splunk -->|"Events & Logs"| Agent
        Prom -->|"Metrics & Gauges"| Agent
    end
```

---

## 3. What Happens Under the Hood

### A. In-Cluster Collection (OTel Collector)
1. **Targeted `watch` (real-time push):**
   - Streams `ADDED`, `MODIFIED`, and `DELETED` events for selected resource kinds.
   - Every Kubernetes `watch` event contains the **complete object JSON** at that `resourceVersion` (not a partial diff), so downstream consumers do not need to merge partial patches.
2. **Targeted `pull` (every 30–60 minutes):**
   - Acts as an **anti-entropy safety net** to catch any `DELETED` events missed during collector restarts or `410 Gone` watch disconnects.
   - Replaces the heavy 15-minute full-cluster pull with a lower-frequency, filtered pull.
3. **OTel `transform` & routing:**
   - Strips `metadata.managedFields` (often 30–50% of payload size) before publishing to Kafka.
   - Routes Kubernetes `Event` objects to **Splunk** (time-series logs) rather than the live-state DB.
4. **API Liveness Heartbeat (`httpcheck` receiver):**
   - Polls `https://kubernetes.default.svc/readyz` every **30–60 seconds** and publishes `httpcheck.status` (`1` or `0`) to `k8s.heartbeat`.
   - Distinguishes *"no objects changed"* from *"`kube-apiserver` is down."*

### B. Kafka Partitioning
- Key every message in `k8s.state` by:
  ```text
  <cluster_id>/<apiVersion>/<kind>/<namespace>/<name>
  ```
  *(Use `""` or `_cluster` for cluster-scoped objects like `Node`, `PersistentVolume`, `ClusterOperator`.)*
- All `watch` and `pull` events for the same object land in the **same partition**, preserving per-object order.

### C. Kafka-to-PostgreSQL Consumer & Reconciliation
```mermaid
sequenceDiagram
    participant K as Kafka (k8s.state / k8s.heartbeat)
    participant C as Consumer + Reaper
    participant DB as PostgreSQL

    K->>C: Watch ADDED / MODIFIED or Pull snapshot
    C->>DB: Upsert WHERE incoming.uid != existing.uid OR incoming.resource_version >= existing.resource_version
    C->>DB: Always update last_seen_at = now()

    K->>C: Watch DELETED (matching uid)
    C->>DB: Soft delete (SET deleted_at = now())

    K->>C: Heartbeat (/readyz = 1 or 0)
    C->>DB: Update cluster_health (api_reachable, api_last_checked_at)

    Note over C,DB: Every 10 mins (Reaper Job)
    C->>DB: Check cluster_health.api_reachable = true
    C->>DB: Soft-delete rows where deleted_at IS NULL AND last_seen_at < now() - 90m
```

### D. Behavior During Failures & Outages
- **`kube-apiserver` (or `etcd`) is down:**
  - `k8sobjectsreceiver` cannot fetch updates; `httpcheck` flips `api_reachable = false`.
  - PostgreSQL retains the **last-known state** before the outage.
  - The **reaper job pauses** for that cluster so live objects are not falsely marked deleted during the outage.
  - The Read-Only State API returns `is_stale: true` so the agent knows not to treat pre-outage data as live.
  - OTel Collector continues shipping local node logs (`/var/log/pods`) and host metrics to Splunk/Kafka.
- **Worker node / `kube-controller-manager` / `virt-controller` is down (while `kube-apiserver` is UP):**
  - The pipeline continues working normally and captures `Node` `Ready=False/Unknown`, `Pod`/`VMI` transitions, and operator degradation.

---

## 4. What to Include vs. Exclude

| Action | Resource Kinds | Rationale |
|---|---|---|
| **Include in Live-State DB** | `Node`, `Pod`, `PodDisruptionBudget` | Compute health, scheduling, container states, eviction/drain blockers. |
| **Include in Live-State DB** | `VirtualMachine`, `VirtualMachineInstance`, `VirtualMachineInstanceMigration` | KubeVirt desired vs. running state, node placement, migration failures. |
| **Include in Live-State DB** | `DataVolume`, `PersistentVolumeClaim`, `PersistentVolume`, `VolumeAttachment`, `StorageClass` | CDI disk import/clone issues, pending PVCs, stuck volume attachments. |
| **Include in Live-State DB** | `ClusterOperator`, `MachineConfigPool`, `ClusterVersion`, `UpdateService` *(if OSUS deployed)* | OpenShift control-plane, MCO rollout/drain, and upgrade / `graph-update` status. |
| **Include in Live-State DB** | `Application`, `ApplicationSet`, `AppProject`, `ArgoCD`, `ConfigMap` *(scoped to `openshift-gitops` only)* | Argo CD sync/health/operationState, root-to-child tree, and `repo-server` / controller config (without exposing `Secret`s). |
| **Include in Live-State DB** | `Subscription`, `InstallPlan`, `ClusterServiceVersion`, `CatalogSource`, `CSIDriver` | OLM operator upgrade blockers (e.g., Trident, OpenShift GitOps) and active CSI driver checks. |
| **Include in Live-State DB** | `Deployment`, `StatefulSet`, `Job`, `ValidatingWebhookConfiguration`, `MutatingWebhookConfiguration` | GitOps pod rollouts (`repo-server`, `graph-update`), Argo CD sync hook `Job`s, and webhook sync blockers. |
| **Include (ACM Hub Profile)** | `ManifestWork`, `Policy`, `ConfigurationPolicy`, `Placement`, `PlacementBinding`, `PlacementDecision`, `GitOpsCluster`, `ManagedCluster`, `ManagedClusterAddon` | Hub-to-spoke ACM delivery, policy compliance/drift, and Argo CD cluster registration. |
| **Route to Splunk Only** | `Event`, container logs | Append-only time-series history, not current object state. |
| **Exclude Completely** | `Secret` | Security risk—never ship credentials into Kafka or the state DB. |
| **Exclude Completely** | `Lease`, `EndpointSlice`, `Endpoints`, generic `ConfigMap` *(outside `openshift-gitops`)* | Extreme watch churn or large low-value payloads. |

---

## 5. Architecture Comparison

### Splunk KV Store vs. PostgreSQL (`JSONB`)

| Dimension | Splunk KV Store | PostgreSQL (`JSONB`) |
|---|---|---|
| **Intended purpose** | Small/medium SPL lookup enrichment | Transactional operational state + JSON querying |
| **Write throughput** | Limited; replicates across Search Head Cluster | High; handles thousands of conditional upserts/sec |
| **Out-of-order protection** | No atomic `WHERE resource_version < incoming` | Native `ON CONFLICT ... DO UPDATE WHERE ...` |
| **Cross-object correlation** | Weak (`join` limits in SPL) | Native SQL joins (`VM -> VMI -> Pod -> Node -> PVC`) |
| **Verdict** | **Not recommended** for Kafka live state | **Recommended** primary live-state store |

### OTel Collector vs. Custom `SharedInformer`
- **Start with OTel Collector** (`k8sobjectsreceiver` + `httpcheck` + `transform`): zero custom in-cluster code to build/maintain, sufficient for most cluster sizes once `Lease`/`Event` are excluded and `pull` is moved to 30–60m.
- **Upgrade to a custom `SharedInformer` (`client-go`) later only if:** multi-cluster `pull` bursts saturate Kafka/DB, or you need immediate post-outage delete reconciliation (`410 Gone` relist) without waiting for a `pull` sweep.

---

## 6. Benefits & Shortcomings

### Benefits
- **Strict security boundary:** The diagnostic agent has zero cluster credentials, zero network path to `kube-apiserver`, and zero mutation capability.
- **Resilient to API outages:** PostgreSQL preserves last-known state and exposes `api_reachable` / `is_stale` flags.
- **Fast correlation:** Pre-joined SQL views (e.g., `get_vm_topology`, `get_node_context`) give agents complete context in one call without blowing up LLM token budgets.
- **Splunk stays fast:** Splunk handles logs and `Event`s where it excels, without KV Store replication overload.

### Shortcomings & Mitigations

| Shortcoming | Impact | Mitigation |
|---|---|---|
| **Only stores latest state** | No built-in SQL timeline of past Pod/VM transitions | Use Splunk for `Event`/log history, or add an append-only `k8s_object_history` table (24–72h TTL) triggered only when `resource_version` changes. |
| **Delete lag if `watch` misses an event** | Deleted object appears alive until next `pull` + reaper run | Keep `pull` at 30–60m for targeted resources; upgrade to `SharedInformer` if sub-minute delete accuracy is required after disconnects. |
| **Eventual consistency lag** | Sub-second to few-second delay between K8s and DB | Acceptable for diagnostics; expose `last_seen_at` in every API response. |
| **Collector outage blinds state** | If OTel Collector dies, DB stops updating | Run Collector with resource guarantees/alerts; mark cluster `stale` if `now() - api_last_checked_at > 2m`. |

---

## 7. Reference PostgreSQL Schema

```sql
CREATE TABLE cluster_health (
    cluster_id           TEXT PRIMARY KEY,
    api_reachable        BOOLEAN NOT NULL DEFAULT FALSE,
    api_last_checked_at  TIMESTAMPTZ,
    last_object_event_at TIMESTAMPTZ,
    last_pull_at         TIMESTAMPTZ,
    updated_at           TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE k8s_objects (
    cluster_id        TEXT NOT NULL,
    api_version       TEXT NOT NULL,
    kind              TEXT NOT NULL,
    namespace         TEXT NOT NULL DEFAULT '',
    name              TEXT NOT NULL,
    uid               TEXT NOT NULL,
    resource_version  BIGINT NOT NULL,
    phase             TEXT,
    node_name         TEXT,
    labels            JSONB NOT NULL DEFAULT '{}'::jsonb,
    raw_object        JSONB NOT NULL,
    last_seen_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    deleted_at        TIMESTAMPTZ,
    PRIMARY KEY (cluster_id, kind, namespace, name)
);

CREATE INDEX idx_k8s_objects_kind_active
    ON k8s_objects (cluster_id, kind)
    WHERE deleted_at IS NULL;

CREATE INDEX idx_k8s_objects_node
    ON k8s_objects (cluster_id, node_name)
    WHERE deleted_at IS NULL AND node_name IS NOT NULL;

CREATE INDEX idx_k8s_objects_labels
    ON k8s_objects USING GIN (labels);
```

*(Note: If a cluster uses non-numeric `resourceVersion` strings across APIs, store `resource_version` as `TEXT` or compare `(uid, resource_version::bigint)` safely inside the consumer.)*

---

## 8. Phased Implementation Plan

### Phase 1: OTel Collector & Kafka Pipeline
1. Update `k8sobjectsreceiver` config to **targeted resources only** (`watch` + `30–60m pull`).
2. Add OTel `transform` processor to drop `metadata.managedFields` and filter out `Secret`, `Lease`, and `EndpointSlice`.
3. Route `Event`s to Splunk; route stateful objects to Kafka topic `k8s.state` keyed by `<cluster_id>/<apiVersion>/<kind>/<namespace>/<name>`.
4. Add `httpcheck` receiver polling `https://kubernetes.default.svc/readyz` every `30s` → Kafka topic `k8s.heartbeat`.

### Phase 2: PostgreSQL & Consumer Service
1. Deploy PostgreSQL schema (`cluster_health`, `k8s_objects`, optional `k8s_object_history`).
2. Implement Kafka consumer (Python/`psycopg` or Go) with batched conditional upserts (`uid` / `resource_version` guard), `Watch DELETED` soft deletes, and `cluster_health` updates.
3. Add the 10-minute **stale reaper** job gated on `api_reachable = true` and `now() - api_last_checked_at < 2m`.
4. Add a daily purge job to hard-delete rows where `deleted_at < now() - interval '24 hours'`.

### Phase 3: Read-Only State API / MCP Server
1. Build a read-only service (FastAPI/Go + MCP tool definitions) using a **read-only PostgreSQL role** (`SELECT` only).
2. Implement bounded endpoints/tools:
   - `get_cluster_health(cluster_id)`
   - `get_object(cluster_id, kind, namespace, name)`
   - `list_objects(cluster_id, kind, namespace, phase, node_name, label_selector, limit<=50)`
   - `get_vm_topology(cluster_id, namespace, vm_name)`
   - `get_node_context(cluster_id, node_name)`
3. Include `{ api_reachable, is_stale, last_seen_at }` in every response envelope.

### Phase 4: Agent Integration & Chaos Verification
1. Configure the diagnostic agent to call `get_cluster_health` before drawing conclusions.
2. **Test failure modes before production:**
   - **Out-of-order test:** Replay an older `pull` message after a newer `watch` update and verify `resource_version` prevents regression.
   - **Missed-delete test:** Drop a `Watch DELETED` message and verify the next `pull` + reaper marks `deleted_at`.
   - **API outage test:** Block `/readyz` and verify `api_reachable = false`, `is_stale = true`, and that the reaper does **not** wipe live objects.

---

## 9. Kafka-to-PostgreSQL Go Consumer (`systemd` Single Binary) Specification

This section serves as the implementation reference for the standalone Go consumer (`services/k8s-state-ingestor/`), designed to run as a `systemd` service directly on the PostgreSQL host with **30-minute `pull` + `watch`**.

### A. Tech Stack & Deployment Model
- **Language & Build:** Go 1.22+, `CGO_ENABLED=0` static binary (no `librdkafka` or C dependencies).
- **Kafka Client:** `github.com/twmb/franz-go` (`kgo`) with TLS/SASL support and `kgo.DisableAutoCommit()`.
- **PostgreSQL Driver:** `github.com/jackc/pgx/v5` (`pgxpool`) connecting over `localhost` or Unix socket (`max_conns: 6`).
- **Host Isolation (`systemd`):**
  - Run as non-root `k8s-state` user.
  - Set `MemoryMax=512M`, `GOMEMLIMIT=400MiB`, `CPUQuota=150%`, `TimeoutStopSec=30s` so Kafka spikes cannot starve PostgreSQL.
  - Expose `/healthz` and `/metrics` on `127.0.0.1:9102`.

### B. Binary & Package Layout
```text
services/k8s-state-ingestor/
├── cmd/k8s-state/main.go          # CLI ("ingest", "migrate"), reaper ticker, HTTP /healthz & /metrics
├── internal/
│   ├── config/config.go           # YAML + env (POSTGRES_DSN, KAFKA_SASL_PASSWORD) config
│   ├── parser/otel.go             # OTLP JSON parser for k8sobjectsreceiver & httpcheck
│   ├── store/postgres.go          # pgxpool batch UNNEST upsert, soft-delete, cluster_health, reaper
│   └── ingestor/ingestor.go       # franz-go micro-batch poll loop, retry backoff, DLQ
├── migrations/001_init.sql        # cluster_health + k8s_objects DDL
└── deploy/
    ├── config.example.yaml
    └── k8s-state-ingestor.service
```

### C. Consumer Processing Rules
1. **Micro-Batching:** Poll up to **500 records** or **500ms** (`batch_max_wait`), whichever comes first.
2. **In-Memory Batch Deduplication:** Before hitting PostgreSQL, deduplicate records within the batch by `(cluster_id, kind, namespace, name)`, keeping the highest `resource_version` (or newer `uid` if recreated; prefer `DELETED` at equal `resource_version`). This prevents `ON CONFLICT DO UPDATE command cannot affect row a second time` errors.
3. **Single-Transaction Apply, Burst Protection & Offset Commit:**
   - **In-memory `(uid, resourceVersion)` pull cache:** Skip unchanged `pull` objects already written within `min_seen_refresh_interval` (`15m`) before hitting PostgreSQL, while still updating `cluster_health.last_pull_at`.
   - **SQL-level skip guard:** `ON CONFLICT DO UPDATE ... WHERE` skips row writes when `uid` matches, `resource_version` has not increased, `deleted_at IS NULL`, and `last_seen_at` is within `15m`.
   - **Batch pacing:** Apply `min_batch_interval` (`50ms`) after full batches so 150-cluster `pull` bursts drain smoothly without starving `k8s-state-api` reads.
   - Execute batch `UNNEST` upsert, batch `UNNEST` soft-delete, and `cluster_health` timestamp/heartbeat updates in **one PostgreSQL transaction**.
   - Call `CommitRecords` **only after** `COMMIT` succeeds.
   - On PostgreSQL errors, retry with exponential backoff (`1s` → `30s`) without committing Kafka offsets.
4. **Dead-Letter Queue (DLQ):** On JSON/schema parse errors, publish the raw message + error metadata to `k8s.state.dlq` and continue rather than crash-looping.
5. **Reaper Cadence (Tuned for 30m `pull` + Backlog Safety):**
   - Run every **10 minutes** in a background goroutine.
   - Soft-delete (`deleted_at = NOW()`) rows where `deleted_at IS NULL AND last_seen_at < NOW() - 90m` (`3x` the 30m pull interval) **only** when `cluster_health.api_reachable = TRUE`, `api_last_checked_at > NOW() - 3m`, and `last_object_event_at > NOW() - 45m` (pauses reaping automatically while catching up on a multi-hour Kafka backlog).
   - Hard-delete (`DELETE`) rows where `deleted_at < NOW() - 24h`.

### D. OTLP JSON Parsing & Schema Checklist
When validating against live Kafka messages from `otelcol-contrib`:
- **Kafka exporter encoding:** Confirm the OTel Collector Kafka exporter uses `otlp_json` (if `otlp_proto` is used, switch exporter to `otlp_json` or add Protobuf unmarshaling).
- **Body format:** Support both `kvlistValue` (native structured OTLP log body) and `stringValue` (JSON string) in `logRecords[].body`.
- **Watch vs. Pull:**
  - `watch` events wrap `{"type": "ADDED"|"MODIFIED"|"DELETED", "object": {...}}` (or carry `k8s.event.type` in `logRecord.attributes`). Ignore `BOOKMARK` and `ERROR`.
  - `pull` events emit the Kubernetes object directly (`isPull = true`), updating `cluster_health.last_pull_at`.
- **Cluster ID:** Read from `resource.attributes` (`k8s.cluster.name`, `cluster_id`, or `openshift.cluster.id`), falling back to `ingest.default_cluster`.
- **Payload hygiene:** Strip `metadata.managedFields` in `parser` even if OTel `transform` missed it, and extract `phase`, `node_name`, and `labels` for indexed queries.

---

## 10. PostgreSQL Table Examples & Query Patterns

### A. Example Data Layout

#### `cluster_health` (1 row per cluster)
| cluster_id | api_reachable | api_last_checked_at | last_object_event_at | last_pull_at |
|---|---|---|---|---|
| `ocp-virt-01` | `true` | `2026-12-05 19:20:05Z` | `2026-12-05 19:20:03Z` | `2026-12-05 19:00:12Z` |
| `ocp-virt-02` | `false` | `2026-12-05 19:19:50Z` | `2026-12-05 19:14:10Z` | `2026-12-05 18:55:00Z` |

#### `k8s_objects` (1 row per active or recently soft-deleted object)
| cluster_id | kind | namespace | name | uid | resource_version | phase | node_name | labels (JSONB) | last_seen_at | deleted_at |
|---|---|---|---|---|---|---|---|---|---|---|
| `ocp-virt-01` | `VirtualMachineInstance` | `prod-vms` | `db-vm-01` | `a1b2...` | `9845120` | `Running` | `worker-03` | `{"app":"db"}` | `19:20:01Z` | `NULL` |
| `ocp-virt-01` | `Pod` | `prod-vms` | `virt-launcher-db-vm-01-x9k` | `c3d4...` | `9845118` | `Running` | `worker-03` | `{"vm.kubevirt.io/name":"db-vm-01"}` | `19:19:58Z` | `NULL` |
| `ocp-virt-01` | `Node` | `""` | `worker-03` | `e5f6...` | `9845001` | `Ready=True` | `worker-03` | `{"node-role.kubernetes.io/worker":""}` | `19:19:40Z` | `NULL` |

*(Note: `namespace` is `""` for cluster-scoped objects such as `Node`, `PersistentVolume`, and `ClusterOperator`.)*

### B. Common Query Patterns

#### 1. Cluster Freshness Check
```sql
SELECT
    cluster_id,
    api_reachable,
    api_last_checked_at,
    (NOT api_reachable OR api_last_checked_at < NOW() - INTERVAL '3 minutes') AS is_stale
FROM cluster_health
WHERE cluster_id = $1;
```

#### 2. Bounded List of Non-Running Objects (with GIN Label Filter)
```sql
SELECT kind, namespace, name, phase, node_name, last_seen_at,
       raw_object->'status'->'conditions' AS conditions
FROM k8s_objects
WHERE cluster_id = $1
  AND kind = $2
  AND deleted_at IS NULL
  AND phase <> 'Running'
  AND labels @> $3::jsonb
ORDER BY last_seen_at DESC
LIMIT 50;
```

#### 3. KubeVirt VM Topology Join (`VM → VMI → virt-launcher Pod → Node`)
```sql
WITH vmi AS (
    SELECT namespace, name, node_name, phase, raw_object, last_seen_at
    FROM k8s_objects
    WHERE cluster_id = $1 AND kind = 'VirtualMachineInstance'
      AND namespace = $2 AND name = $3 AND deleted_at IS NULL
)
SELECT
    o.kind, o.name, o.phase, o.node_name, o.last_seen_at,
    o.raw_object->'status' AS status
FROM k8s_objects o
JOIN vmi ON o.cluster_id = $1 AND o.deleted_at IS NULL
WHERE
    (o.kind = 'VirtualMachine' AND o.namespace = vmi.namespace AND o.name = vmi.name)
 OR (o.kind = 'VirtualMachineInstance' AND o.namespace = vmi.namespace AND o.name = vmi.name)
 OR (o.kind = 'Pod' AND o.namespace = vmi.namespace AND o.labels->>'vm.kubevirt.io/name' = vmi.name)
 OR (o.kind = 'Node' AND o.name = vmi.node_name);
```

#### 4. Node Drain / Eviction Context (`Node → Pods on Node → PDBs`)
```sql
SELECT kind, namespace, name, phase,
       raw_object->'status' AS status
FROM k8s_objects
WHERE cluster_id = $1
  AND deleted_at IS NULL
  AND (
      (kind = 'Node' AND name = $2)
   OR (kind = 'Pod' AND node_name = $2)
   OR (kind = 'PodDisruptionBudget')
  )
LIMIT 100;
```

---

## 11. Read-Only State API Microservice & Design Patterns

Keep the **Read API (`k8s-state-api`)** separate from the ingestor, connecting to PostgreSQL with a **`SELECT`-only role** (`k8s_state_reader`).

### Design Patterns Used
1. **CQRS (Command Query Responsibility Segregation):**
   - **Write side (`k8s-state-ingestor`):** Kafka → PostgreSQL (`k8s_state_writer`), optimized for micro-batch throughput and `resourceVersion` ordering.
   - **Read side (`k8s-state-api`):** PostgreSQL → Agent/UI (`k8s_state_reader`), optimized for indexed lookups, joins, and bounded JSON projections.
2. **Facade / BFF (Backend-for-Frontend):**
   - Expose 5–6 domain-focused endpoints (mapping 1:1 to MCP tools) rather than generic SQL or a `kube-apiserver` proxy:
     - `GET /v1/clusters/{cluster}/health`
     - `GET /v1/clusters/{cluster}/objects/{kind}/{namespace}/{name}`
     - `GET /v1/clusters/{cluster}/objects/{kind}` *(clamped `limit <= 50`)*
     - `GET /v1/clusters/{cluster}/vms/{namespace}/{name}/topology`
     - `GET /v1/clusters/{cluster}/nodes/{name}/context`
3. **Repository + Read-Model Projection + Freshness Envelope:**
   - Project `raw_object` down to diagnostic fields (`metadata`, `status`, key `spec` fields) to protect LLM context windows.
   - Wrap every response in a standard freshness envelope:
     ```json
     {
       "cluster_id": "ocp-virt-01",
       "api_reachable": true,
       "is_stale": false,
       "last_heartbeat_at": "2026-12-05T19:20:05Z",
       "data": {}
     }
     ```

### Suggested Package Layout (`k8s-state-api`)
```text
cmd/k8s-state-api/main.go        # HTTP / MCP server, graceful shutdown, /healthz
internal/api/handlers.go         # Input validation, freshness envelope, limit clamping
internal/api/repository.go       # Read-only SQL queries (cluster_health + k8s_objects joins)
internal/api/models.go           # Projected DTOs (VMTopology, NodeContext, ObjectSummary)
```

---

## 12. End-to-End Propagation Latency Breakdown

For a live cluster change (e.g., a `Deployment` scaling from `2 → 1` Pods):

| Stage | Typical Latency | Notes |
|---|---|---|
| 1. `kube-apiserver` → OTel Collector (`watch`) | **50–200 ms** | Watch is an open HTTP/2 stream notified immediately by etcd. |
| 2. OTel Collector `batch` processor | **200 ms – 1 s** | Controlled by `batch.timeout` in Collector config. |
| 3. Kafka broker → Go Consumer poll | **20–100 ms** | Network + Kafka fetch. |
| 4. Consumer micro-batch + Postgres `COMMIT` | **10–500 ms** | Up to `batch_max_wait` (`500ms`) on quiet clusters; `< 50ms` under load. |
| **Total (Normal `watch` path)** | **~0.5 – 2.5 seconds** | |

- **Scale-down lifecycle (`2 → 1`):** `k8s_objects` reflects `Terminating` (`Watch MODIFIED` with `deletionTimestamp`) within **~1–2s**, and sets `deleted_at` (`Watch DELETED`) **~1–2s** after `terminationGracePeriodSeconds` completes and Kubernetes removes the Pod.
- **Worst-case missed delete:** If `watch` disconnects right as a `DELETED` event fires, the `30m pull` + `90m` reaper catches it within **up to 90 minutes**.
- **Low-latency tuning:** To drop normal latency under `~500ms`, set OTel Collector `batch.timeout: 200ms` and `ingest.batch_max_wait: 100ms–200ms`.

---

## 13. Agent-Ready Output Projection (`k8s-state-api`)

Returning raw `raw_object->'status'` directly is too noisy for an LLM agent (for example, `Node.status.images` alone can add 10–30 KB of irrelevant image lists). The Read API should project and summarize fields deterministically:

1. **Strip High-Noise Fields:** Drop `Node.status.images`, `status.volumesInUse` (unless diagnosing storage), and unneeded `metadata.annotations`.
2. **Extract Deterministic Diagnostic Signals:**
   - **Pod:** `waiting_reason` (`ImagePullBackOff`, `CrashLoopBackOff`), `last_exit_code` / `terminated_reason` (`OOMKilled`), `unready_containers`.
   - **Node:** `ready` (`True`/`False`/`Unknown`), active `pressure_conditions` (`MemoryPressure`, `DiskPressure`, `PIDPressure`), `unschedulable` / taints.
   - **PDB:** `blocks_eviction: (disruptionsAllowed == 0)`.
   - **VMI / Migration:** `phase`, `migration_phase`, `unhealthy_conditions` (only conditions where `status != "True"` or degraded).
3. **Pair State with Splunk `Event`s:** PostgreSQL (`k8s_objects`) provides **what** is stuck; Splunk `Event`s provide **why** (e.g., `0/6 nodes are available: Insufficient memory`).

### Example Projected Response (`get_vm_topology`)
```json
{
  "cluster_id": "ocp-virt-01",
  "api_reachable": true,
  "is_stale": false,
  "stale_reason": null,
  "last_heartbeat_at": "2026-12-05T19:20:05Z",
  "data": {
    "vm": {
      "namespace": "prod-vms",
      "name": "db-vm-01",
      "printable_status": "Starting",
      "last_seen_at": "2026-12-05T19:20:01Z"
    },
    "vmi": {
      "phase": "Scheduling",
      "node_name": null,
      "unhealthy_conditions": [
        { "type": "Ready", "status": "False", "reason": "PodCondition", "message": "Pod is Pending" }
      ]
    },
    "pod": {
      "name": "virt-launcher-db-vm-01-x9k",
      "phase": "Pending",
      "unhealthy_conditions": [
        { "type": "PodScheduled", "status": "False", "reason": "Unschedulable", "message": "0/6 nodes are available: 6 Insufficient memory." }
      ],
      "waiting_containers": []
    },
    "pvcs": [
      { "name": "db-vm-01-rootdisk", "phase": "Bound", "storage_class": "ocs-storagecluster-ceph-rbd" }
    ],
    "node": null
  }
}
```

---

## 14. Fallback Strategies for Stale Data

When `is_stale = true` or `last_seen_at` is old, `k8s-state-api` and the diagnostic agent classify the cause from `cluster_health` without giving the agent direct cluster access:

| `cluster_health` Signal | `stale_reason` | Root Cause |
|---|---|---|
| `api_reachable = false` *(heartbeat recent)* | `API_UNREACHABLE` | `kube-apiserver` or `etcd` is down/unreachable on the cluster. |
| `api_last_checked_at > 3m` old **or** `last_pull_at > 45m` old | `PIPELINE_STALE` | OTel Collector died, Kafka consumer lagged, or cluster egress broke. |

### 3-Tier Fallback Flow

1. **Fallback 1 — Pivot to Independent Off-Cluster Telemetry (Prometheus & Splunk):**
   - **Prometheus / Thanos (`kube-state-metrics`, KubeVirt metrics, `up` metrics):** Runs on an independent scrape/remote-write path; confirms whether `kube-apiserver` is up and provides current `Pod`/`VMI`/`Node` phase gauges during OTel/Kafka lag.
   - **Splunk (Node/Container logs):** OTel DaemonSet continues shipping `/var/log/pods` and host logs even when `kube-apiserver` is down, exposing `etcd`, `kube-apiserver`, `kubelet`, or `OVN` errors.
2. **Fallback 2 — Fail-Safe / Degraded Agent Output (Never Treat Stale State as Live):**
   - **If `API_UNREACHABLE`:** Pivot diagnosis to *"Control Plane / API Server Unreachable"*, treat `k8s_objects` strictly as **last-known pre-outage context**, and escalate rather than issuing normal workload remediation.
   - **If `PIPELINE_STALE`:** Emit a telemetry-stale warning/stop reason, cross-check Prometheus/Splunk, and instruct the operator to check OTel Collector and `k8s_state_messages_consumed_total` / Kafka consumer lag.
3. **Fallback 3 — Optional Read-Only API Proxy (Only If Inbound Cluster Access Is Permitted):**
   - If the cluster is strictly push-only (zero inbound connections), **omit this tier** and stop at Fallbacks 1 & 2.
   - If `k8s-state-api` is permitted a restricted read-only ServiceAccount (while the **agent** still has zero cluster access), on `PIPELINE_STALE` it may perform a rate-limited, single-object `GET` (never `Secret`s, never unbounded `LIST`), refresh the row in PostgreSQL, and return it to the agent.

---

## 15. Production-Readiness Checklist (150+ Regulated Clusters)

Before rolling out across 150+ OpenShift clusters in banking/healthcare environments, complete these remaining items:

1. **In-Cluster OTel Collector Manifests & RBAC:**
   - Deploy `k8sobjectsreceiver` + `httpcheck` (`/readyz` every `30s`) in a dedicated OpenShift OTel Operator `OpenTelemetryCollector` CR with **`mode: deployment` (`replicas: 1`)** — **never** in the node-level `DaemonSet` (which would multiply `watch`/`LIST` traffic and Kafka messages by node count).
   - Configure `watch` + `30–60m pull` on targeted kinds only (**no `secrets`**, `ConfigMap`s scoped only to `openshift-gitops`, and use `60m` pull for low-churn static CRDs). Separate **Hub** (ACM CRDs, sized e.g. `1–2 GiB`) vs. **Spoke** profiles, and only include optional CRDs (`tridentorchestrators`, `updateservices`) where installed.
   - Add `transform` processor to drop `metadata.managedFields` and **`spec.containers[].env[].value`** on `Pod`s (preventing plain env-var secret leakage; read non-secret `repo-server` env config from the `ArgoCD` CR and `openshift-gitops` `ConfigMap`s instead).
   - Export with `encoding: otlp_json` and partition key `<cluster_id>/<apiVersion>/<kind>/<namespace>/<name>`. (Consumer-side `seenCache`, SQL `WHERE` skip, and `min_batch_interval` absorb simultaneous 150-cluster `30m pull` bursts without requiring cluster-side pull jittering.)
2. **Kafka Topic Sizing:**
   - `k8s.state`: 24–48 partitions, 24h retention.
   - `k8s.heartbeat`: 6–12 partitions, 1h retention.
   - `k8s.state.dlq`: 6 partitions, 7d retention.
3. **OTLP Payload Verification & Tests:**
   - Capture one real `pull`, `watch`, and `httpcheck` JSON message from `otelcol-contrib` and verify `internal/parser/otel.go` against it.
   - Run `go mod tidy`, `go build`, unit tests for `parser` / `deduplicateEvents`, and outage chaos tests.
4. **Governance & Audit Controls:**
   - **Skip Fallback 3** (live cluster proxy) in strict PCI/HIPAA zones to preserve 100% push-only egress from clusters.
   - Enforce TLS/mTLS across OTel → Kafka → Ingestor and `k8s-state-api` → PostgreSQL.
   - Emit Prometheus alerts on `k8s_state_db_errors_total`, `k8s_state_dlq_published_total`, Kafka consumer lag, and stale clusters.

---

## 16. Hardened Standalone PostgreSQL VM Checklist

When running PostgreSQL and the `k8s-state-ingestor` `systemd` service on the same hardened standalone VM across 150+ clusters:

### A. Table Bloat, `autovacuum` & WAL Tuning
Because `watch` updates and 30-minute `last_seen_at` refreshes generate frequent row updates:
```sql
ALTER TABLE k8s_objects SET (
    fillfactor = 80,
    autovacuum_vacuum_scale_factor = 0.02,
    autovacuum_analyze_scale_factor = 0.01,
    autovacuum_vacuum_cost_limit = 1000
);
```
- **Storage & WAL:** Place `data` and `pg_wal` on fast SSD/NVMe; set `max_wal_size = 4GB` (or `8GB`), `checkpoint_completion_target = 0.9`. Keep `synchronous_commit = on` for strict durability (or `off` only if <1s replay from Kafka on sudden power loss is acceptable).
- **Memory & Connections:** Set `shared_buffers = 25%` of VM RAM (leaving headroom for OS page cache and `k8s-state-ingestor`'s `MemoryMax=512M`), `effective_cache_size = 60%` of RAM, `work_mem = 16MB–32MB`, `max_connections = 100`.
- **Query Observability:** Enable `pg_stat_statements` to monitor slow JSONB/join queries from `k8s-state-api`.

### B. Least-Privilege Roles & `pg_hba.conf` Hardening
```sql
-- Ingestor role (local systemd service only)
CREATE ROLE k8s_state_writer LOGIN PASSWORD '...';
GRANT SELECT, INSERT, UPDATE, DELETE ON k8s_objects, cluster_health TO k8s_state_writer;

-- Read API role (remote k8s-state-api only)
CREATE ROLE k8s_state_reader LOGIN PASSWORD '...';
GRANT SELECT ON k8s_objects, cluster_health TO k8s_state_reader;
```
- **`pg_hba.conf`:**
  - `local` / `127.0.0.1/32`: allow `k8s_state_writer` with `scram-sha-256` (never `trust`).
  - `hostssl`: allow `k8s_state_reader` **only** from the `k8s-state-api` subnet with `scram-sha-256` (or `cert` mTLS).
- **Disk & Backups:** Enable full-disk encryption (LUKS) and automated encrypted base backups + WAL archiving (`pgBackRest` or `WAL-G`). Because Kafka buffers 24h of events, short VM reboots/maintenance windows recover automatically without data loss.

---

## 17. Implementation Plan for `k8s-state-api`

Build `k8s-state-api` as a stateless Go HTTP/MCP service (can live at `cmd/k8s-state-api` in `services/k8s-state-ingestor/` to share models/config) connecting to PostgreSQL as `k8s_state_reader`:

1. **Phase 1 — Repository & SQL Layer (`internal/api/repository.go`):**
   - Implement `pgxpool` queries (`MaxConns = 15–20`, `statement_timeout = 5s`):
     - `GetClusterHealth(clusterID)`
     - `GetObject(clusterID, kind, namespace, name)`
     - `ListObjects(clusterID, kind, filters, limit<=50)`
     - `GetVMTopology(clusterID, namespace, name)`
     - `GetNodeContext(clusterID, nodeName)`
2. **Phase 2 — DTO Projection & Freshness Envelope (`internal/api/models.go`):**
   - Strip `Node.status.images` and noisy annotations; extract `waiting_reason`, `last_exit_code`, `unhealthy_conditions`, and `blocks_eviction`.
   - Wrap every response with `{ cluster_id, api_reachable, is_stale, stale_reason, last_heartbeat_at, data }`.
3. **Phase 3 — Security, Audit & Rate Limiting (`internal/api/handlers.go`):**
   - Enforce caller authentication (mTLS or JWT) and optional per-caller `cluster_id` allowlist.
   - Clamp `limit <= 50` and enforce per-caller rate limits.
   - Emit structured JSON audit logs (`caller`, `cluster_id`, `endpoint`, `kind`, `namespace`, `name`, `status`, `latency_ms`) to Splunk/SIEM.
4. **Phase 4 — Verification:**
   - Unit-test DTO projections against real `Pod`, `Node`, `PDB`, `VirtualMachine`, `VirtualMachineInstance`, and `DataVolume` JSON fixtures.
   - Integration-test `is_stale` / `stale_reason` transitions (`API_UNREACHABLE` vs `PIPELINE_STALE`).

---

## 18. Maintenance Downtime & Kafka Backlog Replay Behavior

When `k8s-state-ingestor` is stopped for maintenance (e.g., **5–6 hours**, `12:00 → 18:00`) while all 150+ clusters continue publishing:

```text
Topic offsets:
[ 0 ...... 1,000,000 ]  [ 1,000,001 .................. 3,000,000 ]
  ▲ Already processed     ▲ Arrived during 6h downtime (12:00 -> 18:00)
    before 12:00 stop       Consumer resumes HERE at 1,000,001 and
                            replays forward from 12:00 -> 18:00
```

1. **During Downtime (`12:00 → 18:00`):**
   - `k8s.state` (`24h` retention) buffers all missed `watch` and `30m pull` messages safely at the consumer group's last committed offset (`1,000,000`).
   - `k8s.heartbeat` (`1h` retention) expires older pings, keeping only the latest 1 hour of `/readyz` checks.
   - `k8s-state-api` marks clusters `is_stale = true` (`PIPELINE_STALE`) after 3 minutes, and the diagnostic agent pivots to Fallbacks 1 & 2 (Prometheus + Splunk).
   - Ensure Kafka broker `offsets.retention.minutes` exceeds the maintenance window (Kafka default is 7 days).
2. **On Restart (`18:00`):**
   - `franz-go` resumes at offset `1,000,001`—it **never** re-reads messages from before `12:00`, and replays `12:00 → 18:00` chronologically per object partition.
   - `deduplicateEvents()` collapses repeated updates within each 500-record batch, `seenCache` warms back up, and `min_batch_interval` (`50ms`) drains the backlog smoothly without starving `k8s-state-api` reads.
3. **Reaper Protection During Catch-Up:**
   - Because `k8s.heartbeat` (`1h`) catches up to `NOW()` before a 6-hour `k8s.state` backlog finishes replaying, `RunReaper` requires `c.last_object_event_at > NOW() - (staleAfter / 2)` (`45m`). This keeps the reaper paused until `k8s.state` reaches within 45 minutes of real time.

---

## 19. Identified Diagnostic Context Gaps & How to Fill Them

While **Prometheus MCP + Splunk MCP (container logs) + PostgreSQL (`k8s_objects`) MCP** covers ~85–90% of Day 2 diagnostics, the following 5 gaps must be closed for complete OpenShift Virtualization SRE coverage:

| # | Gap | Impact on Diagnosis | How to Fill It |
|---|---|---|---|
| 1 | **Host/Kernel Logs & K8s `Event`s** | Container logs alone miss `kubelet`, `crio`, `ovs-vswitchd`, `multipathd`/`iscsid`, kernel OOM/hardware errors, and scheduler `Event`s (`Unschedulable`, `FailedAttachVolume`). | 1. Ensure the OTel Collector DaemonSet ships host `journald` / `/var/log/messages` (`kubelet`, `crio`, `ovs-vswitchd`, `dmesg`) to Splunk.<br>2. Verify `k8sobjectsreceiver` is actively routing Kubernetes `Event` objects to Splunk. |
| 2 | **Missing CNV, Networking & Storage CRDs** | `Pod`/`VMI` state alone cannot diagnose secondary NIC/VLAN/SR-IOV failures, CSI attach limits, or bare-metal node provisioning issues. | Add to `k8sobjectsreceiver` (`watch` + `30m pull`) and `k8s-state-api`: `CSINode`, `NetworkAttachmentDefinition`, `NodeNetworkState`, `NodeNetworkConfigurationPolicy`, `HyperConverged`, `VolumeSnapshot`, `Machine`, `MachineSet`. |
| 3 | **Change & Transition History** | `k8s_objects` stores only the latest state; the agent cannot see *what* changed or *who* triggered a change right before an outage. | 1. Add an append-only `k8s_object_history` table (24–72h TTL, written only when `resource_version` changes).<br>2. Ship `kube-apiserver` audit logs to Splunk.<br>3. Expose read-only recent AAP/ArgoCD job & sync history to the agent. |
| 4 | **Unbounded Raw MCP Queries** | Raw SQL against `k8s_objects` (`raw_object` / `Node.status.images`) or unbounded SPL searches overflow LLM context windows and time out. | Expose only the projected, bounded `k8s-state-api` MCP tools (`get_cluster_health`, `get_vm_topology`, `get_node_context`, `list_objects` with `limit <= 50`) and enforce time-bounded, `head`-limited SPL templates in Splunk MCP. |
| 5 | **Org Policy & Runbook Context** | Telemetry shows *what* is happening, not your organization's rules (85% headroom cap, affinity rules, AAP playbook allowlists, maintenance windows). | Keep domain policies and procedures in `skills/*/SKILL.md` + `references/`, and persist verified root-cause/remediation pairs in `PostgresStore`. |
| 6 | **GitOps / ACM Upgrade Evidence (`gitops-standards-repo-template`)** | Compute/CNV state alone cannot trace Hub ACM -> Root -> Child Argo CD failures, `repo-server` render drift, or safe operator removal (e.g., Trident). | Add Argo CD, ACM Hub, OLM, and scoped `openshift-gitops` `ConfigMap`s to `k8sobjectsreceiver` (`mode: deployment`, `replicas: 1`) plus read-only Git repo and Argo CD diff MCP access (see [ARGOCD_ACM_AAP_AGENT_RESEARCH.md](./ARGOCD_ACM_AAP_AGENT_RESEARCH.md)). |

### Implementation Order to Close the Gaps
1. **Splunk Ingestion (Quickest Win):** Confirm `Event`s and node `journald` + `kube-apiserver` audit logs are indexed in Splunk, and add saved/bounded SPL templates to Splunk MCP.
2. **OTel Collector & Schema:** Add `CSINode`, `NetworkAttachmentDefinition`, `NodeNetworkState`, `NodeNetworkConfigurationPolicy`, `HyperConverged`, `VolumeSnapshot`, `Machine`, and `MachineSet` to `k8sobjectsreceiver`, and add the `k8s_object_history` table (with a 48h retention purge) in PostgreSQL.
3. **MCP Facade (`k8s-state-api`):** Ensure the Postgres MCP calls `k8s-state-api` projected endpoints rather than raw SQL, and add a `get_recent_changes(cluster_id, kind, namespace, name, window)` tool backed by `k8s_object_history`.
4. **Skills & Automation History:** Wire `SKILL.md` runbooks (`node-failure-capacity`, `vm-migration-triage`, `aap-remediation`) and a read-only AAP/ArgoCD recent-runs lookup into the agent workflow.

### Proactive Triggers & Remaining Visibility Boundary
* **Proactive Activation:** Telemetry and MCPs alone do not trigger investigations. Pair the pipeline with Alertmanager/Prometheus webhooks and scheduled sweeps (e.g., periodic `node-failure-capacity` and cluster health checks) so `run_team_workflow` runs automatically before outages escalate.
* **Remaining ~5% Visibility Boundary (By Design):** Because the agent has zero direct cluster or guest access, two layers remain outside its visibility unless explicitly forwarded:
  1. **VM Guest-OS Internals** (guest kernel panics, guest disk full, guest application crashes)—unless guest logs/metrics or `virt-launcher` serial console logs are shipped to Splunk.
  2. **External Physical Infrastructure** (ToR switch/BGP/VLAN issues, external SAN array hardware faults, external DNS/NTP/AD)—though downstream symptoms will still appear in host `dmesg`, `ovs-vswitchd`, and CSI driver logs for escalation.
