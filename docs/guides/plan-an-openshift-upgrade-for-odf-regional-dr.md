# Plan an OpenShift upgrade across an ODF Regional DR estate

<!-- evidence: blocked reason="the upgrade was planned and never run; a lab upgrade would settle it" -->

The order, checks and worker rules for moving a hub and two ODF clusters from OpenShift 4.19 to 4.21 on ROKS. The upgrade was planned, not run.

The in-place upgrade of the estate in the tutorial series was not run. The estate was rebuilt on 4.21 instead, because a failed master KMS enablement on the old clusters blocked the upgrade. The checks in step 1 were run. The upgrade steps are a design that cites IBM and Red Hat documentation.

![Upgrade order: the hub operators first, then the hub, then production, then DR. A DR health check follows each stage.](../images/plan-an-openshift-upgrade-for-odf-regional-dr.drawio.svg)

[Download the diagram (SVG with the draw.io source embedded)](../images/plan-an-openshift-upgrade-for-odf-regional-dr.drawio.svg).

1. Check the baseline: clusters `normal`, DR healthy, Ceph `HEALTH_OK`.
2. Upgrade the hub operators and then the hub.
3. Upgrade the production workers, then check DR.
4. Upgrade the DR workers.
5. Repeat for the second minor version.

## Terms used in this page

- **Minor and patch version:** 4.20 is a minor version after 4.19. 4.19.25 is a patch version.
- **Master and worker update:** ROKS updates the IBM-managed masters with `cluster master update`. Workers update separately.
- **`worker replace --update`:** deletes a VPC virtual worker and creates a new one at the master version.
- **`worker reload`:** reinstalls the same machine. It applies to Classic and VPC bare metal workers.
- **OSD and Ceph backfill:** the storage process on a worker, and the data movement when it returns.
- **DR health gate:** a check that must pass before the next stage.
- **ODF channel:** the operator update stream, such as `stable-4.20`.

## Facts that set the order

- OpenShift supports sequential minor upgrades, so 4.19 to 4.21 is two upgrades: 4.19 to 4.20, then 4.20 to 4.21 (Red Hat OpenShift update documentation).
- ODF's minor version tracks the OpenShift minor version on each managed cluster. On a 4.19 cluster the `odf-operator` package offered only `stable-4.18` and `stable-4.19`. The `stable-4.20` channel appeared only after the cluster moved to 4.20. You confirm the ODF channel after the OpenShift update.
- ACM and the multicluster engine on the hub must support the target OpenShift version before managed clusters move. Check the Red Hat ACM support matrix.
- VPC virtual workers have no in-place update. A worker update deletes the machine and creates a new one. The OSD on that worker is lost, and Ceph backfills onto the new one. Update one worker at a time (IBM Cloud documentation, Updating or replacing VPC worker nodes that use OpenShift Data Foundation).
- For VPC bare metal workers, IBM documents `worker reload`, which reinstalls the same machine.

## Step 1: Check the baseline

Every cluster must be `normal`. A cluster in the middle of a patch shows `warning` with a pending master version. Check state, version and worker drift:

```bash
for cl in <HUB_CLUSTER> <PROD_CLUSTER> <DR_CLUSTER>; do
  ibmcloud oc cluster get --cluster $cl --output json \
    | jq -r '"\(.name): state=\(.state)  master=\(.masterKubeVersion)  target=\(.targetVersion)"'
done
ibmcloud oc workers --cluster <PROD_CLUSTER> --output json | jq -r '.[] | "\(.id)  actual=\(.kubeVersion.actual)  target=\(.kubeVersion.target)"'
```

Each cluster is `normal`, the master version has no pending target, and each worker's `actual` equals its `target`. A cluster whose master shows `A master component operation failed` with a Key Management Service enablement error is blocked. That failure is on the IBM-managed control plane and no worker or master command fixes it. Open an IBM Cloud support case with the incident ID. On the old clusters of this estate, this was the reason the upgrade did not run.

Then check DR and Ceph:

```bash
oc --context=hub get drpolicy odf-dr-policy -o jsonpath='{.status.conditions[?(@.type=="Validated")].status}{"\n"}'
oc --context=hub get drpc demo-dr -n openshift-dr-ops -o custom-columns='NAME:.metadata.name,PHASE:.status.phase,SYNC:.status.lastGroupSyncTime'
for c in prod dr; do
  oc --context=$c get cephcluster -n openshift-storage -o jsonpath='{.items[0].status.ceph.health}{"\n"}'
done
```

The DRPolicy is `Validated`, the DRPC is `Deployed` and not `FailingOver` or `Relocating`, and Ceph shows `HEALTH_OK`. The `dr` cluster had no `rook-ceph-tools` pod, so the CephCluster status is the check that works on both clusters. Do not upgrade while a DRPC is failing over or relocating.

## Step 2: Upgrade the hub operators and the hub

Move the ACM subscription channel to the target, then the ODR hub operator and the ODF Multicluster Orchestrator channels to match the ODF minor. Wait until the CSVs are `Succeeded` and the `MultiClusterHub` is `Running`. Then update the hub master and workers:

```bash
ibmcloud oc cluster master update --cluster <HUB_CLUSTER> --version <TARGET_VERSION>_openshift -f
```

The hub has no ODF, so its workers can be replaced one at a time without waiting for Ceph. Cordon and drain each one to protect the ACM pods. Repeat the baseline DR check after the hub.

## Step 3: Upgrade production, check DR, then upgrade DR

Keep production and DR no more than one minor version apart. Update production's master, then its workers one at a time. Cordon and drain a worker, replace it, wait until the node is `Ready`, wait until Ceph is `HEALTH_OK`, then move to the next worker.

```bash
oc --context=prod adm cordon <NODE>
oc --context=prod adm drain <NODE> --ignore-daemonsets --delete-emptydir-data --force --timeout=15m
ibmcloud oc worker replace --cluster <PROD_CLUSTER> --worker <WORKER_ID> --update -f
```

Check the DRPC and Ceph health after production, then repeat for DR.

## Step 4: Repeat for the second minor version

Run steps 2 and 3 again for 4.20 to 4.21. Confirm the ODF channel for the new minor after each OpenShift update.

## Where these come from

- Red Hat, Updating clusters: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/updating_clusters/index
- IBM Cloud, Updating VPC worker nodes that use ODF: https://cloud.ibm.com/docs/openshift?topic=openshift-ocs-manage-deployment
- IBM Cloud, Updating clusters and worker nodes: https://cloud.ibm.com/docs/openshift?topic=openshift-update
- Red Hat ACM documentation and support matrix: https://docs.redhat.com/en/documentation/red_hat_advanced_cluster_management_for_kubernetes
