# Protect virtual machines with a DRPlacementControl on ODF

<!-- evidence: executed where="hub, prod and dr clusters" date=2026-07-23 -->

Install OpenShift Virtualization and OADP on both clusters, run two CentOS VMs on production, and protect them with a DRPlacementControl. Part 6 of 8.

By the end of this tutorial you will have:

- OpenShift Virtualization and OADP (Velero) running on `prod` and `dr`;
- two CentOS VMs (Stream 9 and Stream 10) running on `prod` in the namespace `demo-dr`;
- a DRPlacementControl (DRPC) in state `Deployed` with `Protected=True` and a current group sync time.

![The two VMs on production are protected by a DRPC on the hub. Ramen replicates their disks with RBD mirroring to the DR cluster and stores the VM definitions in NooBaa S3.](../images/06-protect-virtual-machines-with-a-drpc.drawio.svg)

[Download the diagram (SVG with the draw.io source embedded)](../images/06-protect-virtual-machines-with-a-drpc.drawio.svg). Bold items are created in this tutorial. Grey items exist from earlier parts.

1. The VMs run on production with disks on `ocs-storagecluster-ceph-rbd-virtualization`.
2. The DRPC on the hub tells Ramen which namespace and which PVCs to protect.
3. Ramen mirrors the disks to the DR cluster. OADP stores the VM definitions in S3.

## Before you begin

- You finished [Configure ODF Regional DR between two ROKS clusters](05-configure-odf-regional-dr.md). The DRPolicy is `Validated`.
- Contexts `hub`, `prod` and `dr` for `oc`, as in the earlier parts.
- Step 3 gives the VM definitions in full. They are also in the public repository <https://github.com/commsology/draas-odf> as `build-odf-prod-dr/manifests/demo-vms.yaml`, so you can apply the file instead of typing it.

## Terms used in this tutorial

- **OpenShift Virtualization:** the product that runs KVM VMs on OpenShift. It is based on KubeVirt. VMs run on the `bx2.16x64` virtual server workers in this series.
- **`HyperConverged`:** the resource that deploys OpenShift Virtualization.
- **OADP and Velero:** the OpenShift API for Data Protection. Velero backs up Kubernetes objects. Ramen uses it to save the VM definitions to S3.
- **DataVolume and CDI:** the Containerized Data Importer clones a boot image into a disk. CDI sets the label `app` on the disk claim to its own value.
- **DRPC:** `DRPlacementControl`. It protects one application, names its policy and preferred cluster, and starts failover and relocate.
- **VRG:** `VolumeReplicationGroup`. The managed-cluster object that tracks the replication of a set of PVCs.
- **VGR:** `VolumeGroupReplication`. The grouped RBD mirror that protects the VM disks.
- **Placement:** the ACM object that chooses the cluster for the application.
- **Discovered application:** a workload that already runs on a cluster. The DRPC protects it by namespace and label. ACM does not deploy it.

## Step 1: Install OpenShift Virtualization on both clusters

The VMs must be able to run on both sides, so install it on `prod` and `dr`. On `dr` it also makes the `-virtualization` storage class a valid peer class. Create the namespace `openshift-cnv`, an OperatorGroup that targets it, and a subscription to `kubevirt-hyperconverged` on channel `stable`. Run the commands for `prod` and again for `dr`, with `<c>` set to the context name.

```bash
cat <<'EOF' | oc --context <c> apply -f -
apiVersion: v1
kind: Namespace
metadata: { name: openshift-cnv }
---
apiVersion: operators.coreos.com/v1
kind: OperatorGroup
metadata: { name: kubevirt-hyperconverged-group, namespace: openshift-cnv }
spec: { targetNamespaces: [openshift-cnv] }
---
apiVersion: operators.coreos.com/v1alpha1
kind: Subscription
metadata: { name: hco-operatorhub, namespace: openshift-cnv }
spec: { channel: stable, name: kubevirt-hyperconverged, source: redhat-operators, sourceNamespace: openshift-marketplace, installPlanApproval: Automatic }
EOF
```

When the subscription CSV reports `Succeeded`, create the `HyperConverged` resource.

```bash
oc --context <c> apply -f - <<'EOF'
apiVersion: hco.kubevirt.io/v1beta1
kind: HyperConverged
metadata: {name: kubevirt-hyperconverged, namespace: openshift-cnv}
spec: {}
EOF
```

