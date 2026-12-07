# Configure ODF Regional DR between two ROKS clusters

<!-- evidence: executed where="hub, prod and dr clusters" date=2026-07-21 -->

Install the DR operators on the hub, pair the production and DR storage with a MirrorPeer, and create a DRPolicy that replicates every 5 minutes. Part 5 of 8.

By the end of this tutorial you will have:

- the ODF Multicluster Orchestrator and OpenShift GitOps running on the hub;
- a MirrorPeer that sets up RBD mirroring between `prod` and `dr`, with two validated DRClusters;
- a DRPolicy `odf-dr-policy` with a 5 minute scheduling interval, in state `Validated`.

![The hub runs the orchestrator, the MirrorPeer and the DRPolicy. They configure RBD mirroring between the production and DR Ceph pools.](../images/05-configure-odf-regional-dr.drawio.svg)

[Download the diagram (SVG with the draw.io source embedded)](../images/05-configure-odf-regional-dr.drawio.svg). Bold items are created in this tutorial. Grey items exist from earlier parts.

1. The DR operators on the hub.
2. The MirrorPeer, which drives mirroring and peering on `prod` and `dr`.
3. The DRPolicy, which sets the replication schedule.

## Before you begin

- You finished [Connect two ROKS clusters with Submariner over a Transit Gateway](04-connect-clusters-with-submariner.md). Both clusters report `connected`.
- NooBaa is `Ready` on `prod` and `dr` ([part 2](02-enable-odf-with-key-protect-encryption.md), step 5). `manageS3: true` stores Ramen metadata in NooBaa. Without it, the MirrorPeer stays at `ExchangingSecret` because the token exchange agent waits for an `odrbucket` bucket claim that cannot bind.
- To protect VMs later, install OpenShift Virtualization on both clusters before this part ([part 6](06-protect-virtual-machines-with-a-drpc.md), step 1). The DRPolicy discovers storage classes when it is created. If OpenShift Virtualization is installed later, part 6 explains how to run the discovery again.

## Terms used in this tutorial

- **Regional DR:** asynchronous replication between two clusters in different regions. Data written since the last cycle can be lost on failover.
- **Ramen:** the open-source disaster recovery orchestrator that ODF and ACM use.
- **MirrorPeer:** the hub object that pairs two ODF clusters for mirroring. `type: async` selects asynchronous replication.
- **DRCluster:** the hub object for one cluster in a DR pair. The MirrorPeer creates it.
- **DRPolicy:** the hub object that names the two DRClusters and the replication interval.
- **RBD mirroring:** Ceph replication of block images between pools in two clusters.
- **Peer class:** the pairing of a storage class on one cluster with the matching class on the other. Ramen finds them on its own.
- **OLM:** Operator Lifecycle Manager. It installs the operators from the subscriptions you create.

## Step 1: Install the DR operators on the hub

Subscribe to the ODF Multicluster Orchestrator and to OpenShift GitOps. OLM installs the `odr-hub-operator` as a dependency of the orchestrator. The orchestrator's `odfmo-controller-manager` crashes in a loop without GitOps because it needs the `ApplicationSet` API. The operators are not installed with ODF or ACM.

```bash
for pkg in odf-multicluster-orchestrator openshift-gitops-operator; do
cat <<EOF | oc --context hub apply -f -
apiVersion: operators.coreos.com/v1alpha1
kind: Subscription
metadata: { name: $pkg, namespace: openshift-operators }
spec: { channel: $( [ $pkg = openshift-gitops-operator ] && echo latest || echo stable-4.21 ), name: $pkg, source: redhat-operators, sourceNamespace: openshift-marketplace, installPlanApproval: Automatic }
EOF
done
```

Wait until the orchestrator, `odr-hub` and GitOps CSVs report `Succeeded`, the CRDs `mirrorpeers`, `drclusters`, `drpolicies` and `drplacementcontrols` exist, and `odfmo-controller-manager` shows `1/1 Running`.

## Step 2: Create the MirrorPeer

The MirrorPeer pairs the two storage clusters. It makes the orchestrator set up RBD mirroring, provider and client peering, the NooBaa S3 profiles and the DRClusters. Apply a clean spec without status or finalizers.

```bash
cat <<'EOF' | oc --context hub apply -f -
apiVersion: multicluster.odf.openshift.io/v1alpha1
kind: MirrorPeer
metadata: { name: mirrorpeer-prod-dr }
spec:
  type: async
  manageS3: true
  items:
  - clusterName: prod
    storageClusterRef: { name: ocs-storagecluster, namespace: openshift-storage }
  - clusterName: dr
    storageClusterRef: { name: ocs-storagecluster, namespace: openshift-storage }
EOF
```

The token exchange agents copy each cluster's S3 secret to the hub once the `odrbucket` bucket claims bind. If the process stalls on an unbound claim, restart the NooBaa operator on that cluster: `oc --context <c> rollout restart deploy/noobaa-operator -n openshift-storage`. If it stalls on a stale reconcile after the secrets sync, restart the orchestrator on the hub: `oc --context hub rollout restart deploy/odfmo-controller-manager -n openshift-operators`.

## Step 3: Wait for the DRClusters

The orchestrator creates one DRCluster per cluster. Wait for both.

```bash
oc --context hub get drcluster
```

`prod` and `dr` appear as `Validated=True` with phase `Available`. The `ramen-hub-operator-config` map then carries the new NooBaa S3 endpoints. Do not apply an old captured DRCluster or DRPolicy. They carry region identifiers and peer class IDs of a previous environment. The orchestrator and Ramen create current ones.

## Step 4: Create the DRPolicy

Apply a minimal DRPolicy. Ramen validates it and discovers the peer classes. `schedulingInterval: 5m` sets the replication cycle to 5 minutes.

```bash
cat <<'EOF' | oc --context hub apply -f -
apiVersion: ramendr.openshift.io/v1alpha1
kind: DRPolicy
metadata: { name: odf-dr-policy }
spec: { drClusters: [prod, dr], schedulingInterval: 5m }
EOF
```

## Step 5: Check the DR configuration

Read the DRPolicy condition and the mirroring flag of the production pool.

```bash
oc --context hub get drpolicy odf-dr-policy -o jsonpath='{.status.conditions[?(@.type=="Validated")].status}{"\n"}'
oc --context prod get cephblockpool ocs-storagecluster-cephblockpool -n openshift-storage -o jsonpath='{.spec.mirroring.enabled}{"\n"}'
```

The first command prints `True`. The second prints `true`. Repeat the second with `--context dr`. The `StorageClusterPeer` shows `Peered`.

The MirrorPeer `.status.phase` stayed at `ExchangingSecret` with a stale `tokenexchange not available` message in the 4.21.9 orchestrator, even when everything worked. The `odfmo-controller-manager` panicked with `index out of range [0] with length 0` while it wrote that status. The pod kept running. Judge this part by `Validated=True`, `mirroring.enabled=true` and `StorageClusterPeer=Peered`, and not by the MirrorPeer phase.

## Next steps

- To undo this part, follow [Tear down the DR layer](10-tear-down-the-odf-dr-layer.md), steps 2 and 3.
- Continue with [Protect virtual machines with a DRPlacementControl](06-protect-virtual-machines-with-a-drpc.md).

## Where these come from

- Red Hat, Configuring ODF disaster recovery for OpenShift workloads (4.21): https://docs.redhat.com/en/documentation/red_hat_openshift_data_foundation/4.21
- Ramen project: https://github.com/RamenDR/ramen
