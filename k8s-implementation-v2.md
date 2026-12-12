# Off-Cluster Live State Pipeline (OTel Collector → Kafka → PostgreSQL → Read-Only State API)

**Revision 2.** Supersedes the original plan. See Section 0 for what changed and why.

---

## 0. Revision Log

| # | Area | Original | Revised |
|---|---|---|---|
| R1 | Durability | `synchronous_commit = off` allowed | `synchronous_commit = on` required. Offsets commit only after a durable `COMMIT`. |
| R2 | Deletion detection | Time-based reaper (`last_seen_at < now() - 90m`) | Run-based reconciliation. A complete LIST run proves absence. Time-based reaper removed. |
| R3 | Reaper gating | `last_object_event_at` (pauses on quiet clusters) | Gated on consumer lag only. Idle clusters are reconciled normally. |
| R4 | Identity | PK `(cluster, kind, namespace, name)` | PK `(cluster_id, uid)`. Partial unique index enforces one live object per name. UIDs are never reused, so a DELETED is final. |
| R5 | Resurrection | Stale pull could reinsert a deleted object | Tombstones are final per UID. Records for a tombstoned UID are discarded. |
| R6 | Kafka key | `<cluster>/<apiVersion>/<kind>/<ns>/<name>` | `<cluster_id>/<kind>/<namespace>/<name>`. `apiVersion` is payload only. |
| R7 | Pull | `k8sobjectsreceiver` pull mode for anti-entropy | Pull mode disabled for stateful kinds. A small in-cluster lister performs paginated LIST runs and emits completion manifests. |
| R8 | Constants | Contradictory cadences and thresholds | One table (Section 7). All thresholds derive from pull interval `P` and heartbeat interval `H`. |
| R9 | Write amplification | Full JSONB rewrite on every pull | Unchanged objects receive a narrow `last_seen_run` touch. JSONB is rewritten only on real change. |
| R10 | Heartbeat | `/readyz` only | `/readyz` plus per-kind reconcile health, including `LIST_FAILED` for RBAC breaks. |
| R11 | Secrets | `env` values stripped only | RBAC denies `secrets` at the ServiceAccount. Redaction extended to cloud-init, ManifestWork/ConfigurationPolicy embedded Secrets, `args`/`command`, init and ephemeral containers, DataVolume source URLs. Allowlist projection in API. |
| R12 | Cluster identity | `k8s.cluster.name` | Stable `cluster_uid` from `ClusterVersion.spec.clusterID`. Unknown clusters go to DLQ via `cluster_registry`. |
| R13 | Parser | Logs only | Logs and OTLP metrics (heartbeat). |
| R14 | Consumer | Unbounded fetch, DLQ fire-and-forget | Byte-bounded fetch. DLQ publish is acknowledged before offset commit. |
| R15 | Resourceversion | Stored as `BIGINT`, compared across objects | Stored as `TEXT`. Compared only within one UID, with a decimal-length-aware comparison. |
| R16 | Scope claims | "Zero custom in-cluster code" | One small in-cluster component (the lister). Stated explicitly. |
| R17 | Sizing | 150 clusters | 200+ clusters with headroom. Sizing formulas included; numbers to be measured. |
| R18 | Gap table | Raw-SQL Postgres MCP alongside `k8s-state-api` | Raw-SQL MCP removed. Only bounded `k8s-state-api` tools are exposed. |

---

## 1. Objective & Core Principle

Maintain an accurate, off-cluster **live state store** of OpenShift Virtualization and core Kubernetes objects so diagnostic agents can inspect cluster state **without touching the cluster directly** (no kubeconfig, no Kubernetes API client, zero write privileges).

- **In-cluster:** OTel Collector streams `watch` events and sends `/readyz` heartbeats. A lister component runs periodic paginated LIST reconciliations and publishes completion manifests. Events and logs go to Splunk.
- **Off-cluster:** A Kafka consumer applies watch and reconcile records to PostgreSQL (`JSONB`), tracks reconcile runs, and deletes objects only when a complete LIST proves they are gone.
- **Agent boundary:** Agents query a bounded, read-only **State API / MCP Server** in front of PostgreSQL, alongside Splunk (logs and events) and Prometheus (metrics).

---

## 2. End-to-End Architecture

```mermaid
flowchart LR
    subgraph Cluster["OpenShift Virtualization Cluster (push-only egress)"]
        API["kube-apiserver"]
        OTel["OTel Collector (k8sobjectsreceiver watch + httpcheck + transform + routing)"]
        Lister["k8s-state-lister (paginated LIST every P, run manifests)"]
        Prom["Prometheus / kube-state-metrics / KubeVirt metrics"]
        API -->|"watch stream"| OTel
        API -->|"/readyz every 30s"| OTel
        API -->|"paginated LIST"| Lister
        Lister -->|"OTLP logs: objects + manifests"| OTel
    end

    subgraph Streaming["Messaging & log layer"]
        KState["Kafka k8s.state (key: cluster/kind/ns/name)"]
        KRecon["Kafka k8s.reconcile (run manifests)"]
        KHB["Kafka k8s.heartbeat"]
        Splunk["Splunk (events, logs)"]
    end

    OTel -->|"watch objects + lister objects"| KState
    OTel -->|"run manifests"| KRecon
    OTel -->|"httpcheck metrics"| KHB
    OTel -->|"Events, container logs"| Splunk

    subgraph Backend["Off-cluster state backend"]
        Consumer["Consumer: apply, run tracker, sweep, DLQ"]
        PG[("PostgreSQL: k8s_objects, reconcile_runs, reconcile_state, cluster_health, cluster_registry")]
        Consumer -->|"conditional upsert, tombstone, touch, sweep"| PG
    end

    KState --> Consumer
    KRecon --> Consumer
    KHB --> Consumer

    subgraph Access["Agent boundary (zero cluster access)"]
        StateAPI["Read-only State API / MCP"]
        Agent["Diagnostic agent"]
        PG --> StateAPI
        StateAPI -->|"bounded JSON + freshness envelope"| Agent
        Splunk -->|"events and logs"| Agent
        Prom -->|"metrics"| Agent
    end
```

---

## 3. Components & Behavior

### 3.A Watch stream (`k8sobjectsreceiver`, mode: watch)

- Emits `ADDED`, `MODIFIED`, `DELETED` for each configured kind. Each record carries the full object at its `resourceVersion`.
- On collector start or after `410 Gone`, the receiver re-LISTs and emits `ADDED` for every existing object. This produces a burst per restart. Size Kafka and the consumer for it (Section 16).
- Watch cannot detect deletions that occur while the collector is down. The lister closes that gap (3.B).
- `BOOKMARK` and `ERROR` are dropped by the transform.
- **Verify:** the event-type field name for your receiver version (`k8s.event.type` attribute or wrapped body). Use `label_selector` and `field_selector` (if supported) to drop noise at the source.

### 3.B Reconciliation lister (`k8s-state-lister`, new)

A single-replica Deployment in the cluster. Its only job is to produce complete, verifiable snapshots.

For each `(cluster, kind)` on its interval `P(kind)` (Section 7):

1. Start a run with `run_id` (monotonic, millisecond timestamp) and record `started_at`.
2. Run a **paginated LIST** (`limit=500`, follow `continue` tokens). Any page failure, timeout, or 403 abandons the run. No manifest is published for an abandoned run.
3. Emit one OTLP log record per object with attributes `k8s.reconcile.run_id`, `k8s.reconcile.kind`, and the object body. Routed to `k8s.state`.
4. After the final page, emit one **manifest** record to `k8s.reconcile`: `{cluster_id, cluster_uid, kind, run_id, started_at, expected_count, list_resource_version, status: "complete"}`.
5. On abandonment, emit a failure record with `status: "failed"` and the error reason. This feeds `LIST_FAILED` in the State API. An RBAC break therefore appears in the agent's context instead of looking like "no changes."

