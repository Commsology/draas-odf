# Understand ACM architecture for ODF Regional DR on ROKS

<!-- evidence: cited -->

The components, objects, networking and sizing of an ACM hub that coordinates ODF Regional DR on IBM Cloud ROKS, with the design requirements.

This is a reference for architects. ACM facts cite the Red Hat ACM 2.15 documentation and the ODF 4.20 documentation. The tutorial series builds the same architecture with ACM 2.16 and ODF 4.21 in [Create three OpenShift clusters for ODF Regional DR](../tutorials/01-create-three-openshift-clusters-for-odf-dr.md).

![An ACM hub with the DR orchestration components manages a primary and a secondary cluster. A klusterlet on each managed cluster connects to the hub on port 6443.](../images/understand-acm-architecture-for-odf-dr.drawio.svg)

[Download the diagram (SVG with the draw.io source embedded)](../images/understand-acm-architecture-for-odf-dr.drawio.svg).

1. The hub runs ACM, the multicluster engine, the Ramen hub operator and the ODF Multicluster Orchestrator.
2. Each managed cluster runs a klusterlet, the ODF DR cluster operator and, for VolSync, VolSync.
3. Replication and management traffic cross a Transit Gateway between the VPCs.

## Terms used in this page

- **ACM:** Red Hat Advanced Cluster Management for Kubernetes. It manages many OpenShift clusters from one hub.
- **Hub and managed cluster:** the hub makes decisions. Managed clusters run workloads and report to the hub.
- **ROKS:** Red Hat OpenShift on IBM Cloud. IBM manages the control plane.
- **Operator, CRD, CR:** an operator manages software on a cluster. A custom resource definition (CRD) defines a new object type. A custom resource (CR) is one object of that type.
- **Namespace:** a partition of a cluster.
- **PVC:** a persistent volume claim. A request for storage.
- **ODF:** OpenShift Data Foundation, storage built on Ceph.
- **GitOps and ApplicationSet:** a model where Git holds the desired state. An ApplicationSet generates application deployments for selected clusters.
- **Placement:** the ACM object that selects clusters.
- **mTLS:** mutual TLS. Both sides check each other's certificate.
- **Transit Gateway:** the IBM Cloud service that routes between VPCs.
- **ManifestWork:** an object the hub uses to deliver Kubernetes manifests to a managed cluster.

## Product overview

ACM provides lifecycle management, policy governance and application deployment across OpenShift clusters. In ODF DR it coordinates failover and failback between managed clusters. ACM 2.15 added a fleet virtualization view of VMs across managed clusters and VM right-sizing recommendations, and made managed cluster migration generally available with Multicluster Global Hub 1.6.0.

## Components

The hub components make decisions. The managed cluster components apply them and report back.

| Hub component | Namespace | Purpose |
|---|---|---|
| `MultiClusterHub` | `open-cluster-management` | Installs the ACM operators |
| Multicluster engine | `multicluster-engine` | Cluster import and lifecycle |
| `klusterlet-addon-controller` | `open-cluster-management` | Installs add-ons on managed clusters |
| Placement API | `open-cluster-management` | Chooses clusters for an application |
| ManifestWork controller | `open-cluster-management` | Delivers manifests |
| Policy framework | `open-cluster-management` | Enforces configuration standards |
| Ramen hub operator | `openshift-dr-system` | DR orchestration |
| ODF Multicluster Orchestrator | `openshift-operators` | Creates tokens and coordinates the MirrorPeer |

| Managed cluster component | Namespace | Purpose |
|---|---|---|
| `klusterlet` | `open-cluster-management-agent` | Reports status and receives ManifestWork |
| Registration and work agents | `open-cluster-management-agent` | Register the cluster and apply ManifestWork |
| ODF DR cluster operator | `openshift-dr-system` | Manages PVC lifecycle for protected applications |
| VolSync | `volsync-system` | Snapshot-based asynchronous replication |
| OpenShift GitOps | `openshift-gitops` | Needed for ApplicationSet-based DR |

## DR objects

| Object | API group | Where | Purpose |
|---|---|---|---|
| `DRPolicy` | `ramendr.openshift.io/v1alpha1` | Hub | Two clusters and a scheduling interval |
| `DRCluster` | `ramendr.openshift.io/v1alpha1` | Hub | One cluster in a DR pair |
| `MirrorPeer` | `multicluster.odf.openshift.io/v1alpha1` | Hub | Storage peering of two ODF clusters |
| `DRPlacementControl` | `ramendr.openshift.io/v1alpha1` | Hub | Protects one application |
| `VolumeReplicationGroup` | `ramendr.openshift.io/v1alpha1` | Managed clusters | Replication state of a set of PVCs |
| `ReplicationSource` | `volsync.backube/v1alpha1` | Primary cluster | Snapshot schedule and destination |
| `ReplicationDestination` | `volsync.backube/v1alpha1` | Secondary cluster | Receives snapshots |

A minimal DRPolicy names the clusters and the interval:

```yaml
apiVersion: ramendr.openshift.io/v1alpha1
kind: DRPolicy
metadata:
  name: roks-regional-dr-5m
spec:
  drClusters:
    - cluster-primary
    - cluster-secondary
  schedulingInterval: 5m
```

