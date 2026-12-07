# Fail over protected VMs to DR and relocate them back

<!-- evidence: executed where="hub, prod and dr clusters" date=2026-07-23 -->

Fail over the protected VMs from production to DR, clear the old primary, wait for reverse replication, then relocate the VMs back. Part 7 of 8.

By the end of this tutorial you will have:

- a checked starting state: the DRPC protected, the VRGs in the right roles, a recent sync;
- the two VMs running on `dr` after a failover, with the old workload on `prod` removed;
- the VMs running on `prod` again after a relocate, with replication back to `Protected=True`.

![Failover moves the workload from production to DR. After clean-up, relocate moves it back. The hub patches the DRPC for each action.](../images/07-fail-over-and-relocate-protected-vms.drawio.svg)

[Download the diagram (SVG with the draw.io source embedded)](../images/07-fail-over-and-relocate-protected-vms.drawio.svg). Bold items are the actions in this tutorial.

1. Failover: the hub sets the DRPC action to `Failover`. The VMs start on `dr` from the last replicated disk state.
2. Clean-up: you delete the VMs on `prod`, so the disks demote and reverse replication starts.
3. Relocate: the hub sets the action to `Relocate`. The VMs start on `prod` again.

## Before you begin

- You finished [Protect virtual machines with a DRPlacementControl on ODF](06-protect-virtual-machines-with-a-drpc.md).
- The `hub`, `prod` and `dr` contexts work, with `cluster-admin`.
- A failover recovers the data of the last completed replication cycle. With a 5 minute interval, up to about 5 minutes of writes can be lost. A relocate makes a final synchronization first and loses nothing.
- A fault on a production cluster that can still be reached is simulated here. In a real outage, step 2 is not possible and not needed.

## Terms used in this tutorial

- **Failover:** moves the workload to the DR cluster from the last replicated state. It is the action for a lost primary.
- **Relocate:** moves the workload back after a final synchronization. It needs both clusters healthy.
- **`WaitOnUserToCleanUp`:** the DRPC progression where Ramen waits for you to delete the workload on the old primary. Ramen does not touch a discovered application on the old cluster.
- **Reverse replication:** after a failover the DR cluster becomes primary and replicates back to production.
- **`lastGroupSyncTime`:** the time of the last completed replication cycle of the protected volume group.
- **`virt-launcher`:** the pod that runs one VM.
- **Finalizer:** a marker that keeps an object from being deleted until a controller clears it. Ramen sets finalizers on the disk claims.

## Step 1: Check the starting state

Check that the DRPC is protected, the VRGs hold the right roles and a recent sync exists. Save the DRPC so you can compare it later.

```bash
oc --context hub get drpc demo-dr -n openshift-dr-ops -o yaml > drpc-backup.yaml
oc --context hub get drpc demo-dr -n openshift-dr-ops -o jsonpath='{.status.conditions[?(@.type=="Protected")].status}{"\n"}'
oc --context prod get vrg -A
oc --context dr get vrg -A
oc --context prod get volumegroupreplication -n demo-dr
```

`Protected` is `True`. The VRG is `Primary` on `prod` and `Secondary` on `dr`. The VolumeGroupReplication is `Primary` with `Degraded=False`. Compare `lastGroupSyncTime` with the current time. It is less than one interval old.

## Step 2: Fail over to DR

Patch the DRPC. `failoverCluster: dr` names the target.

```bash
oc --context hub patch drpc demo-dr -n openshift-dr-ops --type merge -p '{"spec":{"action":"Failover","failoverCluster":"dr"}}'
```

The DRPC phase moves from `FailingOver` to `FailedOver`. The VRG on `dr` becomes `Primary`, and the VMs are restored and `Running` on `dr` in about 2 to 3 minutes. The DRPC then stops at `WaitOnUserToCleanUp`.

## Step 3: Clean up the old primary

Production is still up in this test. Delete the stale VMs on it. Reverse replication from `dr` to `prod` cannot start while the old workload holds the disks.

```bash
oc --context prod delete vm -n demo-dr --all
```

The production disk claims stay in `Terminating` for about 5 minutes. Ramen's `pvc-vr-protection` and `vgr-protection` finalizers clear while the volume group replication demotes to `Secondary`. Wait for it. The DRPC then reports `FailedOver` and `Completed` with `PeerReady=True`, and the VRG on `prod` is `Secondary`.

## Step 4: Wait for reverse replication

The DRPC reaches `Protected=True` with a fresh `lastGroupSyncTime` after one mirror cycle of about 5 minutes. Do not relocate before it does.

```bash
oc --context hub get drpc demo-dr -n openshift-dr-ops -o custom-columns='PHASE:.status.phase,PROT:.status.conditions[?(@.type=="Protected")].status,SYNC:.status.lastGroupSyncTime'
```

## Step 5: Relocate to production

Patch the DRPC with `Relocate` and the preferred cluster.

```bash
oc --context hub patch drpc demo-dr -n openshift-dr-ops --type merge -p '{"spec":{"action":"Relocate","preferredCluster":"prod"}}'
```

The DRPC moves to `Relocating` and stops again at `WaitOnUserToCleanUp`.

## Step 6: Clean up the relocate source

Delete the VMs on `dr`.

```bash
oc --context dr delete vm -n demo-dr --all
```

The `virt-launcher` pods can hang in `Error` after the VMs are deleted. They keep the disk claims mounted, and the relocate stays at `WaitOnUserToCleanUp` indefinitely. If that happens, force-delete them. The relocate then finished within about a minute.

```bash
oc --context dr delete pod -n demo-dr -l kubevirt.io=virt-launcher --force --grace-period=0
```

## Step 7: Check the result

The DRPC shows `Relocated` and `Completed`. The VMs are `Running` on `prod`. The VRG on `prod` is `Primary` and the VRG on `dr` is `Secondary`. After one more cycle, `Protected` is `True` with a current `lastGroupSyncTime`.

```bash
oc --context hub get drpc demo-dr -n openshift-dr-ops -o custom-columns='PHASE:.status.phase,PROG:.status.progression,PROT:.status.conditions[?(@.type=="Protected")].status,SYNC:.status.lastGroupSyncTime'
oc --context prod get vm -n demo-dr
```

A cycle in this series moved the VMs to `dr` and back to `prod` with no data loss.

## Next steps

- If a step stalls, read [Fix a stuck failover or relocate](09-fix-a-stuck-failover-or-relocate.md).
- To remove the environment, follow [Tear down the DR layer](10-tear-down-the-odf-dr-layer.md).

## Where these come from

- Red Hat, ODF disaster recovery, failover and relocate: https://docs.redhat.com/en/documentation/red_hat_openshift_data_foundation/4.21