Rules:
- Runs for the same `(cluster, kind)` never overlap. The lister runs kinds sequentially per cluster and uses a random initial offset per `(cluster, kind)` to avoid synchronized bursts.
- `resourceVersion="0"` (watch-cache reads) is faster but is not paginated. Use it only if measured control-plane load justifies it. **Verify** against your apiserver version.
- The lister's ServiceAccount has `list` only (no `watch`) on the reconciled kinds, and no access to `secrets`.

### 3.C Heartbeat (`httpcheck` receiver)

- Polls `https://kubernetes.default.svc/readyz` every `H = 30s` with the service CA bundle mounted. Do not skip TLS verification.
- Publishes `httpcheck` metrics to `k8s.heartbeat`. **Verify** the value encoding of `httpcheck.status` for your version.
- Heartbeat proves the apiserver answers. It does not prove the collector's ServiceAccount can read. Read health comes from the lister's run records (3.B step 5) and from receiver error metrics exported to Prometheus.

### 3.D Redaction and RBAC

- The collector and lister ServiceAccounts are granted no `secrets` access at all. Config exclusion is a second layer, not the only one.
- Redaction at OTel `transform` (Section 4) runs before Kafka.
- The consumer re-validates: records for `Secret` or unknown kinds go to the DLQ, and records whose `cluster_id` is not in `cluster_registry` go to the DLQ.

### 3.E Behavior during failures

| Failure | Effect | Agent sees |
|---|---|---|
| `kube-apiserver` down | `httpcheck` reports unreachable. Lister LIST fails. No manifests, so no sweeps. | `API_UNREACHABLE`. Last-known state is pre-outage context only. |
| Collector pod down | Heartbeat and watch stop. Lister stops. | `PIPELINE_STALE` after 3 minutes. |
| Lister down | No manifests. Deletions are not reconciled. Watch still streams. | `RECONCILE_STALE` per kind after `2P`. |
| RBAC revoked | LIST returns 403. Failure record published. | `LIST_FAILED`. |
| Consumer down | Kafka retains records. Offsets not committed. | `PIPELINE_STALE` via heartbeat age. |
| Quiet cluster | No watch events for hours. Lister still runs. Sweeps proceed. | Normal. |
| Node `NotReady` (apiserver up) | Pipeline unaffected. Node `Ready=False/Unknown` captured. | Normal state. |

---

## 4. What to Include vs. Exclude

| Action | Resource kinds | Rationale |
|---|---|---|
| **Include (state DB)** | `Node`, `Pod`, `PodDisruptionBudget` | Compute health, scheduling, eviction blockers. |
| **Include (state DB)** | `VirtualMachine`, `VirtualMachineInstance`, `VirtualMachineInstanceMigration` | KubeVirt desired vs running state, placement, migration failures. |
| **Include (state DB)** | `DataVolume`, `PersistentVolumeClaim`, `PersistentVolume`, `VolumeAttachment`, `StorageClass`, `VolumeSnapshot` | CDI import/clone issues, pending PVCs, attach failures. |
| **Include (state DB)** | `CSINode`, `CSIDriver` | CSI attach limits and driver state. |
| **Include (state DB)** | `ClusterOperator`, `MachineConfigPool`, `ClusterVersion`, `UpdateService` *(if deployed)* | Control plane, MCO rollout, upgrade status. |
| **Include (state DB)** | `HyperConverged`, `NodeNetworkState`, `NodeNetworkConfigurationPolicy`, `NetworkAttachmentDefinition` | CNV config, secondary networking. |
| **Include (state DB)** | `Machine`, `MachineSet` | Bare-metal and machine provisioning. |
| **Include (state DB)** | `Application`, `ApplicationSet`, `AppProject`, `ArgoCD`, `ConfigMap` *(only `openshift-gitops`)* | Argo CD sync, health, tree. `Application.status.resources` is projected, not stored raw (Section 14). |
| **Include (state DB)** | `Subscription`, `InstallPlan`, `ClusterServiceVersion`, `CatalogSource` | OLM upgrade blockers. |
| **Include (state DB)** | `Deployment`, `StatefulSet`, `Job`, `ValidatingWebhookConfiguration`, `MutatingWebhookConfiguration` | Rollouts, hook Jobs, webhook blockers. |
| **Include (ACM hub profile)** | `ManifestWork`, `Policy`, `ConfigurationPolicy`, `Placement`, `PlacementBinding`, `PlacementDecision`, `GitOpsCluster`, `ManagedCluster`, `ManagedClusterAddon` | Hub-to-spoke delivery and compliance. **Embedded Secret manifests are redacted** (Section 4.1). |
| **Route to Splunk only** | `Event`, container logs, host journald, kube-apiserver audit (Metadata level) | Append-only history, not current state. |
| **Exclude completely** | `Secret` | Never shipped to Kafka or the state DB. Denied at RBAC. |
| **Exclude completely** | `Lease`, `EndpointSlice`, `Endpoints`, `ConfigMap` outside `openshift-gitops` | Watch churn or low-value payloads. |

### 4.1 Redaction rules (applied in OTel `transform`, re-checked in consumer)

| Location | Rule |
|---|---|
| `Pod` `spec.containers[*|initContainers|ephemeralContainers].env[].value` | Delete. |
| `Pod` `spec.containers[*|initContainers|ephemeralContainers].args` and `.command` | Delete. These can contain tokens. |
| `VirtualMachine` `spec.template.spec.volumes[].cloudInitNoCloud.userData` and `cloudInitConfigDrive.userData` | Delete. Keep a boolean `has_cloud_init`. |
| `DataVolume` `spec.source.http.url` and `spec.source.registry.url` | Strip userinfo (`user:pass@`) from URLs. |
| `ManifestWork` `spec.workload.manifests[]` and `ConfigurationPolicy` `spec.object-templates[].objectDefinition` where `kind == Secret` | Replace with `{kind: Secret, redacted: true}`. |
| `metadata.managedFields` (all objects) | Delete. |
| `kubectl.kubernetes.io/last-applied-configuration` annotation | Delete. |
| `Node.status.images` | Delete. |

Redaction must be verified against real payloads (Phase 0).

---

## 5. Architecture Decisions

**Decision 1: Watch for the stream, lister for reconciliation.**
Watch is cheap and low-latency. A LIST run is the only way to prove absence, because watch cannot emit DELETED for objects deleted while it is down.

**Decision 2: Run-based reconciliation, not time-based reaping.**
A time threshold cannot distinguish "object deleted" from "a pull was late or partial." A complete LIST with a manifest can.

**Decision 3: UID is identity; tombstones are final.**
UIDs are never reused. A DELETED for a UID is therefore permanent, which makes resurrection rules simple (Section 10.2).

**Decision 4: One small in-cluster component.**
The lister is a deliberate, scoped exception to "no custom in-cluster code." It is a single Go binary with list-only RBAC.

**Decision 5: Start with OTel Collector for watch; add the lister for reconciliation.**
If the lister proves operationally expensive, the next step is a client-go SharedInformer, which removes the separate LIST path. Revisit after Phase 0 measurements.

---

## 6. Benefits & Shortcomings

