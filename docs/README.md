# Build and test ODF Regional DR on IBM Cloud ROKS

<!-- evidence: none -->

Tutorials that build, test and remove ODF Regional DR for VMs on three IBM Cloud ROKS clusters, and guides on the design and on other products.

![The tutorials build, test and remove the environment. The guides explain the design, compare products and plan an upgrade.](images/landing.drawio.svg)

[Download the diagram (SVG with the draw.io source embedded)](images/landing.drawio.svg).

1. The tutorials are the build, test and removal steps.
2. The guides explain the design and compare products.

## Terms used in this section

- **ROKS:** Red Hat OpenShift on IBM Cloud.
- **ODF:** OpenShift Data Foundation, Red Hat storage built on Ceph.
- **Regional DR:** asynchronous disaster recovery between two clusters in different regions.
- **ACM:** Red Hat Advanced Cluster Management. One hub cluster manages the others.
- **DRPC:** `DRPlacementControl`, the object that protects one application.

## Tutorials in reading order

The tutorials run in this order. Parts 1 to 7 build and test the environment. Part 8 encrypts the masters and runs last in the build. Parts 10 and 11 remove it.

| Order | Tutorial | What you get |
|---|---|---|
| 1 | [Create three OpenShift clusters for ODF Regional DR](tutorials/01-create-three-openshift-clusters-for-odf-dr.md) | Hub, production and DR clusters |
| 2 | [Enable ODF with Key Protect encryption on ROKS](tutorials/02-enable-odf-with-key-protect-encryption.md) | Encrypted ODF with Ceph at `HEALTH_OK` |
| 3 | [Install ACM on a ROKS hub and import two clusters](tutorials/03-install-acm-and-import-clusters.md) | A hub that manages production and DR |
| 4 | [Connect two ROKS clusters with Submariner over a Transit Gateway](tutorials/04-connect-clusters-with-submariner.md) | A private tunnel between the clusters |
| 5 | [Configure ODF Regional DR between two ROKS clusters](tutorials/05-configure-odf-regional-dr.md) | A validated DRPolicy |
| 6 | [Protect virtual machines with a DRPlacementControl on ODF](tutorials/06-protect-virtual-machines-with-a-drpc.md) | Two protected VMs |
| 7 | [Fail over protected VMs to DR and relocate them back](tutorials/07-fail-over-and-relocate-protected-vms.md) | A tested failover and relocate |
| 8 | [Encrypt ROKS cluster masters with Key Protect](tutorials/08-encrypt-cluster-masters-with-key-protect.md) | Encrypted etcd |
| 9 | [Fix a stuck DR failover or relocate on ODF](tutorials/09-fix-a-stuck-failover-or-relocate.md) | Fixes for stuck states |
| 10 | [Tear down the ODF DR layer on three ROKS clusters](tutorials/10-tear-down-the-odf-dr-layer.md) | The DR layer removed |
| 11 | [Delete the ODF and ACM add-ons, clusters and IBM Cloud resources](tutorials/11-delete-the-clusters-and-ibm-cloud-resources.md) | Everything removed |

## Guides

| Guide | What it covers |
|---|---|
| [Understand the DRaaS proof of concept on ODF and ACM](guides/understand-the-odf-dr-proof-of-concept.md) | Two production clusters replicating to one DR cluster |
| [Understand ACM architecture for ODF Regional DR on ROKS](guides/understand-acm-architecture-for-odf-dr.md) | Components, objects, networking, sizing, design requirements |
| [Choose between ODF Essentials and ODF Advanced for DR](guides/choose-between-odf-essentials-and-advanced.md) | Which tier has DR |
| [Compare ODF Regional DR with Zerto for DR as a service](guides/compare-odf-regional-dr-with-zerto.md) | An approximate mapping for Zerto users |
| [Compare Portworx DR on OpenShift with Zerto concepts](guides/compare-portworx-dr-with-zerto.md) | An approximate mapping for Zerto users |
| [Plan an OpenShift upgrade across an ODF Regional DR estate](guides/plan-an-openshift-upgrade-for-odf-regional-dr.md) | The upgrade order and checks (planned, not run) |

## Where these come from

- Red Hat OpenShift Data Foundation documentation: https://docs.redhat.com/en/documentation/red_hat_openshift_data_foundation
- IBM Cloud Red Hat OpenShift documentation: https://cloud.ibm.com/docs/openshift