## Application models

ACM supports two ways to define a protected application. In the ApplicationSet model, the manifests live in Git. An ApplicationSet references an ACM Placement, and a DRPC protects it. The steps are: install OpenShift GitOps on the hub and both managed clusters, register the managed clusters with a `GitOpsCluster` resource, create the ApplicationSet that references a Placement, and apply a DRPC to it.

In the discovered application model, ACM finds workloads already running on a managed cluster, including VMs created in the console. You apply a DRPC to the namespace. This needs hub administrator access. No self-service model exists.

## Hub sizing and networking

The hub does not need bare metal workers and does not run ODF. The table gives the profile sizes from the ACM sizing guidance that this project's reference used. IBM Cloud profile names read `<family><generation>-<vCPUs>x<memory GB>`.

| Scale | Profile | Nodes |
|---|---|---|
| Up to about 100 managed clusters, no Observability | `bx2-8x32` | 3, one per zone |
| Up to about 100 managed clusters, with Observability | `bx2-16x64` | 3, one per zone |
| 100 to 500 clusters | `bx2-32x128` | 3 or more |

The klusterlet registration and work agents do not support an HTTP proxy. They need mTLS directly to the hub API server.

| Connection | Protocol and port |
|---|---|
| Managed cluster to hub API server | mTLS, 6443 |
| Hub to managed cluster API server | mTLS, 6443 |
| Primary ODF to secondary ODF (VolSync) | HTTPS, 443, over the Transit Gateway |

Regional DR needs ODF Advanced on both clusters and an ACM subscription. ODF Multus networking is not supported for Regional DR.

## Design requirements

| ID | Design requirement | Justification | Implication |
|---|---|---|---|
| HUB-1 | Run the hub on a neutral site, independent of any managed cluster VPC | If the hub shares a site with a managed cluster, a site failure loses both the workload and the orchestration | A separate VPC and region for the hub |
| HUB-2 | Use standard VPC virtual server workers for the hub | The hub runs only ACM operators, no OpenShift Virtualization and no ODF | No bare metal for the hub |
| HUB-3 | Use IBM Cloud Block Storage on the hub, no ODF | The hub holds its state in etcd and block storage is enough | One less storage cluster to run |
| HUB-4 | Pair ACM 2.15 with ODF 4.20 | The ODF 4.20 release notes name ACM 2.15 | Check the pairing for other versions |
| HUB-5 | Keep a passive hub if hub downtime is not acceptable | Without the hub, no new failover or failback can start, and existing replication continues | A fourth cluster that runs ACM in standby |

| ID | Design requirement | Justification | Implication |
|---|---|---|---|
| APP-1 | Use ApplicationSet and Placement for cloud-native applications | The Subscription model is deprecated from ACM 2.13, and the DRPC references a Placement | Applications are defined in Git |
| APP-2 | Use discovered applications for VMs | VMs are created in the console, and Git definitions would delay onboarding | A hub administrator creates each DRPC |
| NET-1 | Join the VPCs with a Transit Gateway and connect the clusters with Submariner | VPCs are isolated by default. The Transit Gateway routes on IBM's private network. Submariner adds service discovery that VolSync needs | A pre-provisioned gateway |
| NET-2 | Give each tenant a separate DR cluster | Submariner connects every cluster in a set, and a DR cluster joins one mesh | One DR cluster per tenant. Shared DR with NetworkPolicies isolates only the data plane |
| REP-1 | Replicate with VolSync at a 5 minute interval where VolSync is used | The shortest practical interval in this project is 5 minutes | A recovery point of about 5 minutes |
| REP-2 | Use one DRPolicy and one MirrorPeer per source and target pair for fan-in | Each source is independent of the others | Size the DR cluster for the combined inbound load |
| SUB-1 | Hold ODF Advanced on both clusters | Regional DR is not part of Essentials | See [Choose between ODF Essentials and ODF Advanced](choose-between-odf-essentials-and-advanced.md) |
| VER-1 | Do not enrol new Regional DR workloads on ODF 4.20.0 | Red Hat records a known issue that blocks new enrolment in 4.20.0 | Wait for a 4.20 patch release |

## Where these come from

- Red Hat ACM 2.15 documentation: https://docs.redhat.com/en/documentation/red_hat_advanced_cluster_management_for_kubernetes/2.15
- Red Hat ACM 2.15 release notes: https://docs.redhat.com/en/documentation/red_hat_advanced_cluster_management_for_kubernetes/2.15/pdf/release_notes/Red_Hat_Advanced_Cluster_Management_for_Kubernetes-2.15-Release_notes-en-US.pdf
- Red Hat ODF 4.20 disaster recovery guide: https://docs.redhat.com/en/documentation/red_hat_openshift_data_foundation/4.20/html/configuring_openshift_data_foundation_disaster_recovery_for_openshift_workloads/index
- Red Hat ODF 4.20 release notes: https://docs.redhat.com/en/documentation/red_hat_openshift_data_foundation/4.20/html-single/4.20_release_notes/index
- IBM Cloud ROKS documentation: https://cloud.ibm.com/docs/openshift
- Ramen: https://github.com/RamenDR/ramen
