# Fix a stuck DR failover or relocate on ODF and ROKS

<!-- evidence: cited -->

A DRPC that stays at FailingOver or Relocating, VMs that do not start on the target, or a DRPC that stays at Protected False. Find the cause and apply the fix.

These fixes were applied to a VolSync-based protection of the demo VMs, and several also apply to the RBD mirroring setup in [part 7](07-fail-over-and-relocate-protected-vms.md). Each section names what you see, why it happens and the fix.

![Where the stuck states occur: the hub DRPC, the Ramen operator on the target cluster, the VRG, Velero and the VM disk claims.](../images/09-fix-a-stuck-failover-or-relocate.drawio.svg)

[Download the diagram (SVG with the draw.io source embedded)](../images/09-fix-a-stuck-failover-or-relocate.drawio.svg). Each numbered item is a place where a stuck state shows.

1. The DRPC on the hub shows the phase.
2. The Ramen operator on the target cluster holds an error counter.
3. The VRG and the disk claims on the target cluster hold the replication state.
4. Velero and its backups capture the VM definitions.
5. The `virt-launcher` pods hold the disk claims mounted.

## Terms used in this page

- **Ramen spoke operator:** `ramen-dr-cluster-operator` in `openshift-dr-system` on each managed cluster. It does the work the hub asks for.
- **Error counter:** a count of failed reconcile attempts that Ramen keeps. After the maximum it stops trying, even when the cause is gone.
- **BSL:** Velero `BackupStorageLocation`, the S3 target for backups.
- **`runStrategy`:** the VM field that says whether KubeVirt keeps the VM running. `Halted` means stopped.
- **`volumeMode`:** `Block` for raw VM disks, `Filesystem` otherwise.

## The DRPC stays at FailingOver or Relocating

**What is happening.** The DRPC phase does not move for more than 15 minutes.

**Why.** The Ramen spoke operator keeps an error counter across reconcile loops. After the counter reaches its maximum, the operator makes no progress, even when the underlying problem is fixed.

**Fix.** Delete the Ramen pod on the target cluster, which resets the counter. Do not use `oc rollout restart`. OLM-managed deployments can block it.

```bash
oc --context dr delete pod -n openshift-dr-system -l app=ramen-dr-cluster
```

For a relocate, run the same command on `prod`. Read the hub log for orchestration errors: `oc --context hub logs -n openshift-operators deployment/ramen-hub-operator --tail=100`.

## VMs do not start on the target because the disk is in Filesystem mode

**What is happening.** VMs fail to start, the disk claims show `volumeMode: Filesystem`, or VolSync destination pods crash with block errors.

**Why.** VM disks use `Block`. In the VolSync setup, Ramen did not pass the volume mode to the replication destination, so the target created `Filesystem` claims. This happened at every stage: failover restore, reverse replication, and replication after relocate.

**Fix.** Check the modes first.

```bash
oc --context dr get pvc -n <NAMESPACE> -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.spec.volumeMode}{"\n"}{end}'
```

Every claim must show `Block`. If claims restored from snapshots show `Filesystem`, allow the mode change on the snapshot contents.

```bash
for vsc in $(oc --context dr get volumesnapshotcontent -o name); do
  oc --context dr annotate "$vsc" snapshot.storage.kubernetes.io/allow-volume-mode-change=true --overwrite
done
```

If that does not help, as for replication destination claims, scale the Ramen operator on the target to zero, delete the failed pods and the `Filesystem` claims, recreate the claims with `volumeMode: Block` and the labels `app`, `ramendr.openshift.io/owner-name` and `ramendr.openshift.io/owner-namespace-name`, then scale Ramen back to one. Without those labels the VRG reports no protected claims.

## The DRPC stays at Protected False because Velero backups failed

**What is happening.** The VRG shows `KubeObjectsReady=False` with reason `Error`, and `ClusterDataProtected=False` with `KubeObjectsCaptureNotStarted`. The Ramen log shows `BSL not available for backup creation` or `backupFailedValidation`.

**Why.** A Velero Backup object created while the BSL was unavailable keeps its `FailedValidation` status for good. Ramen checks those stale objects instead of creating new ones, and its error counter has reached the maximum.

**Fix.** Do both steps. Deleting only the backups, or only the Ramen pod, is not enough.

```bash
oc --context prod delete backup.velero.io -n openshift-adp --all
oc --context prod delete pod -n openshift-adp -l app.kubernetes.io/name=velero
oc --context prod get bsl -n openshift-adp
oc --context prod delete pod -n openshift-dr-system $(oc --context prod get pod -n openshift-dr-system -o name | grep ramen)
```

Wait about 30 seconds after the Velero pod restarts, until each BSL is `Available`, then delete the Ramen pod.

## A relocate stays stuck because VMs are still running on the source

**What is happening.** The DRPC stays at `Relocating`, the log shows quiesce errors, or VMs still run on the source.

**Why.** Ramen did not stop the VMs. Running VMs hold the disk mounts, which blocks the final synchronization.

**Fix.** Stop the VMs, wait for the VMIs to end, and delete failed `virt-launcher` pods. Use `runStrategy: Halted`. The `running` field is deprecated in newer KubeVirt.

```bash
oc --context dr patch vm <VM_NAME> -n <NAMESPACE> --type merge -p '{"spec":{"runStrategy":"Halted"}}'
oc --context dr get vmi -n <NAMESPACE>
oc --context dr delete pods -n <NAMESPACE> --field-selector=status.phase=Failed
```

## The final sync is blocked by a finalizer or an owner reference error

**What is happening.** The relocate stays stuck after the VMs are stopped. The Ramen log shows `cannot set blockOwnerDeletion if an ownerReference refers to a resource you can't set finalizers on`.

**Why.** The final sync creates a temporary claim and hits an RBAC error on the owner reference. The sync needs the original claims deleted first.

**Fix.** Remove the Ramen finalizers from the claims so they can be deleted. Removing finalizers skips Ramen's clean-up of that claim.

```bash
oc --context dr patch pvc <PVC_NAME> -n <NAMESPACE> --type json -p '[{"op":"remove","path":"/metadata/finalizers"}]'
```

## VMs show Stopped after a relocate

**What is happening.** The relocate finished, but the VMs on the target show `Stopped`.

**Why.** Velero captured the VM definition with `runStrategy: Halted`, from a manual stop in the test, and restored it as it was.

**Fix.** Set the strategy back.

```bash
oc --context prod patch vm <VM_NAME> -n <NAMESPACE> --type merge -p '{"spec":{"runStrategy":"Always"}}'
```

## Orphaned virt-launcher pods break the object capture

**What is happening.** After a relocate, Velero captures fail with `container not found ("compute")`. With the capture set to fail on any error, backups end as `PartiallyFailed` and the DRPC stays at `Protected False`.

**Why.** Velero restored old `virt-launcher` pods from the DR backup next to the new VMs. The pods carry freeze and unfreeze hooks but have no running `compute` container.

**Fix.** Force-delete the orphaned pods, change `captureInterval` on the VRG so its generation increases, and delete the Ramen pod.

```bash
oc --context prod delete pod -n <NAMESPACE> -l kubevirt.io=virt-launcher --force --grace-period=0
```

## Next steps

- Return to [Fail over protected VMs to DR and relocate them back](07-fail-over-and-relocate-protected-vms.md).
- For Submariner connection problems, read https://submariner.io/operations/troubleshooting/.

## Where these come from

- Red Hat, ODF disaster recovery: https://docs.redhat.com/en/documentation/red_hat_openshift_data_foundation/4.21
- Velero documentation: https://velero.io/docs/
