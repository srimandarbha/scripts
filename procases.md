# OpenShift Virtualization Day 2 SRE Agent Use Cases

This document maps the identified reactive and proactive Day 2 SRE use cases onto the off-cluster diagnostic architecture ([LIVE_STATE_PIPELINE_PLAN.md](./LIVE_STATE_PIPELINE_PLAN.md)) and the multi-agent workflow ([main_multi_agent_postgres.py](./main_multi_agent_postgres.py)).

**Telemetry & Execution Stack:**
- **State (`k8s-state-api` Postgres MCP):** Projected live cluster/VM/node/storage/networking objects, topology joins, `k8s_object_history`, and `is_stale` freshness flags.
- **Logs & Events (Splunk MCP):** Container logs, Kubernetes `Event`s, node `journald`/`dmesg`, and `kube-apiserver` audit logs.
- **Metrics & Alerts (Prometheus MCP):** Resource utilization trends, KubeVirt/kube-state metrics, and Alertmanager signals.
- **Skills (`skills/*/SKILL.md`):** Domain-specific triage workflows and policy rules (e.g., `node-failure-capacity`).
- **Remediation (AAP + Kafka):** Gated Ansible Automation Platform playbook execution with durable `PostgresSaver` suspend/resume.

---

## 1. Feasibility & Triggers for Identified Use Cases

| # | Use Case | Trigger Mode & Input | Achievable? | Required Signals & Tools | Notes / Prerequisites |
|---|---|---|---|---|---|
| 1 | **Drain readiness** | **On-Demand / Pre-Maintenance Event / Periodic**<br>Input: `{"cluster": "...", "node": "..."}` | **Yes** | `node-failure-capacity` skill, `get_node_context` (`Node`, `Pod`, `PDB`), `CSINode` attach limits, `VMI` `evictionStrategy` & PVC access modes (`RWO` vs `RWX`). | Fully solvable off-cluster with zero cluster credentials. Can also run periodically before patching windows. |
| 2 | **Drain stall** | **Event / Alert-Driven**<br>Trigger: Alertmanager / MCO `Updating` > threshold / K8s cordon+evict stall<br>Input: `{"cluster": "...", "node": "..."}` | **Yes** | `k8s_objects` (`PodDisruptionBudget` where `disruptionsAllowed == 0`, `VirtualMachineInstanceMigration`, `Terminating` Pods/finalizers, `VolumeAttachment`) + Splunk `Event`s and `kubelet`/`virt-handler` logs. | Identifies exact blocker (PDB, stuck migration, or CSI detach). |
| 3 | **ArgoCD sync triage** | **Event / Webhook + Periodic Sweep**<br>Trigger: ArgoCD notification webhook (`OutOfSync`/`Degraded`) or 15m sweep<br>Input: `{"cluster": "...", "app": "..."}` | **Yes (with 1 addition)** | ArgoCD `Application` CRs in `k8s_objects` (or read-only ArgoCD MCP/API) + `argocd-application-controller` logs in Splunk + `k8s_object_history`. | Add ArgoCD `Application` CRs to `k8sobjectsreceiver` (or expose read-only ArgoCD API). |
| 4 | **VM not starting triage** | **Event / Alert-Driven**<br>Trigger: VMI stuck in `Scheduling`/`Pending` > 3m alert or Splunk `FailedScheduling` event<br>Input: `{"cluster": "...", "namespace": "...", "vm": "..."}` | **Yes** | `get_vm_topology` (`VM → VMI → virt-launcher Pod → PVC/DataVolume → Node`) + Splunk `Event`s (`Unschedulable`, `FailedMount`, CDI errors) + `NetworkAttachmentDefinition` / `NodeNetworkState`. | Covers compute, storage/CDI, and secondary NIC/Multus blockers. |
| 5 | **VM stopped triage (platform-related)** | **Event / Alert-Driven**<br>Trigger: Unexpected `VMI` phase change (`Running` → `Failed`/`Succeeded`) or `KubeVirtVMDown` alert<br>Input: `{"cluster": "...", "namespace": "...", "vm": "..."}` | **Yes** | `VMI`/`Pod` termination (`OOMKilled`, `Evicted`, `NodeNotReady`), `k8s_object_history` (`runStrategy` changes), host `journald`/`dmesg` (host OOM killer, storage/NIC drops), Prometheus node spikes. | Guest-initiated clean OS shutdowns appear as clean termination unless guest/serial-console logs are in Splunk. |
| 6 | **OCP Virtualization triage** | **Event / Alert-Driven + Periodic Health Sweep**<br>Trigger: `ClusterOperator` `Degraded`, `HyperConverged` alert, or hourly sweep<br>Input: `{"cluster": "..."}` | **Yes** | `ClusterOperator`, `HyperConverged` CR, `MachineConfigPool`, CNV control-plane Pods + Splunk logs + Prometheus KubeVirt alerts. | Covers HCO, SSP, CDI, and `virt-*` control-plane health. |
| 7 | **Migration completion analyser** | **Event / Alert + Periodic Sweep**<br>Trigger: `VirtualMachineInstanceMigration` `Failed` or active > SLA (e.g. 15m), or post-maintenance audit<br>Input: `{"cluster": "...", "namespace": "...", "migration": "..."}` | **Yes** | `VirtualMachineInstanceMigration` phase/timestamps + `k8s_object_history` + Prometheus `kubevirt_vmi_migration_*` metrics + `virt-handler`/`virt-launcher` logs in Splunk. | Surfaces dirty-page rate, bandwidth throttling, and target-node blockers. |

