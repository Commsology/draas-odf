# DR on OpenShift Data Foundation: guides and tutorials

This repository holds eleven step-by-step tutorials and six guides about disaster recovery (DR) for virtual machines with OpenShift Data Foundation (ODF) Regional DR and Red Hat Advanced Cluster Management (ACM). The tutorials build, test and remove the setup on three Red Hat OpenShift on IBM Cloud (ROKS) clusters: a hub, a production cluster and a DR cluster. The guides explain the design, compare it with Zerto and Portworx, help you choose between ODF Essentials and ODF Advanced, and plan an upgrade.

This is not an IBM product and it is not IBM documentation. It is the work of one author. It has no software to build or install: every file is documentation, a diagram or an example manifest.

## Terms used in this page

- **ODF:** OpenShift Data Foundation, Red Hat storage built on Ceph.
- **Regional DR:** asynchronous disaster recovery between two clusters in different regions.
- **ACM:** Red Hat Advanced Cluster Management. One hub cluster manages the others.
- **ROKS:** Red Hat OpenShift on IBM Cloud.

## Status

- The tutorials were run on a lab account on IBM Cloud with OpenShift 4.21. Each tutorial says which statements were observed.
- The upgrade guide is a plan. It was not run.
- ODF Regional DR for VMs is a young feature. Check the Red Hat and IBM documents that each page links before you rely on a statement.

## What is here

| Path | Holds |
|---|---|
| `docs/README.md` | Overview and reading order |
| `docs/tutorials/` | Eleven tutorials: create the clusters, enable ODF with Key Protect, install ACM, connect with Submariner, configure Regional DR, protect VMs, fail over and relocate, encrypt masters, fix stuck states, tear down, delete |
| `docs/guides/` | Six guides: design, ACM architecture, Essentials or Advanced, comparisons with Zerto and Portworx, upgrade plan |
| `docs/images/` | Diagrams. They are draw.io SVG files that you can open and edit in draw.io |
| `build-odf-prod-dr/manifests/demo-vms.yaml` | The two demo VMs that tutorial 6 protects |

## Requirements to follow a tutorial

An IBM Cloud account that can create ROKS clusters, VPCs, a Transit Gateway and Key Protect instances, the `ibmcloud` and `oc` command-line tools, and the permissions that each tutorial lists at the top. Running the tutorials creates billable resources. The last two tutorials remove them.

## Read it on the site

The same pages, formatted for reading, are at [www.commsology.com/tutorials/draas-odf](https://www.commsology.com/tutorials/draas-odf/) and [www.commsology.com/guides/draas-odf](https://www.commsology.com/guides/draas-odf/).

## Licence and contributions

The content is licensed under Apache-2.0 (see `LICENSE`). Pull requests are not accepted, because this repository is published from a private source and the next publish would overwrite them. Contact details are on [www.commsology.com](https://www.commsology.com).
