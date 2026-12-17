# OpenShift Virtualization (KubeVirt) Pre-Upgrade & Drain Stall Triage

Read-only Python automation scripts designed for SREs to validate OpenShift Virtualization clusters before rolling upgrades and quickly diagnose node drain stalls during Machine Config Operator (MCO) updates.

---

## 1. Setup on Bastion Host

Ensure `oc` is logged in to the target cluster context with read access to cluster-scoped and OpenShift Virtualization resources (`nodes`, `co`, `mcp`, `vmi`, `vmim`, `pdb`, `csinode`, `volumeattachment`, `nncp`, `nnce`, etc.).

```bash
mv ocv_preupgrade_check-v2.txt ocv_preupgrade_check.py
mv ocv_drain_triage.txt ocv_drain_triage.py
chmod +x ocv_preupgrade_check.py ocv_drain_triage.py
```

---

## 2. Exit Codes

Both scripts follow consistent exit codes for easy integration into shell gates, Ansible playbooks, or CI/CD pipelines:

| Code | `ocv_preupgrade_check.py` | `ocv_drain_triage.py` |
| :---: | :--- | :--- |
| `0` | **PASS** — No blocking upgrade conditions (warnings may exist) | No active drain stall blockers detected |
| `1` | **FAIL** — One or more drain/upgrade blockers detected | Active drain stall blocker(s) identified |
| `2` | **ERROR** — Failed to query cluster via `oc` | Failed to query cluster via `oc` |

---

## 3. CLI Usage & Flags

### `ocv_preupgrade_check.py` (Pre-Upgrade Validation)

**Standard worker-pool check with evidence file:**
```bash
./ocv_preupgrade_check.py \
  --node-selector "node-role.kubernetes.io/worker=" \
  --max-unavailable 1 \
  --buffer-pct 15 \
  --output /var/tmp/preupgrade_$(date +%Y%m%d_%H%M%S).log
```

**Enforcing a physical SAN/HBA LUN cap per node and scoping to one VM namespace:**
```bash
./ocv_preupgrade_check.py \
  --node-selector "node-role.kubernetes.io/worker=" \
  --max-unavailable 2 \
  --buffer-pct 20 \
  --max-luns-per-node 128 \
  --namespace prod-vms \
  --cnv-namespace openshift-cnv \
  --output /var/tmp/preupgrade_prod_vms.log
```

**Using exit codes as a gate:**
```bash
if ./ocv_preupgrade_check.py --max-unavailable 1 --max-luns-per-node 128 --output /var/tmp/precheck.log; then
  echo "Pre-check passed; safe to proceed."
else
  rc=$?
  echo "Pre-check failed/errored (exit ${rc}). Review /var/tmp/precheck.log."
  exit "${rc}"
fi
```

### `ocv_drain_triage.py` (Active Drain Stall Triage)

**Auto-detect all cordoned (`SchedulingDisabled`) or MCO `Working`/`Degraded` nodes:**
```bash
./ocv_drain_triage.py \
  --output /var/tmp/drain_triage_$(date +%Y%m%d_%H%M%S).log
```

**Inspect a single stuck node:**
```bash
./ocv_drain_triage.py \
  --node worker-07.example.internal \
  --output /var/tmp/drain_triage_worker-07.log
```

### Flag Reference

| Script | Flag | Description |
| :--- | :--- | :--- |
| Both | `--output <path>` | Saves stdout report to a plain-text evidence file |
| Pre-upgrade | `--node-selector <label>` | Filters `oc get nodes` (e.g., `node-role.kubernetes.io/worker=`) |
| Pre-upgrade | `--max-unavailable <int>` | Validates anti-affinity margin and CSI/LUN drain headroom for `N` nodes |
| Pre-upgrade | `--buffer-pct <float>` | Reserves CPU/memory safety buffer % per node during bin-packing (default: `15`) |
| Pre-upgrade | `--max-luns-per-node <int>` | Enforces a hard per-node `VolumeAttachment` cap and simulates drain LUN headroom |
| Pre-upgrade | `--namespace <ns>` | Limits VMI, PVC, PDB, and VMIM checks to a single namespace |
| Pre-upgrade | `--cnv-namespace <ns>` | OpenShift Virtualization namespace (default: `openshift-cnv`) |
| Drain triage | `--node <name>` | Inspects one specific node instead of auto-detecting cordoned/active MCO nodes |

---

## 4. Conditions Covered

### `ocv_preupgrade_check.py`

1. **Cluster Baseline**
   * `ClusterOperators`: flags `Available!=True` or `Degraded=True` (warns on `Progressing=True`).
   * `MachineConfigPools`: flags `Degraded=True`, warns on `Updating=True` and paused/coordination state between `master` and `worker`.
   * `NodeHealthCheck` (NHC): warns if an active (unpaused) NHC targets worker or all nodes.
   * Nodes: flags `NotReady`, warns on pre-existing `SchedulingDisabled`.
2. **Upgrade Gates & OLM**
   * `ClusterVersion`: flags `Upgradeable=False` and `Failing=True`.
   * `InstallPlan`: warns on pending manual approvals (`approved=false` / `RequiresApproval`).
