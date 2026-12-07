# Tear down the ODF DR layer on three ROKS clusters

<!-- evidence: cited -->

Remove the DR protection, the DR wiring, the DR operators, Submariner and the ACM import, and keep the clusters, ODF and ACM running. Part 1 of 2.

By the end of this tutorial you will have:

- no DRPC, VRG or demo VMs, and no VolumeGroupReplication;
- no MirrorPeer, DRPolicy or DRCluster, and no DR operators on the hub;
- no OADP or OpenShift Virtualization on `prod` and `dr`;
- no Submariner, and only `local-cluster` left in the hub's managed clusters.

![The teardown removes the layers in reverse order of the build: workload, DR wiring, operators, Submariner, then the ACM import. The clusters, ODF and ACM stay.](../images/10-tear-down-the-odf-dr-layer.drawio.svg)

[Download the diagram (SVG with the draw.io source embedded)](../images/10-tear-down-the-odf-dr-layer.drawio.svg). Bold items are removed in this tutorial. Grey items stay.

1. The workload and its DRPC.
2. The DR wiring: DRPolicy, MirrorPeer.
3. The DR operators on the hub, and OADP and OpenShift Virtualization on the clusters.
4. Submariner, and the ACM import of `prod` and `dr`.

## Before you begin

- This removes DR protection and the data of the demo workload. It cannot be undone. Confirm every cluster and name before each step.
- Contexts `hub`, `prod` and `dr` point to the right clusters. Check with `oc --context <name> get nodes`.
- Order matters. Delete a namespace or a cluster before its custom resources are drained, and finalizers stay behind: namespaces stay in `Terminating`, and VPC volumes and security group rules stay in IBM Cloud. Wait for each check before the next step.
- The following steps are complete without any script.

## Terms used in this tutorial

- **Finalizer:** a marker that blocks deletion until a controller clears it.
- **Stuck namespace:** a namespace in `Terminating` because an object inside it still has a finalizer.
- **OLM teardown order:** custom resource, then Subscription, then CSVs, then namespace.
- **Klusterlet:** the ACM agent on a managed cluster. Deleting the `ManagedCluster` removes it.
- **`local-cluster`:** the hub's own entry in its managed clusters. Do not delete it.

## Step 1: Delete the DRPC and the demo workload

Delete the DRPC first. Ramen then unprotects the claims, demotes and removes the VRGs and the VolumeGroupReplication, and releases the RBD mirror. Delete the VMs and the placement objects after that.

```bash
oc --context hub delete drpc demo-dr -n openshift-dr-ops --timeout=300s
for c in prod dr; do oc --context $c get vrg -A; done
oc --context hub delete placement demo-dr-placement-1 -n openshift-dr-ops
oc --context hub delete managedclustersetbinding default -n openshift-dr-ops
PRIMARY=prod
oc --context $PRIMARY delete vm -n demo-dr --all --timeout=180s
oc --context $PRIMARY delete namespace demo-dr --timeout=300s
oc --context dr delete namespace demo-dr --ignore-not-found --timeout=120s
```

Set `PRIMARY` to the cluster that runs the VMs now. The `virt-launcher` pods can hang in `Error` and keep claims mounted, so the namespace never ends. Force-delete them with `oc --context <c> delete pod -n demo-dr -l kubevirt.io=virt-launcher --force --grace-period=0`. The Ramen finalizers keep the claims in `Terminating` for about 5 minutes after the DRPC is gone. Wait. If a claim stays longer than 10 minutes and the VRG is gone, clear its finalizers: `oc --context <c> patch pvc <name> -n demo-dr --type merge -p '{"metadata":{"finalizers":null}}'`. The check passes when `oc --context hub get drpc,vrg -A` and `oc --context prod get vm,pvc -n demo-dr` list nothing.

## Step 2: Delete the DRPolicy and the MirrorPeer

Deleting the MirrorPeer makes the orchestrator remove RBD mirroring, the NooBaa S3 profiles, the DRClusters and the `tokenexchange` add-on.

```bash
oc --context hub delete drpolicy odf-dr-policy --timeout=120s
oc --context hub delete mirrorpeer mirrorpeer-prod-dr --timeout=300s
oc --context hub get drcluster
for c in prod dr; do
  oc --context $c get cephblockpool ocs-storagecluster-cephblockpool -n openshift-storage -o jsonpath='{.spec.mirroring.enabled}{"\n"}'
done
```