### Benefits
- **Security boundary:** The agent has zero cluster credentials, zero path to `kube-apiserver`, and zero mutation capability.
- **Deletion correctness:** Deletions are proven by complete LIST runs, not inferred from elapsed time.
- **Outage-aware:** Last-known state is preserved. Sweeps pause during API outages and lag.
- **Fast correlation:** Pre-joined SQL and projected endpoints give complete context in one call.

### Shortcomings & mitigations

| Shortcoming | Impact | Mitigation |
|---|---|---|
| Latest state only | No timeline of transitions | `k8s_object_history` (Section 18) with semantic diffing and 48h retention. Events in Splunk. |
| Deletion lag bounded by reconcile interval | Up to `P` (30m) for a deletion missed by watch | Lower `P` for hot kinds. Watch handles most deletions in real time. |
| Eventual consistency | Seconds of lag | `last_applied_at` and `last_reconcile_at` in every envelope. |
| Collector outage blinds state | Stale data | `PIPELINE_STALE` after 3m. |
| Single VM for Postgres and consumer | Host failure stops state updates | Streaming replica and documented RPO/RTO (Section 17). |
| Lister is custom code | Maintenance burden | Scope is small and tested (Section 20). |

---

## 7. Timing Constants (single source of truth)

| Symbol | Value | Used for |
|---|---|---|
| `H` | 30 s | Heartbeat interval (`httpcheck`) |
| `P` | 30 min default | Reconcile interval for hot kinds |
| `P_low` | 60 min | Reconcile interval for low-churn kinds: `StorageClass`, `CSIDriver`, `ClusterVersion`, `UpdateService`, `ManagedCluster`, `ConfigMap` (`openshift-gitops`), `ArgoCD`, `AppProject`, `InstallPlan`, `CatalogSource` |
| `T_api` | 3 min | `PIPELINE_STALE` if `api_last_checked_at` is older than this |
| `T_reconcile(kind)` | `2 × P(kind)` | `RECONCILE_STALE` if `reconcile_state.last_ok_at` is older than this |
| `T_lag` | 120 s | Sweeps paused if oldest unprocessed `k8s.state` or `k8s.reconcile` record is older than this |
| `T_margin` | 120 s | Clock-skew margin when comparing lister `started_at` with consumer `last_applied_at` |
| `T_tomb` | 24 h | Tombstone purge age, matched to `k8s.state` retention |
| `T_dlq` | 7 d | DLQ retention |

Rules derived from the table:
- No deletion decision uses wall-clock age alone. Deletions are decided by completed runs.
- `P` must be well below `T_reconcile`. Changing `P` changes `T_reconcile` automatically.
- A `k8s.state` retention shorter than `P_low` plus the maximum outage you tolerate is a misconfiguration. Section 19 covers recovery.

---

## 8. Reference PostgreSQL Schema

```sql
-- Stable registry; unknown cluster_id is rejected to DLQ
CREATE TABLE cluster_registry (
    cluster_id    TEXT PRIMARY KEY,
    cluster_uid   TEXT NOT NULL UNIQUE,   -- ClusterVersion.spec.clusterID
    display_name  TEXT NOT NULL,
    enabled       BOOLEAN NOT NULL DEFAULT TRUE
);

CREATE TABLE cluster_health (
    cluster_id            TEXT PRIMARY KEY REFERENCES cluster_registry(cluster_id),
    api_reachable         BOOLEAN NOT NULL DEFAULT FALSE,
    api_last_checked_at   TIMESTAMPTZ,
    last_object_event_at  TIMESTAMPTZ,          -- informational only, never gates logic
    updated_at            TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Per (cluster, kind) reconcile freshness
CREATE TABLE reconcile_state (
    cluster_id       TEXT NOT NULL REFERENCES cluster_registry(cluster_id),
    kind             TEXT NOT NULL,
    last_ok_at       TIMESTAMPTZ,              -- last successful sweep
    last_error       TEXT,
    last_error_at    TIMESTAMPTZ,
    swept_run_id     BIGINT NOT NULL DEFAULT 0, -- records from older runs are discarded
    PRIMARY KEY (cluster_id, kind)
);

-- One row per reconcile run
CREATE TABLE reconcile_runs (
    cluster_id      TEXT NOT NULL,
    kind            TEXT NOT NULL,
    run_id          BIGINT NOT NULL,
    started_at      TIMESTAMPTZ NOT NULL,
    expected_count  INT,                        -- set by manifest
    received_count  INT NOT NULL DEFAULT 0,
    status          TEXT NOT NULL CHECK (status IN ('open','complete','swept','failed','abandoned')),
    PRIMARY KEY (cluster_id, kind, run_id)
);

CREATE TABLE k8s_objects (
    cluster_id         TEXT NOT NULL,
    uid                TEXT NOT NULL,
    api_version        TEXT NOT NULL,           -- payload only, not in identity
    kind               TEXT NOT NULL,
    namespace          TEXT NOT NULL DEFAULT '',
    name               TEXT NOT NULL,
    created_at         TIMESTAMPTZ NOT NULL,    -- metadata.creationTimestamp
    resource_version   TEXT NOT NULL,           -- opaque; compared only within one uid
    phase              TEXT,                    -- real phases only (Pod, VMI, PVC, ...)
    node_name          TEXT,
    ready              BOOLEAN,                 -- Node readiness, derived
    labels             JSONB NOT NULL DEFAULT '{}'::jsonb,
    vm_name            TEXT GENERATED ALWAYS AS (labels->>'vm.kubevirt.io/name') STORED,
    raw_object         JSONB NOT NULL,          -- redacted, trimmed
    last_applied_at    TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    last_seen_run      BIGINT,                  -- last reconcile run that listed this uid
    deleted_at         TIMESTAMPTZ,             -- tombstone; final per uid
    PRIMARY KEY (cluster_id, uid)
);

-- One live object per name
CREATE UNIQUE INDEX uq_k8s_live_name
    ON k8s_objects (cluster_id, kind, namespace, name)
    WHERE deleted_at IS NULL;

CREATE INDEX idx_k8s_live_kind
    ON k8s_objects (cluster_id, kind)
    WHERE deleted_at IS NULL;

CREATE INDEX idx_k8s_live_node
    ON k8s_objects (cluster_id, node_name)
    WHERE deleted_at IS NULL AND node_name IS NOT NULL;

CREATE INDEX idx_k8s_live_vm_pods
    ON k8s_objects (cluster_id, vm_name)
    WHERE deleted_at IS NULL AND kind = 'Pod' AND vm_name IS NOT NULL;

CREATE INDEX idx_k8s_labels ON k8s_objects USING GIN (labels);

CREATE INDEX idx_k8s_tombstone_purge
    ON k8s_objects (deleted_at)
    WHERE deleted_at IS NOT NULL;

-- Comparison helper for decimal resourceVersion strings.
-- Correct for etcd revisions (no leading zeros). Consumer rejects non-decimal RVs to DLQ.
CREATE OR REPLACE FUNCTION rv_gt(a TEXT, b TEXT) RETURNS BOOLEAN
LANGUAGE SQL IMMUTABLE AS $$
    SELECT length(a) > length(b) OR (length(a) = length(b) AND a > b)
$$;
```

**Indexing rule:** `last_seen_run` and `last_applied_at` are deliberately not indexed. Updating them keeps HOT updates possible and avoids index bloat on every reconcile touch.

---

## 9. Kafka Topics & Keys