Wait until `HyperConverged` shows `Available=True` and KubeVirt shows `Deployed`. ODF then creates the `ocs-storagecluster-ceph-rbd-virtualization` storage class. If you install OpenShift Virtualization after the DRPolicy exists, the policy has only the `ceph-rbd` and `cephfs` peer classes. Once it runs on both clusters, restart the controllers so Ramen discovers the class again:

```bash
oc --context hub rollout restart deploy/odfmo-controller-manager deploy/ramen-hub-operator -n openshift-operators
oc --context hub get drpolicy odf-dr-policy -o jsonpath='{.status.async.peerClasses[*].storageClassName}'
```

The list includes `ocs-storagecluster-ceph-rbd-virtualization`.

## Step 2: Install OADP on both clusters

Ramen's `kubeObjectProtection` captures the VM definitions with Velero. Install the `redhat-oadp-operator` from channel `stable` into `openshift-adp`, then create a DataProtectionApplication.

```bash
cat <<'EOF' | oc --context <c> apply -f -
apiVersion: v1
kind: Namespace
metadata: { name: openshift-adp }
---
apiVersion: operators.coreos.com/v1
kind: OperatorGroup
metadata: { name: redhat-oadp-operator-group, namespace: openshift-adp }
spec: { targetNamespaces: [openshift-adp] }
---
apiVersion: operators.coreos.com/v1alpha1
kind: Subscription
metadata: { name: redhat-oadp-operator, namespace: openshift-adp }
spec: { channel: stable, name: redhat-oadp-operator, source: redhat-operators, sourceNamespace: openshift-marketplace, installPlanApproval: Automatic }
EOF
```

`noDefaultBackupLocation: true` lets Ramen create its own backup locations from the S3 profiles. `backupImages: false` is required with it.

```bash
oc --context <c> apply -f - <<'EOF'
apiVersion: oadp.openshift.io/v1alpha1
kind: DataProtectionApplication
metadata: {name: velero, namespace: openshift-adp}
spec:
  backupImages: false
  configuration:
    velero:
      defaultPlugins: [openshift, csi, aws]
      noDefaultBackupLocation: true
EOF
```

When Velero shows `1/1`, delete the `ramen-dr-cluster-operator` pod on that cluster so its REST mapper loads the Velero CRDs. `rollout restart` does not work because OLM reverts it.

```bash
oc --context <c> delete pod -n openshift-dr-system $(oc --context <c> get po -n openshift-dr-system | grep ramen-dr-cluster | awk '{print $1}')
```

## Step 3: Deploy the VMs

Create the namespace and apply the VMs on production. This creates two VMs, `centos-stream9-moccasin-bass-44` and `centos-stream10-bronze-capybara-38`. Both carry the label `app: dr-test-vms`, run on the `u1.medium` instance type, and have a 30 GiB disk on `ocs-storagecluster-ceph-rbd-virtualization`. The cloud-init section holds no credentials. To log in to a guest, add an SSH key under `ssh_authorized_keys`. The failover test does not need a login. Wait until the VMs show `Running`. The DataVolumes clone from the `centos-stream9` and `centos-stream10` boot sources, which import by themselves once OpenShift Virtualization is up.

```bash
oc --context prod create ns demo-dr
vm() { # arguments: VM name, CentOS Stream number
oc --context prod apply -f - <<YAML
apiVersion: kubevirt.io/v1
kind: VirtualMachine
metadata:
  name: $1
  namespace: demo-dr
  labels:
    app: dr-test-vms
spec:
  dataVolumeTemplates:
  - metadata:
      name: $1-volume
      labels:
        app: dr-test-vms
    spec:
      sourceRef:
        kind: DataSource
        name: centos-stream$2
        namespace: openshift-virtualization-os-images
      storage:
        storageClassName: ocs-storagecluster-ceph-rbd-virtualization
        resources:
          requests:
            storage: 30Gi
  instancetype:
    kind: virtualmachineclusterinstancetype
    name: u1.medium
  preference:
    kind: virtualmachineclusterpreference
    name: centos.stream$2
  runStrategy: Always
  template:
    metadata:
      labels:
        app: dr-test-vms
        network.kubevirt.io/headlessService: headless
    spec:
      architecture: amd64
      domain:
        devices:
          autoattachPodInterface: false
          interfaces:
          - masquerade: {}
            name: default
        machine:
          type: pc-q35-rhel9.4.0
        resources: {}
      networks:
      - name: default
        pod: {}
      subdomain: headless
      volumes:
      - dataVolume:
          name: $1-volume
        name: rootdisk
      - cloudInitNoCloud:
          userData: |
            #cloud-config
        name: cloudinitdisk
YAML
}
vm centos-stream9-moccasin-bass-44 9
vm centos-stream10-bronze-capybara-38 10
```