`get drcluster` lists nothing. Mirroring shows `false`, or the pool is gone with ODF in part 2 of the teardown. If the MirrorPeer hangs on its finalizer, check that the DRClusters and the `tokenexchange` add-ons are gone, and clear the finalizer with `oc patch` as a last resort.

## Step 3: Remove the DR operators from the hub

`openshift-operators` is shared, so delete the Subscriptions and CSVs and keep the namespace.

```bash
for sub in odf-multicluster-orchestrator openshift-gitops-operator; do
  oc --context hub delete subscription $sub -n openshift-operators --ignore-not-found
done
for csv in $(oc --context hub get csv -n openshift-operators -o jsonpath='{.items[*].metadata.name}' | tr ' ' '\n' | grep -E 'multicluster-orchestrator|odr-hub|gitops'); do
  oc --context hub delete csv $csv -n openshift-operators
done
oc --context hub delete argocd --all -n openshift-gitops --ignore-not-found
oc --context hub delete namespace openshift-gitops openshift-gitops-operator --ignore-not-found --timeout=180s
```

The check `oc --context hub get csv -n openshift-operators | grep -Ei 'multicluster-orch|odr|gitops'` returns nothing, and no `ramen` or `odfmo` pods remain.

## Step 4: Remove OADP and OpenShift Virtualization

Run this on both clusters. Delete the custom resource first, so the operator drains its objects. Delete `openshift-cnv` only after the `HyperConverged` resource is gone. The virt-operator stops mid-drain otherwise, and KubeVirt and CDI finalizers keep the namespace in `Terminating`.

```bash
for c in prod dr; do
  oc --context $c delete dataprotectionapplication velero -n openshift-adp --ignore-not-found --timeout=180s
  oc --context $c delete subscription redhat-oadp-operator -n openshift-adp --ignore-not-found
  for csv in $(oc --context $c get csv -n openshift-adp -o jsonpath='{.items[*].metadata.name}'); do oc --context $c delete csv $csv -n openshift-adp; done
  oc --context $c delete namespace openshift-adp --ignore-not-found --timeout=300s
  oc --context $c delete hyperconverged kubevirt-hyperconverged -n openshift-cnv --ignore-not-found --timeout=600s
  oc --context $c delete subscription hco-operatorhub -n openshift-cnv --ignore-not-found
  for csv in $(oc --context $c get csv -n openshift-cnv -o jsonpath='{.items[*].metadata.name}'); do oc --context $c delete csv $csv -n openshift-cnv; done
  oc --context $c delete namespace openshift-cnv --ignore-not-found --timeout=300s
done
```

The `HyperConverged` drain takes about 90 to 120 seconds. The check `oc --context prod get hyperconverged,dpa -A` lists nothing, and both namespaces are gone on both clusters.

## Step 5: Remove Submariner

Delete the add-on and the configuration of each cluster, then the broker. ACM's Submariner add-on reverses its cloud preparation: it removes the gateway label and the IPsec security group rules.

```bash
for ns in prod dr; do
  oc --context hub delete managedclusteraddon submariner -n $ns --ignore-not-found --timeout=300s
  oc --context hub delete submarinerconfig submariner -n $ns --ignore-not-found
done
oc --context hub delete broker submariner-broker -n default-broker --ignore-not-found
oc --context hub delete namespace default-broker --ignore-not-found --timeout=120s
for c in prod dr; do oc --context $c get ns submariner-operator --ignore-not-found; done
```

The last command prints nothing.

## Step 6: Detach the managed clusters from ACM

Deleting a `ManagedCluster` makes ACM remove the klusterlet from the target. Do not delete `local-cluster`.

```bash
for cl in prod dr; do oc --context hub delete managedcluster $cl --timeout=600s; done
for c in prod dr; do oc --context $c get klusterlet --ignore-not-found; oc --context $c get ns open-cluster-management-agent --ignore-not-found; done
oc --context hub get managedcluster
```

The last command lists only `local-cluster`. If a `ManagedCluster` hangs on its cleanup finalizers because the target is unreachable, remove the klusterlet on the target by hand, or clear the finalizer as a last resort.

## Next steps

- Continue with [Delete the add-ons, clusters and IBM Cloud resources](11-delete-the-clusters-and-ibm-cloud-resources.md).
- To rebuild the DR layer, start at [Connect two ROKS clusters with Submariner over a Transit Gateway](04-connect-clusters-with-submariner.md).

## Where these come from

- Red Hat, Removing operators from a cluster: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/operators/administrator-tasks
