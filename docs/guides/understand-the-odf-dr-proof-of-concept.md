# Understand the DRaaS proof of concept on ODF and ACM

<!-- evidence: executed where="prod, prod2, dr and hub clusters of the proof of concept" date=2026-03-12 -->

How two production clusters replicated VM disks to one shared DR cluster with ODF and ACM, what failed on the way, and what the design cannot isolate.

This page describes a proof of concept that was built and run on IBM Cloud. It uses VolSync replication. The [tutorial series](../tutorials/01-create-three-openshift-clusters-for-odf-dr.md) builds a later environment with RBD mirroring.

![Two production clusters in Frankfurt and a DR cluster in Madrid. A hub in Madrid runs ACM. Replication runs over a Transit Gateway and Submariner.](../images/understand-the-odf-dr-proof-of-concept.drawio.svg)

[Download the diagram (SVG with the draw.io source embedded)](../images/understand-the-odf-dr-proof-of-concept.drawio.svg).

1. Production 1 and production 2 each run three CentOS Stream 9 VMs.
2. The hub runs ACM, Ramen, the MirrorPeers, the DRPolicies and the DRPCs.
3. The DR cluster receives replicated disks from both production clusters.

## Terms used in this page

- **DRaaS:** disaster recovery as a service. One provider runs the DR site for several customers.
- **Fan-in:** several production clusters replicate to one DR cluster.
- **ODF, ACM, Ramen, DRPC, VRG, DRPolicy, MirrorPeer:** see the [tutorial terms](../tutorials/05-configure-odf-regional-dr.md).
- **VolSync:** a Red Hat-supported open-source replication engine. It copies a claim's data to another cluster with rsync over TLS.
- **Submariner:** open-source cross-cluster networking.
- **Lighthouse and `ServiceExport`:** the Submariner service discovery. A `ServiceExport` publishes a service to the other clusters as `*.svc.clusterset.local`.
- **Transit Gateway:** the IBM Cloud service that routes between VPCs.
- **RPO:** recovery point objective. The amount of data that can be lost.

## What the proof of concept showed

Two production clusters replicated independently to one DR cluster. A failover of one production cluster did not affect the DR protection of the other. Each cluster had its own DRPolicy, MirrorPeer and DRPC. The replication interval was 5 minutes, so a failover recovers data as recent as the last completed sync, and a failback (relocate) synchronizes a last time first.

| Cluster | Role | Location | Workers |
|---|---|---|---|
| hub | ACM hub | Madrid | not recorded |
| prod and prod2 | Production | Frankfurt | 3 x `bx2.16x64` each |
| dr | DR target | Madrid | 3 x `bx2.16x64` |

Each production cluster ran three VMs with 1 vCPU, 2 GB of memory and a 30 GB disk on ODF block storage. The clusters were in separate VPCs with non-overlapping ranges, joined by a Transit Gateway. Submariner connected the pods and services over it. ODF used three 512 GB volumes per cluster.

## How a failover and a failback work

For a failover, an administrator patches the DRPC with `action: Failover` and `failoverCluster: dr`. Ramen on the hub tells the DR cluster to promote its VRG from `Secondary` to `Primary`, restore the VMs from the replicated claims and start them. For a failback, the administrator sets `action: Relocate` and `preferredCluster`. Ramen stops the VMs on DR, synchronizes the changes back, starts the VMs on the production cluster and sets up replication again.

## Problems met and how they were fixed

| Problem | Fix |
|---|---|
| Workers could not reach `registry.redhat.io`, so OLM could not pull catalogs | Added an outbound allow rule to the cluster security group |
| The DR cluster created `Filesystem` claims for `Block` VM disks, and the receiver crashed | Scaled Ramen down on DR, created `Block` claims by hand, recreated the destinations with `volumeMode: Block` |
| The source could not resolve the VolSync destination service names | Created `ServiceExport` resources for each destination service on DR |
| A second MirrorPeer could not manage a DRCluster that another MirrorPeer owned | Removed the owner references from the DRCluster and reconciled the MirrorPeer by hand |
| The Submariner gateway load balancer stayed in `update_pending` | Set `loadBalancerEnable: false` and used the private addresses over the Transit Gateway |
| NooBaa stuck in `Terminating` left stale bucket credentials | Removed the NooBaa finalizer, recreated NooBaa and the bucket claims, and let the orchestrator copy the new credentials |
| Velero was not running on the second production cluster | Created a minimal DataProtectionApplication |
| Ramen S3 secrets were missing in `openshift-operators` | Copied them from `openshift-dr-system` |
| The DRPC had no `kubeObjectProtection` | Patched it in with a 5 minute capture interval |
| Ramen stopped retrying after repeated errors | Deleted the Ramen pod |
| Orphaned `virt-launcher` pods broke the object capture after a relocate | Force-deleted them |
| Stale IPsec transport policies on a passive gateway node dropped traffic | Flushed the xfrm policies on that node |

The tutorial series explains the Ramen pod, the finalizer and the `virt-launcher` fixes in [Fix a stuck DR failover or relocate](../tutorials/09-fix-a-stuck-failover-or-relocate.md).

## Why one shared Submariner set does not isolate tenants

All three clusters were in one Submariner cluster set. Submariner connects every cluster in a set to every other cluster, so the two production clusters tried to connect to each other. The ACM console showed both as `Degraded`, because no Transit Gateway route joined their VPCs. The connections that carry DR traffic, production to DR, worked.

Separate cluster sets per tenant did not work in this setup. The DR cluster runs one `Submariner` resource, which connects to one broker. With the `ExclusiveClusterSetLabel` selector a cluster belongs to one set. Even with a label selector that matches several sets, Submariner on DR joins one mesh.

| Approach | Tenant isolation | Complexity | Cost |
|---|---|---|---|
| A separate DR cluster per tenant | Network and control plane | Low | One DR cluster per tenant |
| A shared DR cluster with NetworkPolicies | Data plane only | Medium | Low |
| VolSync without Submariner | Per-tenant VPN tunnels | High | Medium |
| Submariner Globalnet with NetworkPolicies | Data plane only | Medium | Low |

A separate DR cluster per tenant is the only approach in the table that isolates both the network and the control plane. The other three share at least one of them.

## What was checked

Each production cluster had three VMs running, VolSync replicating to DR, a `Primary` VRG with three protected claims, a `Secondary` VRG on DR, and a DRPC with `Protected=True`. A full failover and relocate cycle of the second production cluster completed.

## Where these come from

- Red Hat, ODF disaster recovery: https://docs.redhat.com/en/documentation/red_hat_openshift_data_foundation/4.20
- VolSync: https://volsync.readthedocs.io/
- Submariner: https://submariner.io/