## Step 4: Relabel the disk claims

CDI sets the label `app=containerized-data-importer` on each disk claim. The DRPC selects claims with `app=dr-test-vms`, so it matches none. After the clones show `Succeeded`, restore the label.

```bash
for p in $(oc --context prod get pvc -n demo-dr -o name); do oc --context prod label $p -n demo-dr app=dr-test-vms --overwrite; done
```

## Step 5: Create the hub resources and the DRPC

Create a `ManagedClusterSetBinding` for the `default` set, a Placement named `demo-dr-placement-1` and the DRPC `demo-dr`, all in `openshift-dr-ops`. The Placement must carry the annotation `cluster.open-cluster-management.io/experimental-scheduling-disable: "true"` from the start. Without it, ACM schedules a stale placement decision for two clusters, and Ramen rejects it with `multiple placements found`.

The DRPC selects the disk claims and the VM definitions by the label `app=dr-test-vms`. `preferredCluster: prod` makes `prod` the primary cluster.

```bash
oc --context hub create ns openshift-dr-ops --dry-run=client -o yaml | oc --context hub apply -f -
cat <<'EOF' | oc --context hub apply -f -
apiVersion: cluster.open-cluster-management.io/v1beta2
kind: ManagedClusterSetBinding
metadata: { name: default, namespace: openshift-dr-ops }
spec: { clusterSet: default }
---
apiVersion: cluster.open-cluster-management.io/v1beta1
kind: Placement
metadata:
  name: demo-dr-placement-1
  namespace: openshift-dr-ops
  annotations:
    cluster.open-cluster-management.io/experimental-scheduling-disable: "true"
spec:
  clusterSets: [default]
  predicates:
  - requiredClusterSelector:
      labelSelector:
        matchExpressions: [{ key: name, operator: In, values: [prod, dr] }]
---
apiVersion: ramendr.openshift.io/v1alpha1
kind: DRPlacementControl
metadata: { name: demo-dr, namespace: openshift-dr-ops }
spec:
  drPolicyRef: { apiVersion: ramendr.openshift.io/v1alpha1, kind: DRPolicy, name: odf-dr-policy }
  placementRef: { apiVersion: cluster.open-cluster-management.io/v1beta1, kind: Placement, name: demo-dr-placement-1, namespace: openshift-dr-ops }
  preferredCluster: prod
  protectedNamespaces: [demo-dr]
  pvcSelector:
    matchExpressions: [{ key: app, operator: In, values: [dr-test-vms] }]
  kubeObjectProtection:
    captureInterval: 5m0s
    kubeObjectSelector:
      matchExpressions: [{ key: app, operator: In, values: [dr-test-vms] }]
EOF
```

If the DRPC stays at `SettingUpVolSyncDest` with `protectedPVCs=[]`, the VRG's peer classes were fixed at creation without `-virtualization`. Fix step 1, then delete and recreate the DRPC. Nothing is protected yet, so this is safe. The new VRG gets all three peer classes and protects the RBD disks with VolumeGroupReplication.

## Step 6: Check the protection

Read the VMs, the DRPC status and the VolumeGroupReplication.

```bash
oc --context prod get vm -n demo-dr
oc --context hub get drpc demo-dr -n openshift-dr-ops -o custom-columns='PHASE:.status.phase,PROG:.status.progression,PROT:.status.conditions[?(@.type=="Protected")].status,SYNC:.status.lastGroupSyncTime'
oc --context prod get volumegroupreplication -n demo-dr
```

The VMs are `Running`. The DRPC shows phase `Deployed`, progression `Completed`, `Protected` `True` and a current `lastGroupSyncTime`. The protected claims use the VolumeReplication scheme, so `protectedByVolSync` is empty. The VolumeGroupReplication is `Primary` with `Degraded=False`.

## Next steps

- To undo this part, follow [Tear down the DR layer](10-tear-down-the-odf-dr-layer.md), step 1.
- Continue with [Fail over to DR and relocate back](07-fail-over-and-relocate-protected-vms.md).

## Where these come from

- Red Hat OpenShift Virtualization documentation: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/virtualization/index
- Red Hat, OADP: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/backup_and_restore/oadp-application-backup-and-restore
- Red Hat ACM, Placement: https://docs.redhat.com/en/documentation/red_hat_advanced_cluster_management_for_kubernetes/2.16