| Topic | Producer | Key | Partitions | Retention | Notes |
|---|---|---|---|---|---|
| `k8s.state` | Collector (watch), lister (objects) | `<cluster_id>/<kind>/<namespace>/<name>` | 24–48 | 24 h | `apiVersion` excluded from key. Cluster-scoped uses empty namespace. |
| `k8s.reconcile` | Lister (manifests and failures) | `<cluster_id>/<kind>` | 6 | 24 h | Ordering relative to `k8s.state` is **not** assumed. Completion uses counts. |
| `k8s.heartbeat` | Collector (httpcheck metrics) | `<cluster_id>` | 6–12 | 1 h | |
| `k8s.state.dlq` | Consumer | `<cluster_id>` | 6 | 7 d | Raw payload plus error metadata. |

**Key rationale:**
- Name-based keying keeps a delete and a recreate of the same name in one partition, so they are ordered. Keying by UID would split them.
- Watch and lister records for the same object share a partition, so their relative order is usually preserved. The consumer does not depend on it. The RV guard and tombstone rules hold regardless.

Encoding for all topics: `otlp_json`. **Verify** the exporter encoding names for logs and metrics in your collector version.

---

## 10. Consumer Specification (`k8s-state-ingestor`)

### 10.A Runtime

- Go 1.22+, `CGO_ENABLED=0`, `github.com/twmb/franz-go` (`kgo`) with `kgo.DisableAutoCommit()`, `github.com/jackc/pgx/v5` (`pgxpool`, `max_conns: 6`).
- `systemd` on the PostgreSQL host: `MemoryMax=512M`, `GOMEMLIMIT=400MiB`, `CPUQuota=150%`, `TimeoutStopSec=30s`.
- **Fetch bounds:** `kgo.FetchMaxBytes(16 MiB)`, `kgo.FetchMaxPartitionBytes(1 MiB)`. Batch limit is **500 records or 4 MiB**, whichever is first. These bounds are required to fit the 512 MiB memory budget.
- `/healthz` and `/metrics` on `127.0.0.1:9102`.

### 10.B Record handling

1. **Decode and validate:**
   - Require `cluster_id` in `cluster_registry` (enabled), and `kind` in the allowlist.
   - Reject `Secret`.
   - Require `resource_version` to be decimal digits. Reject otherwise.
   - Require `uid`, `name`, `created_at`.
   - Strip `metadata.managedFields` and any field in Section 4.1 even if the collector missed it.
   - Anything failing validation goes to the DLQ (step 6).
2. **Route by type:**
   - Watch `ADDED`/`MODIFIED` → **upsert** (10.C).
   - Watch `DELETED` → **tombstone** (10.D).
   - Lister object (has `run_id`) → **reconcile apply** (10.E).
   - Manifest or failure → **run update** (10.F).
3. **One PostgreSQL transaction per batch** containing all writes, run counters, and `cluster_health` updates. Commit with `synchronous_commit = on`.
4. **Commit Kafka offsets only after the transaction's `COMMIT` returns.**
5. **Post-commit sweep check** (10.G). Runs in its own transaction. Idempotent. Safe to re-run after a crash.
6. **DLQ:** publish with synchronous acknowledgement. The record counts as handled only after the ack. If the DLQ publish fails, do not commit offsets and retry with backoff (`1s` to `30s`).
7. **Retry:** PostgreSQL errors retry with backoff, without committing offsets.

### 10.C Upsert (watch ADDED/MODIFIED and lister objects)

Order of operations within the batch transaction, for an incoming record `r`:

**Step 1: supersede a stale live row with the same name.**
If a live row with the same `(cluster_id, kind, namespace, name)` and a different UID exists:
- if its `created_at < r.created_at`, it was replaced without a visible DELETED. Tombstone it:

```sql
UPDATE k8s_objects
SET deleted_at = NOW(), last_applied_at = NOW()
WHERE cluster_id = $1 AND kind = $2 AND namespace = $3 AND name = $4
  AND uid <> $5 AND deleted_at IS NULL AND created_at < $6;
```

- if its `created_at >= r.created_at`, then `r` is the older object and is superseded. Treat `r` as a tombstone (10.D) and stop.

**Step 2: skip if `r` is for a tombstoned UID.**

```sql
-- If this UID is already tombstoned, UIDs are final. Ignore the record.
SELECT 1 FROM k8s_objects WHERE cluster_id = $1 AND uid = $2 AND deleted_at IS NOT NULL;
```

**Step 3: conditional upsert.**

```sql
INSERT INTO k8s_objects (
    cluster_id, uid, api_version, kind, namespace, name, created_at,
    resource_version, phase, node_name, ready, labels, raw_object,
    last_applied_at, last_seen_run, deleted_at
) VALUES (
    $1, $2, $3, $4, $5, $6, $7,
    $8, $9, $10, $11, $12, $13,
    NOW(), $14, NULL
)
ON CONFLICT (cluster_id, uid) DO UPDATE SET
    api_version      = EXCLUDED.api_version,
    resource_version = EXCLUDED.resource_version,
    phase            = EXCLUDED.phase,
    node_name        = EXCLUDED.node_name,
    ready            = EXCLUDED.ready,
    labels           = EXCLUDED.labels,
    raw_object       = EXCLUDED.raw_object,
    last_applied_at  = NOW(),
    last_seen_run    = COALESCE(EXCLUDED.last_seen_run, k8s_objects.last_seen_run)
WHERE rv_gt(EXCLUDED.resource_version, k8s_objects.resource_version)
  AND k8s_objects.deleted_at IS NULL;
```

Notes:
- The `WHERE` makes stale records a no-op. A record with an older or equal RV does not rewrite the JSONB.
- `deleted_at IS NULL` in the update branch means a tombstone is never revived here. Step 2 already handles that case.
- The live-name unique index is satisfied because step 1 removes the old live row first.

**Step 4 (lister records only): touch.**
Even when step 3 skipped the write, the object was listed in this run, so mark it:

```sql
UPDATE k8s_objects
SET last_seen_run = $3
WHERE cluster_id = $1 AND uid = ANY($2::text[])
  AND deleted_at IS NULL
  AND COALESCE(last_seen_run, 0) < $3;
```

This is the only write for unchanged objects, and it does not touch `raw_object`.

### 10.D Tombstone (watch DELETED)

```sql
INSERT INTO k8s_objects (
    cluster_id, uid, api_version, kind, namespace, name, created_at,
    resource_version, labels, raw_object, last_applied_at, deleted_at
) VALUES (
    $1, $2, $3, $4, $5, $6, $7,
    $8, $9, $10, NOW(), NOW()
)
ON CONFLICT (cluster_id, uid) DO UPDATE SET
    deleted_at       = COALESCE(k8s_objects.deleted_at, NOW()),
    last_applied_at  = NOW(),
    resource_version = CASE
        WHEN rv_gt(EXCLUDED.resource_version, k8s_objects.resource_version)
        THEN EXCLUDED.resource_version
        ELSE k8s_objects.resource_version
    END;
```

- A DELETED is final for its UID. It is applied unconditionally.
- Inserting a tombstone when no row exists prevents a later stale lister record from resurrecting the object.
- Tombstones are purged after `T_tomb` (Section 10.H).

### 10.E Reconcile apply (lister object records)

For each lister record with `run_id = R` for `(cluster, kind)`:

1. If `R < reconcile_state.swept_run_id` for this `(cluster, kind)`, discard the record. A newer run has already been swept, so this record is stale. Count it as handled.
2. Otherwise run 10.C steps 1 to 4 with `last_seen_run = R`.
3. Increment the run counter in the same transaction:

```sql
INSERT INTO reconcile_runs (cluster_id, kind, run_id, started_at, status)
VALUES ($1, $2, $3, $4, 'open')
ON CONFLICT (cluster_id, kind, run_id) DO UPDATE
SET received_count = reconcile_runs.received_count + EXCLUDED.received_count
RETURNING expected_count, received_count, status;
```