---

## 2. Proactive Day 2 SRE Use Cases (Periodic vs. Event-Driven)

Triggered via **periodic scheduler sweeps** or **Alertmanager / Splunk / Kafka event webhooks**, these use cases detect and triage issues before workloads are impacted:

### A. Capacity & Maintenance Readiness
1. **Continuous N-1 Capacity Sweeps**
   - **Execution Mode:** **Periodic Run** (every 15–30 minutes per cluster).
   - **Input:** `{"cluster": "<cluster_id>"}` iterated across active clusters.
   - **Action:** Run `node-failure-capacity` across all clusters to detect `FAIL` or tight (`< 5%`) CPU, memory, or volume headroom before a node failure occurs.
2. **Pre-Patching / MCO Rollout Drain Readiness Gate**
   - **Execution Mode:** **Event-Driven + Pre-Window Periodic** (triggered 30m before maintenance window or on `MachineConfigPool` `Updating=True` event).
   - **Input:** `{"cluster": "<cluster_id>", "node": "<target_node>"}`.
   - **Action:** Verify survivor capacity, flag `disruptionsAllowed == 0` PDBs, identify non-migratable `RWO`/local-storage VMs, and check `CSINode` attach headroom before cordon/drain begins.
3. **Storage & CSI Saturation Early Warning**
   - **Execution Mode:** **Hybrid** (Prometheus storage alert > 80% **or** 30m periodic sweep of `CSINode` / `DataVolume` / `PVC`).
   - **Input:** `{"cluster": "<cluster_id>", "storage_class": "..."}`.
   - **Action:** Detect ODF/Ceph pool saturation trends, `DataVolume` import/clone stalls, and nodes approaching `CSINode` attach limits before new VMs fail to schedule.

### B. VM & Migration Health
4. **Stuck / Slow Live-Migration Watchdog**
   - **Execution Mode:** **Hybrid** (Prometheus `KubeVirtVMIMigrationStuck` alert **or** 10m periodic query on `k8s_objects` for `VirtualMachineInstanceMigration` older than SLA).
   - **Input:** `{"cluster": "<cluster_id>", "namespace": "...", "migration": "..."}`.
   - **Action:** Diagnose dirty-memory convergence, migration bandwidth limits, or target-node scheduling/network issues; escalate or propose remediation.
5. **HA Anti-Affinity Drift Audit**
   - **Execution Mode:** **Periodic Run** (hourly/daily) **+ Post-Failover Event** (when a `Node` recovers or a `VMI` migrates).
   - **Input:** `{"cluster": "<cluster_id>", "affinity_file": "affinity_rules.yaml"}`.
   - **Action:** Verify paired HA VMs (e.g., primary/standby database VMs) have not landed on the same physical node or failure domain after prior reboots or migrations.
