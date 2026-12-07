# Create three OpenShift clusters for ODF Regional DR

<!-- evidence: executed where="ROKS clusters in eu-de and eu-es" date=2026-07-20 -->

Create a hub, a production and a DR OpenShift 4.21 cluster on IBM Cloud VPC with separate pod and service networks, ready for ODF Regional DR. Part 1 of 8.

By the end of this tutorial you will have:

- an IBM Cloud service-to-service authorization that lets the cluster storage driver create volumes;
- a hub cluster that runs Advanced Cluster Management, in Madrid (`eu-es`);
- a production cluster in Frankfurt (`eu-de`) and a DR cluster in Madrid (`eu-es`), each with three workers;
- one `oc` context per cluster, named `hub`, `prod` and `dr`.

![The three clusters this tutorial creates: hub and DR in Madrid, production in Frankfurt, each in its own VPC.](../images/01-create-three-openshift-clusters-for-odf-dr.drawio.svg)

[Download the diagram (SVG with the draw.io source embedded)](../images/01-create-three-openshift-clusters-for-odf-dr.drawio.svg). Bold items are created in this tutorial. Grey items must exist before it starts.

1. Production cluster in Frankfurt: three workers in one zone, OVN-Kubernetes network plugin, own pod and service ranges.
2. DR cluster in Madrid: same layout, different pod and service ranges.
3. Hub cluster in Madrid: runs Advanced Cluster Management in [part 3](03-install-acm-and-import-clusters.md).

## Before you begin

Each cluster needs the following in its own region. The commands that create them are not part of this series; create them with the IBM Cloud VPC and Key Protect documentation, or reuse existing ones.

- A VPC with one subnet in the zone you use, in the cluster's own resource group.
- A Cloud Object Storage instance in the same resource group. The cluster stores its internal image registry there.
- A Key Protect instance in the cluster's region, with a root key for worker volume encryption.
- The IBM Cloud CLI with the `container-service` plug-in (`ibmcloud oc`), `oc`, and an API key in the variable `IC_API_KEY`.
- Rights to create clusters and IAM authorizations in the account.
- A Transit Gateway that joins the production and DR VPCs, for [part 4](04-connect-clusters-with-submariner.md).

These placeholders are used in the steps. Replace each one once.

- `<REGION>` is `eu-de` for production and `eu-es` for DR and hub.
- `<RESOURCE_GROUP>` is the resource group of that cluster.
- `<VPC_ID>`, `<SUBNET_ID>` are the VPC and the subnet in zone 1.
- `<COS_CRN>` is the CRN of the Cloud Object Storage instance in the same resource group.
- `<KP_INSTANCE_ID>` and `<WORKER_CRK_ID>` are the Key Protect instance and the root key that encrypts worker volumes.

## Terms used in this tutorial

- **ROKS:** Red Hat OpenShift on IBM Cloud. IBM runs the control plane (masters). You own the workers.
- **ODF:** OpenShift Data Foundation. Red Hat storage software built on Ceph that runs on the cluster.
- **ACM:** Red Hat Advanced Cluster Management. One hub cluster manages other clusters, called managed clusters.
- **Hub, prod, dr:** the three clusters. The hub manages the other two. Production runs the workload. DR receives the replicated data.
- **Submariner:** software that joins the pod and service networks of two clusters. Part 4 installs it.
- **Globalnet:** a Submariner feature that translates overlapping network ranges. This series keeps it off, so the pod and service ranges of production and DR must not overlap.
- **CNI:** container network interface, the cluster network plug-in. This series uses `OVNKubernetes`. The ROKS default is Calico.
- **Service-to-service authorization:** an IAM rule that lets one IBM Cloud service act on another. Here `containers-kubernetes` acts on `is` (VPC infrastructure).
- **Key Protect:** the IBM Cloud key management service. It holds the root keys that encrypt worker volumes, etcd and ODF disks.

## Step 1: Plan the pod and service ranges

Submariner runs without Globalnet in this series. Production and DR must therefore use pod and service ranges that do not overlap. The ranges in the table were used for the clusters in this series. The hub hosts only the Submariner broker and carries no replication traffic, so it can reuse production's ranges.

| Cluster | Pod range (host prefix /23) | Service range |
|---|---|---|
| prod | `172.17.0.0/18` | `172.21.0.0/16` |
| dr | `172.31.0.0/18` | `172.22.0.0/16` |
| hub | `172.17.0.0/18` | `172.21.0.0/16` |

A `/18` pod range with a `/23` host prefix holds 32 nodes, which is enough for three workers. If you change a range, check that production and DR still do not overlap. Overlap forces Globalnet.

## Step 2: Create the VPC storage authorization

The VPC block storage driver in the cluster calls the VPC API for the cluster. Without an authorization from `containers-kubernetes` to `is`, volume creation fails with error `A0009` and sometimes with `volume_resource_group_not_found`. Create the authorization once per account.

```bash
ibmcloud iam authorization-policy-create containers-kubernetes is Editor
```

The command creates a policy that gives the Kubernetes service the `Editor` role on VPC infrastructure services. The volume errors appear when this policy is missing. The `storage-secret-store` API key inside a cluster may show as revoked (`BXNIM0415E`). The driver uses workload identity, so that does not stop volume creation.

