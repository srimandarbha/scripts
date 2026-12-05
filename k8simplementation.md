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
| **Include in Live-State DB** | `ClusterOperator`, `MachineConfigPool` | OpenShift control-plane and MCO rollout/drain status. |
| **Route to Splunk Only** | `Event`, container logs | Append-only time-series history, not current object state. |
| **Exclude Completely** | `Secret` | Security risk—never ship credentials into Kafka or the state DB. |
| **Exclude Completely** | `Lease`, `EndpointSlice`, `Endpoints`, generic `ConfigMap` | Extreme watch churn or large low-value payloads. |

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