6. **Orphaned & Zombie Resource Hygiene**
   - **Execution Mode:** **Periodic Run** (daily or every 6 hours).
   - **Input:** `{"cluster": "<cluster_id>"}`.
   - **Action:** Identify stuck `VolumeAttachment`s, `Evicted`/`Completed` `virt-launcher` pods, or stale `VirtualMachineSnapshot`s consuming quota, and propose cleanup via gated AAP playbooks.

### C. Predictive Node & Platform Health
7. **Predictive Hardware / Node Degradation Cordon**
   - **Execution Mode:** **Event-Driven** (Splunk saved-search webhook on ECC/NVMe/multipath/NIC flap patterns **or** Prometheus `NodeMemoryPressure` / `NodeDiskPressure` alert).
   - **Input:** `{"cluster": "<cluster_id>", "node": "<node_name>", "signal": "..."}`.
   - **Action:** Proactively trigger drain-readiness check and propose an AAP live-migration + cordon workflow *before* the node crashes and hard-kills VMs.
8. **Silent Operator / MCO Rollout Stall Detection**
   - **Execution Mode:** **Hybrid** (Prometheus `ClusterOperatorDegraded` / `MCCDrainStuck` alert **or** 15m periodic sweep of `ClusterOperator` & `MachineConfigPool`).
   - **Input:** `{"cluster": "<cluster_id>", "operator_or_mcp": "..."}`.
   - **Action:** Inspect operator logs in Splunk, `Node` conditions, and `k8s_object_history` to pinpoint the stalled node or failing pod.
9. **ArgoCD / GitOps Drift Auto-Triage**
   - **Execution Mode:** **Event-Driven + Periodic Sweep** (ArgoCD `OutOfSync`/`Degraded` webhook **or** 15m periodic check).
   - **Input:** `{"cluster": "<cluster_id>", "app": "..."}`.
   - **Action:** Correlate `Application` status, `argocd-application-controller` logs, and `k8s_object_history` to identify the exact conflicting resource or admission-webhook failure.
10. **Backup / Snapshot & Certificate Expiry Guard**
    - **Execution Mode:** **Periodic Run** (daily) **+ Alert-Driven** (Prometheus `CertExpiringSoon` / OADP backup failure alert).
    - **Input:** `{"cluster": "<cluster_id>"}`.
    - **Action:** Flag failed `VirtualMachineSnapshot` / OADP backups and approaching certificate expirations, opening pre-emptive tickets or gated AAP renewal jobs.

---

## 3. Additional Pure AI Agent Use Cases (Inside vs. Outside the Clusters)

These use cases specifically benefit from **AI agent reasoning** (cross-signal correlation, unstructured log synthesis, and multi-system judgment) rather than static thresholds or deterministic scripts:

### A. Inside the Cluster Platform
1. **Correlated Alert-Storm / Blast-Radius Root-Cause Triage**
   - **Execution Mode:** **Event-Driven** (Alertmanager alert burst / grouped webhook).
   - **Input:** `{"cluster": "<cluster_id>", "alerts": [...]}`.
   - **Action:** Correlate timestamps across Prometheus, Splunk, and `k8s_objects` to isolate the single upstream cause (e.g., one faulty storage/network node) and suppress downstream noise.
2. **Control Plane (`etcd` / `kube-apiserver` / OVN-K) Latency Triage**
   - **Execution Mode:** **Event-Driven** (Prometheus API/etcd latency SLO alert).
   - **Input:** `{"cluster": "<cluster_id>", "component": "etcd|apiserver|ovn"}`.
   - **Action:** Correlate `etcd` fsync latency (Prometheus), `kube-apiserver` slow-request audit logs (Splunk), and `ClusterOperator` status to separate disk I/O bottlenecks from runaway controllers or webhook loops.