Rather than one statement per record, aggregate per `(cluster, kind, run)` in the batch and issue one counter update per group. Set `received_count` increments to the number of records in the group, including records skipped in step 2 by RV or tombstone. A record represents an object that existed at LIST time, whether or not it was applied. Counting only applied records would stall the run.

### 10.F Run updates (manifests and failures)

- **Manifest** (`status: complete`): set `expected_count`, `started_at`, and `status = 'complete'` on the run row. If `started_at` is absent on the row (manifest arrived before any object), insert it.
- **Failure** (`status: failed`): mark the run `failed`. Update `reconcile_state.last_error` and `last_error_at`. This is what produces `LIST_FAILED`.

The manifest and object records may arrive in either order. Completion is decided only by counts (10.G).

### 10.G Sweep (the only path that deletes on absence)

A run `(cluster, kind, R)` is **sweepable** when all of these hold:
- `status = 'complete'`
- `expected_count` is set
- `received_count >= expected_count`
- `R > reconcile_state.swept_run_id`
- consumer lag is within `T_lag` (Section 10.I)

When sweepable, run this in one transaction:

```sql
-- 1. Tombstone objects not listed in run R that were not written after the run started.
UPDATE k8s_objects
SET deleted_at = NOW(), last_applied_at = NOW()
WHERE cluster_id = $1 AND kind = $2
  AND deleted_at IS NULL
  AND COALESCE(last_seen_run, 0) < $3
  AND last_applied_at < $4 - INTERVAL '120 seconds';   -- $4 = run started_at, $4 margin = T_margin

-- 2. Mark the run swept and advance the watermark.
UPDATE reconcile_runs SET status = 'swept'
WHERE cluster_id = $1 AND kind = $2 AND run_id = $3;

INSERT INTO reconcile_state (cluster_id, kind, last_ok_at, swept_run_id)
VALUES ($1, $2, NOW(), $3)
ON CONFLICT (cluster_id, kind) DO UPDATE
SET last_ok_at = NOW(),
    swept_run_id = GREATEST(reconcile_state.swept_run_id, EXCLUDED.swept_run_id);
```

Why this is safe:
- **`last_seen_run < R`:** objects touched by a newer run are protected.
- **`last_applied_at < started_at - margin`:** objects created or changed by the watch after the LIST started are protected. Their `last_applied_at` is newer.
- **Lag gate:** a sweep is never executed while the consumer is behind, so a backlog cannot be mistaken for absence.
- **Deleted before the sweep:** objects already tombstoned by a watch DELETED are excluded by `deleted_at IS NULL`.

Sweeps are idempotent. If the process crashes after step 1 and before step 2, the next attempt re-runs the same statement with the same effect.

### 10.H Tombstone purge

Hourly job:

```sql
DELETE FROM k8s_objects
WHERE deleted_at IS NOT NULL AND deleted_at < NOW() - INTERVAL '24 hours';
```

Records older than the purge can only come from a lister run older than the swept watermark, which 10.E step 1 already discards, or from watch records already beyond `k8s.state` retention. Both are dropped safely.

### 10.I Lag gate

- The consumer tracks `oldest_unprocessed_age` per topic: the age of the oldest record past the committed offset (franz-go admin lag, combined with record timestamps).
- Sweeps are paused when `oldest_unprocessed_age > T_lag` (120 s) on `k8s.state` or `k8s.reconcile`.
- Upserts and tombstones continue during lag. Only deletion decisions are paused.
- Exposed as metric `k8s_state_sweep_paused{reason="lag"}`.

Because the gate uses lag rather than event recency, a quiet cluster is never paused. Its runs complete and sweep normally.

### 10.J Offset and durability rules

- `synchronous_commit = on` for the writer role. Non-negotiable.
- Offsets are committed only after the batch transaction's `COMMIT` returns.
- The sweep transaction is separate and idempotent, so it may run before or after offset commit without correctness loss.
- `auto.offset.reset`: set to `earliest` for initial bootstrap, and to `none` (fail loudly) for steady state. Silent `latest` resets are forbidden. A reset requires operator action (Section 19).

### 10.K Metrics (minimum set)

- `k8s_state_records_total{type, outcome}` where `outcome` is `applied`, `skipped_rv`, `skipped_tombstone`, `skipped_stale_run`, `dlq`
- `k8s_state_sweep_total{cluster, kind, outcome}`
- `k8s_state_sweep_paused{reason}`
- `k8s_state_db_errors_total`
- `k8s_state_dlq_published_total`
- `k8s_state_consumer_lag_seconds{topic}`
- `k8s_state_reconcile_run_duration_seconds{cluster, kind}`

---

## 11. Query Patterns

### 11.A Cluster freshness

```sql
SELECT
    r.cluster_id,
    h.api_reachable,
    h.api_last_checked_at,
    (NOT h.api_reachable AND h.api_last_checked_at > NOW() - INTERVAL '3 minutes') AS api_unreachable,
    (h.api_last_checked_at IS NULL OR h.api_last_checked_at < NOW() - INTERVAL '3 minutes') AS pipeline_stale
FROM cluster_registry r
JOIN cluster_health h USING (cluster_id)
WHERE r.cluster_id = $1;
```

### 11.B Per-kind reconcile freshness

```sql
SELECT kind, last_ok_at, last_error, last_error_at,
       (last_error_at IS NOT NULL AND (last_ok_at IS NULL OR last_error_at > last_ok_at)) AS list_failed,
       (last_ok_at IS NULL OR last_ok_at < NOW() - (
           CASE WHEN kind IN ('StorageClass','CSIDriver','ClusterVersion','UpdateService',
                              'ManagedCluster','ConfigMap','ArgoCD','AppProject',
                              'InstallPlan','CatalogSource')
                THEN INTERVAL '120 minutes' ELSE INTERVAL '60 minutes' END
       )) AS reconcile_stale
FROM reconcile_state
WHERE cluster_id = $1;
```

Thresholds mirror `T_reconcile = 2 × P(kind)` from Section 7. If you change `P`, change this CASE expression too, or generate it from a shared config table.

### 11.C Bounded list of non-running objects

```sql
SELECT kind, namespace, name, phase, node_name, last_applied_at,
       raw_object->'status'->'conditions' AS conditions
FROM k8s_objects
WHERE cluster_id = $1
  AND kind = $2
  AND deleted_at IS NULL
  AND phase IS DISTINCT FROM 'Running'
  AND labels @> $3::jsonb
ORDER BY last_applied_at DESC
LIMIT 50;
```

### 11.D VM topology (indexed)

```sql
WITH vm AS (
    SELECT namespace, name
    FROM k8s_objects
    WHERE cluster_id = $1 AND kind = 'VirtualMachine'
      AND namespace = $2 AND name = $3 AND deleted_at IS NULL
),
vmi AS (
    SELECT o.* FROM k8s_objects o, vm
    WHERE o.cluster_id = $1 AND o.kind = 'VirtualMachineInstance'
      AND o.namespace = vm.namespace AND o.name = vm.name AND o.deleted_at IS NULL
),
pods AS (
    SELECT o.* FROM k8s_objects o, vm
    WHERE o.cluster_id = $1 AND o.kind = 'Pod'
      AND o.namespace = vm.namespace AND o.vm_name = vm.name AND o.deleted_at IS NULL
)
SELECT 'VirtualMachineInstance' AS kind, vmi.name, vmi.phase, vmi.node_name, vmi.last_applied_at,
       vmi.raw_object->'status' AS status
FROM vmi
UNION ALL
SELECT 'Pod', pods.name, pods.phase, pods.node_name, pods.last_applied_at,
       pods.raw_object->'status'
FROM pods
UNION ALL
SELECT 'Node', n.name, n.phase, n.node_name, n.last_applied_at, n.raw_object->'status'
FROM k8s_objects n, vmi
WHERE n.cluster_id = $1 AND n.kind = 'Node' AND n.name = vmi.node_name AND n.deleted_at IS NULL;
```

