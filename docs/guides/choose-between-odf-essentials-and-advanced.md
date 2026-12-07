# Choose between ODF Essentials and ODF Advanced for DR

<!-- evidence: cited -->

Which features need an ODF Advanced subscription, and which work with Essentials. Regional DR and Metro DR need Advanced on both clusters.

The feature table comes from the Red Hat ODF subscription guide (https://access.redhat.com/system/files/openshift_data_foundation_subscription_guide_2.pdf). The Advanced requirement for DR comes from the ODF 4.20 planning guide, chapter on subscriptions (https://docs.redhat.com/en/documentation/red_hat_openshift_data_foundation/4.20/html/planning_your_deployment/subscriptions_rhodf).

![Disaster recovery features sit in the Advanced tier on both the primary and secondary clusters. Essentials covers one cluster.](../images/choose-between-odf-essentials-and-advanced.drawio.svg)

[Download the diagram (SVG with the draw.io source embedded)](../images/choose-between-odf-essentials-and-advanced.drawio.svg).

1. An Essentials cluster provides storage and local resilience for one cluster.
2. An Advanced cluster adds DR, stretch cluster, KMS encryption and external mode.
3. A DR pair needs an Advanced entitlement on the primary and the secondary cluster.

## Terms used in this page

- **Essentials and Advanced:** the two ODF subscription tiers.
- **Metro DR:** synchronous replication between sites.
- **Regional DR:** asynchronous replication between clusters.
- **Stretch cluster:** one ODF cluster across two zones with an arbiter in a third.
- **External mode:** ODF consumes a Ceph cluster outside OpenShift.
- **Multi Cloud Gateway:** the NooBaa object gateway in ODF.
- **KMS:** key management service.
- **Red Hat OpenShift Platform Plus:** a Red Hat bundle that includes ACM.

## Feature comparison

| Feature | Essentials | Advanced |
|---|---|---|
| Block and file storage | Yes | Yes |
| Object storage and Multi Cloud Gateway | Yes | Yes |
| Node and disk resilience | Yes | Yes |
| Compression, deduplication (Multi Cloud Gateway) | Yes | Yes |
| Local snapshots and clones | Yes | Yes |
| Basic cluster-wide encryption | Yes | Yes |
| Cross-zone availability (three zones) | Yes | Yes |
| Internal deployment mode | Yes | Yes |
| Stretch cluster (two zones and an arbiter) | No | Yes |
| Granular encryption with a KMS | No | Yes |
| Metro DR (synchronous) | No | Yes |
| Regional DR (asynchronous) | No | Yes |
| External deployment mode | No | Yes |
| Multi-cluster support | No | Yes |
| Mixed-workload support | No | Yes |

## What this means for DR

- Metro DR and Regional DR need Advanced. Essentials gives no DR beyond resilience inside one cluster.
- Both clusters need Advanced when claims are replicated, source and destination.
- Essentials is internal mode only. External mode needs Advanced.
- Regional DR is orchestrated by ACM, which Red Hat OpenShift Platform Plus includes with ODF Advanced, according to the Red Hat subscription guide.

## Where these come from

- Red Hat, ODF subscription guide: https://access.redhat.com/system/files/openshift_data_foundation_subscription_guide_2.pdf
- Red Hat, ODF 4.20 planning your deployment, subscriptions: https://docs.redhat.com/en/documentation/red_hat_openshift_data_foundation/4.20/html/planning_your_deployment/subscriptions_rhodf