3. **Admission Webhook & API Throttling Triage**
   - **Execution Mode:** **Event-Driven** (webhook timeout / `429 TooManyRequests` spike in Splunk or ArgoCD/MCO failure).
   - **Input:** `{"cluster": "<cluster_id>", "error_pattern": "..."}`.
   - **Action:** Trace `kube-apiserver` logs and webhook pod logs to pinpoint the exact failing validating/mutating webhook or throttling client.
4. **OVN-Kubernetes / Multus / SR-IOV Network Path Triage**
   - **Execution Mode:** **Event-Driven** (connectivity/packet-drop alert or VM NIC failure).
   - **Input:** `{"cluster": "<cluster_id>", "namespace": "...", "vm": "..."}`.
   - **Action:** Join `NodeNetworkConfigurationPolicy`, `NodeNetworkState`, `NetworkAttachmentDefinition`, `ovs-vswitchd`/`ovnkube-node` logs, and host `dmesg` to isolate east-west or secondary-NIC failures.
5. **Noisy-Neighbor VM Contention Analysis**
   - **Execution Mode:** **Event-Driven + Periodic** (VM CPU-steal/I/O-wait alert or performance complaint).
   - **Input:** `{"cluster": "<cluster_id>", "namespace": "...", "vm": "..."}`.
   - **Action:** Inspect all co-located `virt-launcher` pods on the same `Node` (`k8s_objects`) and Prometheus host metrics to identify which sibling VM is starving the target VM.
6. **Post-Upgrade / Post-Patch Regression Validator (OCP / CNV / ODF)**
   - **Execution Mode:** **Event-Driven** (triggered at the end of an OCP/CNV/ODF upgrade wave).
   - **Input:** `{"cluster": "<cluster_id>", "upgrade_window": "..."}`.
   - **Action:** Compare pre/post `ClusterOperator`, `HyperConverged`, `k8s_object_history`, Splunk error rates, and live-migration health to issue a Go/No-Go report before the next cluster wave.

### B. Outside the Clusters (Fleet, ITSM & SRE Operations)
1. **Pre-Page Alert Enrichment & Deduplication**
   - **Execution Mode:** **Event-Driven** (Alertmanager/Splunk webhook before PagerDuty/ServiceNow routing).
   - **Input:** `{"cluster": "<cluster_id>", "alert": {...}}`.
   - **Action:** Run fast read-only triage (`get_cluster_health` + `get_vm_topology` + `k8s_object_history`) and attach root cause + blast radius to the ticket, or auto-close transient/maintenance noise.
2. **Fleet-Wide Cohort & Drift Comparison (150+ Clusters)**
   - **Execution Mode:** **On-Demand / Event-Driven** (triggered when a cluster exhibits anomalous behavior).
   - **Input:** `{"cluster": "<cluster_id>", "version_cohort": "..."}`.
   - **Action:** Compare the failing cluster against healthy sibling clusters on the same OCP/CNV/ODF version to spot config, kernel, or hardware drift.
3. **Change-Risk Advisor (ServiceNow / Jira CR Gate)**
   - **Execution Mode:** **Event-Driven** (ITSM webhook when a Change Request is submitted for review).
   - **Input:** `{"cluster": "<cluster_id>", "change_type": "...", "target": "..."}`.
   - **Action:** Check `node-failure-capacity`, active incidents, ArgoCD sync state, and past incidents in `PostgresStore` to flag hidden risks before approval.
4. **Automated Post-Incident Review (PIR/RCA) & Runbook Evolver**
   - **Execution Mode:** **Event-Driven** (triggered when an incident ticket is resolved/closed).
   - **Input:** `{"thread_id": "...", "incident_id": "..."}`.
   - **Action:** Synthesize `k8s_object_history`, Splunk logs, Prometheus graphs, HITL approvals, and AAP outputs into an RCA draft, and propose updates to `skills/*/SKILL.md`.
5. **Observability Pipeline Self-Healing (`k8s-state-ingestor` / OTel / Splunk)**
   - **Execution Mode:** **Hybrid** (Prometheus `k8s_state_dlq` / consumer-lag alert **or** 10m periodic `cluster_health` check).
   - **Input:** `{"cluster": "<cluster_id>", "stale_reason": "PIPELINE_STALE"}`.
   - **Action:** Diagnose why off-cluster visibility went dark (OTel Collector crash, Kafka lag, DLQ parse error) without falsely assuming the cluster API is down.
