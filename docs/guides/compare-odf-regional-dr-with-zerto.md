# Compare ODF Regional DR with Zerto for DR as a service

<!-- evidence: cited -->

A mapping of Zerto and VMware terms to ODF and OpenShift terms, and a comparison of what each product does for virtual machine DR. For readers who know Zerto.

The tables on this page are an approximate mapping for orientation. They are not a vendor-approved equivalence. ODF facts cite Red Hat documentation for ODF 4.20. Zerto facts are as Zerto describes them at https://www.zerto.com/ and in its documentation, and should be checked against the current Zerto release.

![The Zerto components on the left map to the ODF and OpenShift components on the right.](../images/compare-odf-regional-dr-with-zerto.drawio.svg)

[Download the diagram (SVG with the draw.io source embedded)](../images/compare-odf-regional-dr-with-zerto.drawio.svg).

1. A management plane: Zerto Virtual Manager on one side, the ACM hub on the other.
2. A unit of protection: a virtual protection group (VPG) and a DRPC with its namespace.
3. A replication layer: Zerto replication, and ODF mirroring or VolSync.

## Terms used in this page

- **Zerto Virtual Manager (ZVM):** the Zerto management server at each site.
- **Virtual protection group (VPG):** Zerto's group of VMs that are protected and recovered together.
- **Journal:** Zerto's store of recent write changes. It allows recovery to a point in the past.
- **ODF, ACM, DRPC, DRPolicy, MirrorPeer, Ramen, VolSync, PVC, RBD:** see the [terms in the tutorial series](../tutorials/06-protect-virtual-machines-with-a-drpc.md) and [the ACM architecture page](understand-acm-architecture-for-odf-dr.md).
- **RPO and RTO:** the data that can be lost, and the time to recover.
- **Tier 1, tier 2:** the importance of a workload. The page uses RPO as the measure.
- **Consistency group:** a set of volumes replicated as one point in time.

## Terminology mapping

This is an approximate mapping for orientation.

| Zerto concept | OpenShift or ODF counterpart | Note |
|---|---|---|
| Zerto Virtual Manager | ACM hub cluster | Central control plane |
| Zerto Cloud Appliance | ODF DR cluster operator | Runs on each managed cluster |
| Virtual protection group | DRPC with a discovered application or ACM application | Scoped per application or namespace |
| Journal-based replication | Snapshot or mirror-based async replication | Different mechanism, see the next section |
| Recovery site | Secondary cluster, with OpenShift and ODF | |
| Portal and self-service UI | ACM console, for administrators | No tenant self-service portal |
| Failover test | Failover and relocate back | More manual steps |
| WAN replication link | VPC Transit Gateway and Submariner | The network is set up in advance |

## What the two products do differently

The following lines compare behaviour. The ODF column cites the Red Hat documentation for ODF Regional DR.

| Area | Zerto | ODF Regional DR |
|---|---|---|
| Replication | Continuous replication with a journal, as Zerto describes it | Scheduled replication by snapshot (VolSync) or RBD mirror, on an interval |
| RPO | Seconds, as Zerto describes it | 5 minutes in the shortest configuration used in the tutorial series |
| Recovery point | Any point in the journal | The last completed cycle |
| Granularity | VM, VPG or site | Namespace, application and, from ODF 4.20, one VM |
| Application quiesce | VSS and pre and post scripts | Recipes with exec hooks, new in ODF 4.20 |
| Consistency | VPG consistent across its VMs | Consistency groups for CephFS only. RBD VM disks have none |
| Tenant portal | Yes | None. An ACM administrator patches the DRPC |
| Platforms | vSphere, Hyper-V, public clouds | OpenShift Virtualization VMs only |
| Many-to-one | Supported | One DRPolicy and one MirrorPeer per source |
| Licence | Per VM | OpenShift and ODF Advanced subscriptions, plus IBM Cloud infrastructure |

## When ODF Regional DR fits

ODF Regional DR protects OpenShift Virtualization VMs. It is a fit when:

- a recovery point of 5 minutes or more is acceptable;
- the workloads already run on, or are moving to, OpenShift Virtualization;
- an administrator can run failover, since no self-service portal exists;
- ODF Advanced runs at both sites.

It does not replace Zerto where a recovery point shorter than 5 minutes, recovery to any journal point, a tenant portal or protection of VMs that stay on vSphere is required.

## Features added in ODF 4.20

| Capability | Before 4.20 | In 4.20 |
|---|---|---|
| Per-VM failover | Whole namespace only | Single VMs in a namespace |
| Exec hooks | Not available | Recipes with exec hooks |
| Consistency groups | Not available | CephFS workloads |
| VM MAC address on relocate | Could fail on failback | Fixed |
| Cross-cluster live migration | Not available | Technology preview |

ODF 4.20.0 has a known issue that blocks enrolment of new Regional DR workloads. Red Hat names a fix in a 4.20 patch release. Check the release notes for the version you run.

## Where these come from

- Red Hat, ODF 4.20 release notes: https://docs.redhat.com/en/documentation/red_hat_openshift_data_foundation/4.20/html-single/4.20_release_notes/index
- Red Hat, ODF 4.20 disaster recovery guide: https://docs.redhat.com/en/documentation/red_hat_openshift_data_foundation/4.20/html/configuring_openshift_data_foundation_disaster_recovery_for_openshift_workloads/index
- Zerto: https://www.zerto.com/