Each branch is an indexed lookup. The `vm_name` generated column and its partial index replace the earlier `labels->>` scan.

### 11.E Node drain context

```sql
SELECT 'Node' AS kind, name, phase, ready, raw_object->'status' AS status
FROM k8s_objects
WHERE cluster_id = $1 AND kind = 'Node' AND name = $2 AND deleted_at IS NULL
UNION ALL
SELECT 'Pod', name, phase, NULL, raw_object->'status'
FROM k8s_objects
WHERE cluster_id = $1 AND kind = 'Pod' AND node_name = $2 AND deleted_at IS NULL
ORDER BY kind, name
LIMIT 100;
```

PodDisruptionBudgets are scoped by namespace of the Pods on the node, through the State API, not as an unbounded cluster-wide list.

---

## 12. Read-Only State API

Separate service `k8s-state-api`, connected as `k8s_state_reader` (SELECT only).

### 12.A Endpoints (mapped 1:1 to MCP tools)

- `GET /v1/clusters/{cluster}/health`
- `GET /v1/clusters/{cluster}/objects/{kind}/{namespace}/{name}`
- `GET /v1/clusters/{cluster}/objects/{kind}` (`limit <= 50`, filters: `phase`, `node_name`, `label_selector`)
- `GET /v1/clusters/{cluster}/vms/{namespace}/{name}/topology`
- `GET /v1/clusters/{cluster}/nodes/{name}/context`

### 12.B Freshness envelope

Every response:

```json
{
  "cluster_id": "ocp-virt-01",
  "cluster_uid": "3f2a...",
  "api_reachable": true,
  "is_stale": false,
  "stale_reasons": [],
  "last_heartbeat_at": "2026-12-05T19:20:05Z",
  "last_reconcile_at": { "Pod": "2026-12-05T19:18:40Z", "VirtualMachineInstance": "2026-12-05T19:18:41Z" },
  "data": {}
}
```

`stale_reasons` is a list, not a single value. Possible values are defined in Section 15.

### 12.C Hard rules
- Allowlist projection only. No raw `raw_object` is returned from any endpoint.
- Context budget: `limit <= 50` per list call, response size capped (for example 64 KB) with a `truncated` flag.
- `statement_timeout = 5s`, `pgxpool MaxConns = 15–20`.
- Per-caller rate limits and optional `cluster_id` allowlist.
- Structured audit log per call (`caller`, `cluster_id`, `endpoint`, `kind`, `namespace`, `name`, `status`, `latency_ms`) to Splunk.

### 12.D Packages

```text
services/k8s-state-api/
├── cmd/k8s-state-api/main.go     # HTTP/MCP server, graceful shutdown, /healthz
└── internal/api/
    ├── handlers.go               # validation, envelope, clamping, audit
    ├── repository.go             # read-only SQL (Section 11)
    └── models.go                 # allowlist DTOs (VMTopology, NodeContext, ObjectSummary)
```

---

## 13. End-to-End Propagation Latency

| Stage | Typical | Notes |
|---|---|---|
| 1. apiserver → collector (watch) | 50–200 ms | Open HTTP/2 stream |
| 2. Collector batch | 200 ms – 1 s | `batch.timeout` |
| 3. Kafka → consumer | 20–100 ms | |
| 4. Batch transaction + commit | 10–500 ms | `batch_max_wait` 500 ms on quiet clusters |
| **Normal watch path total** | **~0.5–2.5 s** | |

- **Scale-down `2 → 1`:** `Terminating` (MODIFIED with `deletionTimestamp`) in ~1–2 s. DELETED after grace period, applied as tombstone in ~1–2 s after that.
- **Missed DELETED (watch gap):** removed at the next **successful run sweep**, bounded by `P(kind)` (30 min for hot kinds, 60 min for low-churn) plus lag-gate delay. The previous "up to 90 minutes" was based on the time-based reaper and no longer applies.
- **Low-latency tuning:** `batch.timeout: 200ms` and `batch_max_wait: 100–200ms`. Measure load before lowering further.

---

## 14. Agent-Ready Projection

Raw objects never reach the agent. Projection is deterministic:

1. **Strip:** `Node.status.images`, `status.volumesInUse` (unless diagnosing storage), annotations other than an allowlist.
2. **Pod:** `waiting_reason` (`ImagePullBackOff`, `CrashLoopBackOff`), `last_exit_code` and `terminated_reason` (`OOMKilled`), `unready_containers`, `scheduled_condition`.
3. **Node:** `ready` (`True`/`False`/`Unknown`), active pressure conditions, `unschedulable`, taints.
4. **PDB:** `disruptions_allowed`, `blocks_eviction = (disruptionsAllowed == 0)`.
5. **VMI and migration:** `phase`, `migration_phase`, `unhealthy_conditions` (only where `status != "True"`).
6. **Argo CD Application:** `sync_status`, `health_status`, `operation_state.phase`, and counts of out-of-sync resources. Not the full `status.resources` array.
7. **Pair with Splunk events** for *why* (for example `0/6 nodes are available: Insufficient memory`).

### Example projected response (`get_vm_topology`)

```json
{
  "cluster_id": "ocp-virt-01",
  "api_reachable": true,
  "is_stale": false,
  "stale_reasons": [],
  "last_heartbeat_at": "2026-12-05T19:20:05Z",
  "data": {
    "vm":  { "namespace": "prod-vms", "name": "db-vm-01", "printable_status": "Starting", "has_cloud_init": true },
    "vmi": { "phase": "Scheduling", "node_name": null,
             "unhealthy_conditions": [ { "type": "Ready", "status": "False", "reason": "PodCondition", "message": "Pod is Pending" } ] },
    "pods": [
      { "name": "virt-launcher-db-vm-01-x9k", "phase": "Pending",
        "unhealthy_conditions": [ { "type": "PodScheduled", "status": "False", "reason": "Unschedulable", "message": "0/6 nodes are available: 6 Insufficient memory." } ],
        "waiting_containers": [] }
    ],
    "node": null
  }
}
```

---

## 15. Stale Reasons & Fallbacks

### 15.A Stale reasons

| `stale_reason` | Condition | Meaning |
|---|---|---|
| `API_UNREACHABLE` | `api_reachable = false` and heartbeat is fresh | `kube-apiserver` or `etcd` is down. |
| `PIPELINE_STALE` | `api_last_checked_at` older than `T_api` (3 min) | Collector, Kafka, or consumer is down or lagging. |
| `RECONCILE_STALE` | `reconcile_state.last_ok_at` older than `2P(kind)` | Lister has not produced a sweepable run. |
| `LIST_FAILED` | Last reconcile for kind failed after the last success | RBAC, quota, or apiserver error during LIST. |
| `SWEEP_PAUSED` | Consumer lag above `T_lag` | Deletion decisions held. Upserts still applied. |

Precedence: `API_UNREACHABLE` over `PIPELINE_STALE`, `LIST_FAILED` over `RECONCILE_STALE`. The envelope returns all that apply.

### 15.B Agent behavior

