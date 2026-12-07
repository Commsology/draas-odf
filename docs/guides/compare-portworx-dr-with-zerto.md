# Compare Portworx DR on OpenShift with Zerto concepts

<!-- evidence: cited -->

Map Zerto and VMware concepts to Portworx on OpenShift Virtualization, and compare Portworx Metro and Async DR with Zerto and ODF Regional DR.

This is an approximate mapping for orientation. Portworx facts are as the Portworx documentation describes them (https://docs.portworx.com/) and Zerto facts as Zerto describes them (https://www.zerto.com/). Check both against the current releases. No Portworx DR environment was built in this project.

![Zerto and VMware components on the left map to Portworx and OpenShift Virtualization components on the right.](../images/compare-portworx-dr-with-zerto.drawio.svg)

[Download the diagram (SVG with the draw.io source embedded)](../images/compare-portworx-dr-with-zerto.drawio.svg).

1. VMs run on OpenShift Virtualization instead of ESXi.
2. Portworx pools raw block devices and provides the VM disks as PVCs.
3. Stork and PX-DR carry out the replication and the failover.

## Terms used in this page

- **Portworx:** a software-defined storage product for Kubernetes, sold by Pure Storage.
- **PX-DR:** the Portworx disaster recovery feature, in a synchronous and an asynchronous form.
- **Stork:** the Portworx storage orchestrator for Kubernetes. It handles migrations and DR operations.
- **`ClusterPair`:** the Portworx object that pairs two clusters.
- **`MigrationSchedule`:** the Portworx object that names the namespaces to replicate and the schedule.
- **`storkctl`:** the Stork command line tool.
- **OpenShift Virtualization:** runs VMs as `VirtualMachine` objects.
- **PVC:** a persistent volume claim. It is a VM disk here.
- **RPO and RTO:** the data that can be lost, and the time to recover.

## Concept map

| Zerto or VMware | Portworx on OpenShift |
|---|---|
| ESXi | OpenShift Virtualization (KVM) |
| VMDK | PVC |
| vSAN or VMFS datastore | Portworx storage pool |
| vCenter | ACM, as a management plane |
| Zerto Virtual Manager | Stork with PX-DR |
| Virtual protection group | `MigrationSchedule` with a `ClusterPair` |
| Journal | Incremental snapshots on a schedule |
| vMotion | OpenShift live migration, which needs ReadWriteMany block volumes |

## The two DR modes

| Property | Synchronous (Metro DR) | Asynchronous (Geo DR) |
|---|---|---|
| RPO | Zero, as Portworx describes it | 15 minutes at the shortest schedule |
| Latency need | Under 15 ms between sites | None |
| Topology | One stretched Portworx cluster over two sites | Two clusters joined by a `ClusterPair` |

Portworx fails over whole namespaces, not single VMs. Group VMs that fail over together in one namespace.

## Failover operations

| Zerto operation | Portworx operation |
|---|---|
| Test or live failover | Activate the migration on the DR cluster: `storkctl activate migrations --namespace <ns>` |
| Failback | A reverse `ClusterPair` and migration |

The pairing command is `storkctl create clusterpair dr-pair --dest-kube-file <path> --dest-ep <endpoint>:9001`. Failback needs a bidirectional pair.

## Many-to-one DR

The Portworx documentation describes one-to-one `ClusterPair` relationships. A DR cluster could hold several `ClusterPair` resources, one per customer, but this topology is not described as validated in the Portworx documentation. The ODF proof of concept ran a many-to-one topology with two production clusters, see [Understand the DRaaS proof of concept](understand-the-odf-dr-proof-of-concept.md).

## Portworx, ODF and Zerto side by side

| Capability | Portworx PX-DR | ODF Regional DR | Zerto |
|---|---|---|---|
| Synchronous DR | Yes, under 15 ms | No | Near-zero RPO at any distance, as Zerto describes it |
| Asynchronous RPO | 15 minutes at the shortest | 5 minutes in this project's tests | Seconds, as Zerto describes it |
| Many-to-one | Not described as validated | Run in the proof of concept | Supported |
| ACM integration | Through Stork | DRPC with Ramen | None |
| Storage on the production site | Any | Ceph only | VMware datastores |
| Application-aware snapshots | Pre and post hooks | Exec hooks from ODF 4.20 | VSS integration |
| Licence | Pure Storage | Red Hat and OpenShift | Zerto |

## Portworx on IBM Cloud

Portworx is available in the IBM Cloud catalog with two plans, Enterprise and Enterprise with DR, and installs on ROKS clusters through an operator. It needs at least three workers, raw VPC block volumes on each, and a key-value database (IBM Cloud Databases for etcd or its internal one). Replication between VPCs uses a Transit Gateway, as ODF does.

## Where these come from

- Portworx documentation: https://docs.portworx.com/
- IBM Cloud, Portworx: https://cloud.ibm.com/docs/containers?topic=containers-storage_portworx_about
- Zerto: https://www.zerto.com/