3. **Hardware & OS Health**
   * Node pressure/fault conditions: `MemoryPressure`, `DiskPressure`, `PIDPressure`, `NetworkUnavailable`, `KernelDeadlock`, `ReadonlyFilesystem`, `CorruptDockerOverlay2`.
   * `BareMetalHost` (BMH): flags non-`OK` `operationalStatus` or any `errorType`.
4. **NMState Bare-Metal Networking**
   * `NNCP`: flags `Degraded=True` or `Available=False` (warns on `Progressing=True`).
   * `NNCE`: flags per-node `Failing=True` (warns on `Progressing=True`).
5. **HyperConverged & KubeVirt Readiness**
   * Logs `liveMigrationConfig` (`parallelMigrationsPerCluster`, `parallelOutboundMigrationsPerNode`, `completionTimeoutPerGiB`, `network`).
   * Verifies dedicated live-migration `NetworkAttachmentDefinition` (NAD) exists if configured.
   * Ensures all `virt-handler` pods are `Running` and `Ready`.
6. **Storage & CSI Health**
   * `VolumeAttachment`: flags `attachError` / `detachError`, warns on `attached=False`.
   * CSI/Storage pods: flags unhealthy or unready pods matching common storage drivers.
7. **CSI Volume Limits & Physical LUN Caps**
   * Queries `CSINode` (`spec.drivers[].allocatable.count`) vs. current `VolumeAttachment` count per node/driver (warns at `>=85%`, fails at `100%`).
   * Enforces optional `--max-luns-per-node <N>` total cap per node.
   * Simulates draining the top `--max-unavailable` volume-heavy nodes to confirm remaining ready nodes have enough free CSI/LUN slots.
   * Warns if a CSI driver omits `allocatable.count` and no `--max-luns-per-node` override was provided.
8. **Migrations & Disruption Budgets**
   * Flags any in-flight/stuck `VirtualMachineInstanceMigration` (VMIM).
   * Warns on `PodDisruptionBudgets` with `disruptionsAllowed=0`.
9. **VM Placement, Migration & Storage Constraints**
   * `LiveMigratable=False` conditions on VMIs.
   * Hard `podAntiAffinity` (`requiredDuringSchedulingIgnoredDuringExecution` on `hostname`) deadlock checks.
   * Hard `topologySpreadConstraints` (`DoNotSchedule` on `hostname`).
   * Hard node pinning via `nodeSelector: kubernetes.io/hostname`.
   * Non-migratable `hostDisk`/RDM-style volumes, `emptyDir` warnings, unbound PVCs, and non-`ReadWriteMany` (non-RWX) PVCs/DataVolumes.
10. **Capacity Bin-Packing**
    * First-Fit Decreasing simulation using pod requests and `--buffer-pct` to calculate the drain ceiling and recommend a safe worker `maxUnavailable`.

### `ocv_drain_triage.py`

1. **Node Detection**: Auto-detects `SchedulingDisabled` or MCO `Working`/`Degraded` nodes (or targets `--node`).
2. **Movable Pod Isolation**: Filters out `DaemonSet` pods and static mirror pods to focus strictly on eviction blockers.
3. **VM Migration Blockers**: Flags `virt-launcher` pods where the VMI reports `LiveMigratable=False` or has no active VMIM (e.g., `evictionStrategy=None`).
4. **Active VMIM & Scheduler Events**: Lists active/stuck VMIM phases and pulls the last 5 `Warning` events in the namespace matching the VMI or VMIM name (e.g., `FailedScheduling` due to anti-affinity, CPU/RAM, or volume limits).
5. **Blocking PDBs**: Flags `PodDisruptionBudgets` with `disruptionsAllowed=0` in affected namespaces.
6. **Stuck Storage**: Flags `VolumeAttachments` on the draining node with `detachError` or `attachError`.
7. **MCO Controller Logs**: Pulls the last 10 matching `drain`, `evict`, `error`, or `timeout` lines from `machine-config-controller`.

---

## 5. Do These Scripts Cover *All* Conditions?

They cover the **vast majority of Kubernetes and OpenShift API-level upgrade and drain blockers**, but they do not cover everything out of the box. Key gaps to keep in mind:

* **Hypervisor-Level Migration Stalls (`virsh` / `libvirt`)**: `ocv_drain_triage.py` does not yet run `oc debug node/<node>` to inspect `virsh domjobinfo` for dirty memory page rates, bandwidth saturation, or post-copy stalls.
* **Non-Eviction Pod States**: The triage script intentionally skips general `CrashLoopBackOff`, `ImagePullBackOff`, and `Pending` pods unless they are actively blocking eviction on the draining node.
* **External Infrastructure**: Out-of-band SAN array/switch zoning issues, physical HBA link drops, and BMC/IPMI/Redfish firmware faults are not directly queried (only surfaced indirectly via `BMH` status or `VolumeAttachment` errors).
* **Dedicated Live-Migration Network MTU / Connectivity**: While the pre-check verifies the migration `NAD` exists, it does not run active east-west ping/MTU checks between nodes over the migration VLAN.
* **etcd & Backup Verification**: Cluster-level etcd health, quorum latency, and pre-upgrade etcd backup verification are not included.
* **Guest OS / Workload Readiness**: Guest agent health and application-level cutover tolerances (e.g., sensitive real-time workloads) are outside Kubernetes API scope.