1. Call `get_cluster_health` before drawing conclusions.
2. **`API_UNREACHABLE`:** report "Control plane unreachable." Treat state as pre-outage context. Escalate. Do not run normal workload remediation.
3. **`PIPELINE_STALE` or `SWEEP_PAUSED`:** cross-check Prometheus and Splunk. Tell the operator to check the collector, Kafka lag, and `k8s_state_consumer_lag_seconds`.
4. **`LIST_FAILED`:** report the recorded error (likely RBAC). Do not assume the object set is current.
5. **`RECONCILE_STALE` only:** objects may include deletions not yet swept. Treat "absent" as "unknown" for that kind.

### 15.C Fallbacks

1. **Independent telemetry:** Prometheus (`kube-state-metrics`, KubeVirt metrics, `up`) and Splunk (node and container logs, `kubelet`, `OVN`, `etcd`).
2. **Degraded output:** never present stale state as live.
3. **No inbound proxy by default.** Fallback 3 (read-only API proxy into the cluster) is omitted in PCI and HIPAA zones. Where permitted, a restricted ServiceAccount may do rate-limited single-object `GET` for `PIPELINE_STALE` only. Never `Secret`, never unbounded `LIST`.

---

## 16. Production Readiness & Phased Plan

### 16.A Checklist (200+ regulated clusters)

1. **Collector distribution and support:** confirm `k8sobjectsreceiver`, `httpcheck`, `transform`, and the Kafka exporter are in your supported OpenTelemetry build for this OpenShift version. If they are not, the decision is a support question, not a technical one. Resolve it before Phase 1.
2. **Collector manifest:** `OpenTelemetryCollector` CR, `mode: deployment`, `replicas: 1`. Never DaemonSet. Restart causes a relist burst and a gap, so alert on restarts.
3. **Lister manifest:** `Deployment`, `replicas: 1`, list-only RBAC on reconciled kinds, no `secrets`, no `watch`.
4. **RBAC:** ServiceAccounts for collector and lister have no `secrets` access. Verified with `oc auth can-i`.
5. **Redaction:** all rules in Section 4.1 implemented and tested against real payloads.
6. **Payload verification:** capture one watch record, one lister object record, one manifest, one heartbeat metric, and one DELETED from `otelcol` and verify the parser against each.
7. **Sizing:** measure per cluster: object count per kind, average object size, watch events per hour, LIST duration. Then compute:
   - Lister read rate ≈ Σ(objects per kind) ÷ `P` per cluster, multiplied by cluster count.
   - Consumer write rate ≈ watch events per second + reconcile touches per second (touch rows are narrow) + changed-object upserts per second.
   - Example: 200 clusters × 20,000 objects ÷ 1,800 s ≈ 2,200 reads per second sustained. Replace 20,000 with measured counts.
8. **Postgres write volume:** estimate WAL per day from measured touch and upsert rates. Confirm the narrow touch path is actually HOT.
9. **Governance:** TLS for every hop, `pg_hba` restrictions, Prometheus alerts on `k8s_state_db_errors_total`, `k8s_state_dlq_published_total`, consumer lag, sweep pauses, and `LIST_FAILED` per cluster.

### 16.B Kafka sizing

- `k8s.state`: 24–48 partitions, 24 h retention.
- `k8s.reconcile`: 6 partitions, 24 h retention.
- `k8s.heartbeat`: 6–12 partitions, 1 h retention.
- `k8s.state.dlq`: 6 partitions, 7 d retention.
- Expect a relist burst per collector restart. Size partitions and consumer throughput for the largest single-cluster burst, not the average.

### 16.C Phases

**Phase 0: Verify (no production change).**
- Capture real payloads (watch, lister object, manifest, heartbeat metric, DELETED).
- Verify receiver event-type encoding, `httpcheck.status` encoding, and exporter encoding names.
- Verify redaction rules against real VMs (cloud-init), ManifestWork (embedded Secret), and Pods (args, command).
- Measure per-cluster object counts and LIST durations on one cluster.

**Phase 1: Collector and lister.**
- Watch-only collector config for stateful kinds (pull mode disabled for them).
- `transform` redaction. Routing: objects → `k8s.state`, manifests → `k8s.reconcile`, heartbeat → `k8s.heartbeat`, events → Splunk.
- Lister deployed on one pilot cluster, then rolled out by cluster batch.

**Phase 2: Schema and consumer.**
- Deploy Section 8 schema. Populate `cluster_registry` before enabling consumers.
- Implement 10.B to 10.K. Start with apply and tombstone only, sweeps disabled (`k8s_state_sweep_paused{reason="disabled"}`).

**Phase 3: Reconciliation and sweeps.**
- Enable lister runs and sweeps on the pilot cluster. Verify `reconcile_runs` transitions (`open → complete → swept`).
- Enable sweeps fleet-wide after the pilot passes the test matrix (Section 20).

**Phase 4: State API.**
- Implement Section 12. Envelope with `stale_reasons`.
- Expose only bounded tools to the agent. Remove any raw-SQL MCP.

**Phase 5: Agent integration and chaos verification.**
- Agent calls `get_cluster_health` first.
- Run the test matrix in Section 20 in staging before production.

---

## 17. Hardened Standalone PostgreSQL VM

### 17.A Durability (non-negotiable)

- `synchronous_commit = on` for the writer role. Do not set `off`. See R1.
- `full_page_writes = on`.
- `wal_level = replica`, with a streaming replica in a second failure domain.
- Document RPO and RTO. Target RPO ≤ 5 minutes with streaming replication. Without a replica, RPO is bounded by Kafka retention (24 h) and recovery is a full re-bootstrap (Section 19).

### 17.B Storage and bloat

```sql
ALTER TABLE k8s_objects SET (
    fillfactor = 85,
    autovacuum_vacuum_scale_factor = 0.02,
    autovacuum_analyze_scale_factor = 0.01,
    autovacuum_vacuum_cost_limit = 1000
);
```

- Keep `raw_object` trimmed at ingestion (Section 4.1). Large TOASTed JSONB multiplies WAL on every real change.
- Place `data` and `pg_wal` on NVMe. `max_wal_size = 8GB`, `checkpoint_completion_target = 0.9`.
- `shared_buffers` 25% of RAM, `effective_cache_size` 60%, `work_mem` 16–32 MB, `max_connections = 100`.
- Enable `pg_stat_statements`.

### 17.C Roles and `pg_hba`

```sql
CREATE ROLE k8s_state_writer LOGIN PASSWORD '...';
GRANT SELECT, INSERT, UPDATE, DELETE ON cluster_registry, cluster_health, reconcile_state,
      reconcile_runs, k8s_objects TO k8s_state_writer;

CREATE ROLE k8s_state_reader LOGIN PASSWORD '...';
GRANT SELECT ON cluster_registry, cluster_health, reconcile_state, reconcile_runs, k8s_objects TO k8s_state_reader;
```

- `local` and `127.0.0.1/32`: `k8s_state_writer` with `scram-sha-256`. Never `trust`.
- `hostssl`: `k8s_state_reader` only from the `k8s-state-api` subnet, `scram-sha-256` or mTLS.
- Full-disk encryption (LUKS). Encrypted base backups and WAL archiving (`pgBackRest` or `WAL-G`).

---

## 18. Diagnostic Context Gaps