6. **VM Right-Sizing & N-1 Capacity Optimization (FinOps)**
   - **Execution Mode:** **Periodic Run** (weekly).
   - **Input:** `{"cluster": "<cluster_id>", "lookback": "14d"}`.
   - **Action:** Compare 7–30 day Prometheus VM usage against `VMI` requests/limits in `k8s_objects` to identify over-provisioned VMs blocking N-1 drain headroom and recommend safe right-sizing.
7. **Compliance, PDB & Out-of-Band Drift Auditor**
   - **Execution Mode:** **Periodic Run** (daily/weekly).
   - **Input:** `{"cluster": "<cluster_id>"}`.
   - **Action:** Audit across the fleet for critical VMs missing `PodDisruptionBudget`s, privileged/unapproved specs, or manual `oc`/`kubectl` changes (`kube-apiserver` audit logs vs. ArgoCD GitOps) for PCI/HIPAA evidence.

---

## 4. Unified Trigger & Input Dispatch Summary

All use cases above enter `run_team_workflow` through one of two dispatch paths:

### A. Event / Webhook Triggers (Real-Time)
| Trigger Source | Example Event / Alert | Target Use Cases | Standard Input Payload |
|---|---|---|---|
| **Alertmanager / Prometheus** | `KubeVirtVMDown`, `KubeVirtVMIMigrationStuck`, `ClusterOperatorDegraded`, `NodeMemoryPressure`, `etcdHighFsyncLatency`, alert bursts | VM stopped, Migration watchdog, OCP Virt triage, Control-plane latency, Blast-radius triage, Pre-page enrichment | `{"cluster": "<id>", "alert": "<name>", "namespace": "...", "vm": "...", "node": "..."}` |
| **Splunk Saved Search Webhook** | `FailedScheduling`, `FailedMount`, `429 TooManyRequests`, ECC/NVMe/NIC `dmesg` errors | VM not starting, Admission webhook throttling, Predictive node cordon | `{"cluster": "<id>", "node": "...", "signal": "<pattern>", "earliest": "-15m"}` |
| **ArgoCD / MCO / Upgrade Pipeline** | `OutOfSync`/`Degraded`, `MachineConfigPool` `Updating=True`, Upgrade wave complete | ArgoCD sync triage, Pre-patching drain gate, Post-upgrade regression validator | `{"cluster": "<id>", "app": "...", "node": "...", "upgrade_window": "..."}` |
| **ITSM (ServiceNow / Jira)** | Change Request submitted, Incident resolved/closed | Change-risk advisor, Automated PIR/RCA & runbook evolver | `{"cluster": "<id>", "change_type": "...", "incident_id": "...", "thread_id": "..."}` |
| **Pipeline Health (`k8s-state-ingestor`)** | `k8s_state_dlq` spike, consumer lag, `PIPELINE_STALE` | Observability pipeline self-healing | `{"cluster": "<id>", "stale_reason": "PIPELINE_STALE"}` |

### B. Periodic Scheduled Runs (Proactive Sweeps)
| Cadence | Target Use Cases | Input Payload |
|---|---|---|
| **Every 10–15 min** | Stuck live-migration watchdog, Silent Operator/MCO stall, ArgoCD drift check, Pipeline health check | `{"cluster": "<id>"}` (across active clusters) |
| **Every 15–30 min** | Continuous N-1 capacity sweeps (`node-failure-capacity`), Storage & CSI saturation check | `{"cluster": "<id>"}` |
| **Every 1–6 hours** | HA anti-affinity drift audit, Orphaned & zombie resource hygiene, OCP Virt health sweep | `{"cluster": "<id>", "affinity_file": "affinity_rules.yaml"}` |
| **Daily / Weekly** | Backup/Snapshot & cert expiry guard, VM right-sizing (FinOps `14d` lookback), Compliance/PDB/audit-drift report | `{"cluster": "<id>", "lookback": "14d"}` |