## Step 3: Create the production cluster

Target the region and resource group of the cluster, then create it. Each flag does one job:

- `--cni OVNKubernetes` selects the OVN-Kubernetes network plug-in. It must be set at creation. OpenShift Virtualization live migration and secondary networks need it.
- `--pod-subnet` and `--service-subnet` set the ranges from step 1.
- `--kms-instance` and `--crk` encrypt the worker boot volumes with Key Protect. This does not encrypt the masters.
- `--cos-instance` takes the CRN of a Cloud Object Storage instance in the cluster's own resource group. A resource-group scoped key cannot see an instance in another group.
- `--disable-outbound-traffic-protection` allows workers to reach external registries. ROKS blocks that traffic by default, and there is no setting to turn it off after creation. Without it, `registry.redhat.io` times out, the default OperatorHub catalogs fail, and OLM cannot resolve the ODF subscription.

```bash
ibmcloud login --apikey "$IC_API_KEY" -r <REGION>
ibmcloud target -g <RESOURCE_GROUP>
ibmcloud oc cluster create vpc-gen2 \
  --name prod-cluster --version 4.21.18_openshift \
  --zone <REGION>-1 --subnet-id <SUBNET_ID> \
  --vpc-id <VPC_ID> --flavor bx2.16x64 --workers 3 \
  --cni OVNKubernetes \
  --pod-subnet 172.17.0.0/18 --service-subnet 172.21.0.0/16 \
  --cos-instance <COS_CRN> \
  --kms-instance <KP_INSTANCE_ID> --crk <WORKER_CRK_ID> \
  --disable-outbound-traffic-protection
```

The command accepts the request and returns. The cluster takes several minutes to build. The `ibmcloud oc cluster create vpc-gen2` command takes one `--zone`. Add more zones later with `ibmcloud oc zone add`. Disabling outbound traffic protection removes a security control. Allow only the registries you need before you use the cluster for anything beyond a proof of concept.

An earlier build created clusters with the raw REST API instead. That path was dropped because the CLI does the same job in one command.

## Step 4: Create the DR cluster

Run the same command for DR in `eu-es`, with the DR resources and the DR ranges from step 1: pod range `172.31.0.0/18` and service range `172.22.0.0/16`. Name the cluster `dr-cluster`.

```bash
ibmcloud oc cluster create vpc-gen2 \
  --name dr-cluster --version 4.21.18_openshift \
  --zone <REGION>-1 --subnet-id <SUBNET_ID> \
  --vpc-id <VPC_ID> --flavor bx2.16x64 --workers 3 \
  --cni OVNKubernetes \
  --pod-subnet 172.31.0.0/18 --service-subnet 172.22.0.0/16 \
  --cos-instance <COS_CRN> \
  --kms-instance <KP_INSTANCE_ID> --crk <WORKER_CRK_ID> \
  --disable-outbound-traffic-protection
```

The DR cluster has three workers in one zone, the same as production.

## Step 5: Create the hub cluster

The hub runs only ACM. It uses the smaller flavor `bx2.8x32` and three workers in one zone. Create it with production's ranges and the hub's own resources.

```bash
ibmcloud oc cluster create vpc-gen2 \
  --name hub-cluster --version 4.21.18_openshift \
  --zone <REGION>-1 --subnet-id <SUBNET_ID> \
  --vpc-id <VPC_ID> --flavor bx2.8x32 --workers 3 \
  --cni OVNKubernetes \
  --pod-subnet 172.17.0.0/18 --service-subnet 172.21.0.0/16 \
  --cos-instance <COS_CRN> \
  --kms-instance <KP_INSTANCE_ID> --crk <WORKER_CRK_ID> \
  --disable-outbound-traffic-protection
```

The hub has no ODF and needs no virtualization workers.

## Step 6: Check each cluster and name its context

Read the state and version of each cluster. Wait until each cluster reports `normal`.

```bash
ibmcloud oc cluster get --cluster <CLUSTER_NAME> --output json | jq -r '.state,.masterKubeVersion'
```

The output shows `normal` and a master version that starts with `4.21.18`. Then write the cluster configuration to your `oc` configuration and rename each context to `hub`, `prod` or `dr`.

```bash
ibmcloud oc cluster config --cluster <CLUSTER_NAME> --admin
```

Create the contexts one at a time with `oc config rename-context`. Every later part uses `--context hub`, `--context prod` and `--context dr`. Before you continue, run `oc --context <name> get nodes` against each one. Each context lists its own three nodes.

Production and DR have a worker layout of three workers in a single zone. ODF needs `numOfOsd=3` for three-way replication in a single zone. Part 2 explains it.

## Next steps

- To remove everything this series creates, follow [Tear down the DR layer](10-tear-down-the-odf-dr-layer.md) and [Delete the add-ons, clusters and IBM Cloud resources](11-delete-the-clusters-and-ibm-cloud-resources.md).
- Continue with [Enable ODF with Key Protect encryption](02-enable-odf-with-key-protect-encryption.md).

## Where these come from

- IBM Cloud Kubernetes Service CLI reference, `cluster create vpc-gen2`: https://cloud.ibm.com/docs/containers?topic=containers-kubernetes-service-cli
- Creating VPC clusters: https://cloud.ibm.com/docs/openshift?topic=openshift-clusters