| # | Gap | Impact | How to fill it |
|---|---|---|---|
| 1 | **Host and kernel logs; K8s Events** | Container logs miss `kubelet`, `crio`, `ovs-vswitchd`, `multipathd`/`iscsid`, kernel OOM, scheduler events | Ship host `journald` and `/var/log/messages` to Splunk via DaemonSet collector (separate from the state collector). Route `Event` objects to Splunk. |
| 2 | **CNV, networking, storage CRDs** | Cannot diagnose SR-IOV, VLAN, CSI attach limits | Covered by Section 4 includes. |
| 3 | **Change history** | Agent cannot see what changed before an outage | Append-only `k8s_object_history` with **semantic diffing**: write only when normalized fields change (phase, conditions with `status`/`reason`, node_name, spec hash), excluding timestamp-only fields (`lastProbeTime`, `lastHeartbeatTime`, `lastTransitionTime` when status unchanged). Retention 48 h. Ship kube-apiserver audit (Metadata level) to Splunk. |
| 4 | **Unbounded raw queries** | Context overflow and timeouts | Expose only `k8s-state-api` tools. **Remove the raw-SQL Postgres MCP** from the agent. Enforce time-bounded, `head`-limited SPL templates in Splunk MCP. |
| 5 | **Org policy and runbooks** | Telemetry lacks rules (85% headroom, affinity, AAP allowlists, maintenance windows) | `skills/*/SKILL.md` and `references/`. Persist verified root-cause and remediation pairs in `PostgresStore`. |
| 6 | **GitOps and ACM evidence** | Cannot trace Hub ACM → root Argo CD → child Argo CD failures | Argo CD, ACM hub, OLM, and scoped `openshift-gitops` ConfigMaps in the state profile. Read-only Git and Argo CD diff MCP. See `ARGOCD_ACM_AAP_AGENT_RESEARCH.md` (**not reviewed in this revision**). |

### 18.A `get_recent_changes` tool

Backed by `k8s_object_history`, bounded by window (max 72 h) and `limit <= 50`.

### 18.B Implementation order
1. Splunk ingestion for Events, host journald, and audit logs.
2. Section 4 kinds in the state profile, including history table.
3. `k8s-state-api` tools, including `get_recent_changes`. Remove raw-SQL MCP.
4. Skills and automation history: `node-failure-capacity`, `vm-migration-triage`, `aap-remediation`, read-only AAP and Argo CD run lookup.

### 18.C Proactive triggers
Alertmanager webhooks and scheduled sweeps (periodic `node-failure-capacity` and cluster health checks) trigger workflows before outages escalate.

### 18.D Remaining visibility boundary (by design)
1. **VM guest OS internals** (kernel panic, disk full, application crash) unless guest logs or `virt-launcher` serial console are shipped to Splunk.
2. **External physical infrastructure** (ToR, BGP, VLAN, external SAN hardware, external DNS, NTP, AD). Downstream symptoms appear in host `dmesg`, `ovs-vswitchd`, and CSI logs.

---

## 19. Maintenance, Outage & Recovery

### 19.A Planned maintenance (consumer stopped, e.g., `12:00 → 18:00`)

- `k8s.state` (24 h) buffers watch records. Consumer resumes at its last committed offset.
- `k8s.reconcile` (24 h) buffers manifests. Runs complete during catch-up and sweep normally once lag is below `T_lag`.
- `k8s.heartbeat` (1 h) keeps only the last hour. Older heartbeats are not needed.
- The State API reports `PIPELINE_STALE` after 3 minutes.
- **Requirement:** `offsets.retention.minutes` on the broker exceeds the maintenance window (default 7 days).
- **Requirement:** `k8s.state` retention (24 h) exceeds the longest planned outage. If not, use a full resync (19.C).

### 19.B Restart and catch-up

- Consumer resumes at the committed offset. It replays chronologically per key.
- Sweeps are paused until lag is below `T_lag`, so catch-up cannot delete live objects.
- Sweep resumes automatically once a complete run is processed in order.

### 19.C Full resync (retention exceeded or state lost)

1. Pause consumer.
2. Truncate `k8s_objects`, `reconcile_runs`, `reconcile_state`. Keep `cluster_registry`.
3. Reset consumer group to `earliest`, or trigger the lister on all clusters for a fresh run.
4. Resume consumer. Sweeps run only after each cluster's first complete run.
5. Agent envelopes report `RECONCILE_STALE` for kinds that have not completed a run yet.

### 19.D Collector or lister outage

- Collector down: `PIPELINE_STALE`. Watch resumes on restart with a relist burst.
- Lister down: `RECONCILE_STALE`. Deletions accumulate until the next complete run. Watch still applies creates and updates.

---

## 20. Test Matrix

| # | Test | Method | Expected |
|---|---|---|---|
| T1 | Out-of-order: older lister record after newer watch MODIFIED | Inject both in reversed order | RV guard keeps newer state. |
| T2 | Missed DELETED | Drop DELETED record, keep object absent from next run | Object tombstoned at sweep. |
| T3 | Stale resurrection | Replay lister record for a tombstoned UID | Discarded (10.C step 2). Object stays deleted. |
| T4 | Same-name recreate, DELETED seen | Delete and recreate Pod with same name | Old UID tombstoned, new UID live. |
| T5 | Same-name recreate, DELETED missed | Recreate without DELETED | Step 1 tombstones old UID by `created_at`. |
| T6 | Superseded older object | Stale record for older UID after newer | Treated as tombstone, newer stays live. |
| T7 | Quiet cluster | No watch events for 6 h | Runs complete and sweep normally. Not paused. |
| T8 | Consumer lag | Stop consumer for 30 min, resume | Sweeps pause until lag < 120 s, then resume. |
| T9 | Partial LIST | Fail a page mid-run | No manifest. No sweep. `LIST_FAILED`. |
| T10 | RBAC revoked | Remove `list` on one kind | Failure record. `LIST_FAILED` for that kind. |
| T11 | API outage | Block `/readyz` and LIST | `API_UNREACHABLE`. No sweeps. Objects retained. |
| T12 | Collector down | Kill collector pod | `PIPELINE_STALE` after 3 min. |
| T13 | Secret denied | Attempt Secret list with collector SA | Forbidden. |
| T14 | Redaction | Load VM with cloud-init, ManifestWork with Secret | Fields absent in Kafka payload and DB row. |
| T15 | DLQ failure | Break DLQ topic | No offset commit. Record redelivered. |
| T16 | Crash mid-sweep | Kill process between sweep steps 1 and 2 | Re-run is idempotent. |
| T17 | Unknown cluster | Send record with unregistered `cluster_id` | DLQ. Not applied. |
| T18 | Sync commit | Power-cut the DB host during load | No committed offset without durable row. |
| T19 | Partition key | Change `apiVersion` on a kind | Same partition, same ordering. |
| T20 | Projection | Call every endpoint | No raw_object in response. Limits enforced. |

---

## 21. Items to Verify Before Production

1. Collector distribution includes `k8sobjectsreceiver`, `httpcheck`, `transform`, Kafka exporter, and OTLP metrics encoding for your OpenShift version.
2. Watch event-type field name (`k8s.event.type` or wrapped body).
3. `httpcheck.status` value encoding.
4. Whether the receiver supports `label_selector` and `field_selector`, and `exclude_watch_type`.
5. Whether `resourceVersion="0"` is worth using for lister LIST at your scale, and that it does not conflict with pagination.
6. `ClusterVersion.spec.clusterID` is present and stable on every cluster.
7. Apiserver audit policy level for `Secret` and request bodies.
8. Clock sync (NTP) across cluster nodes, lister, and DB host. The `T_margin` assumption depends on it.
9. Contents of `ARGOCD_ACM_AAP_AGENT_RESEARCH.md` (**not reviewed**).
10. Measured object counts, object sizes, and LIST durations per kind, to replace the example figures in this document.
