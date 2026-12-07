# Encrypt ROKS cluster masters with Key Protect

<!-- evidence: executed where="prod-cluster and dr-cluster" date=2026-07-20 -->

Enable Key Protect encryption of etcd on the hub, production and DR cluster masters, as the last step after ODF and ACM are healthy. Part 8 of 8.

By the end of this tutorial you will have:

- a dedicated Key Protect root key for etcd in each cluster's Key Protect instance;
- KMS enabled on the masters of `hub-cluster`, `prod-cluster` and `dr-cluster`;
- a check that each cluster is `normal` and the hub's `MultiClusterHub` is still `Running`.

![Each cluster's masters use a Key Protect root key to encrypt etcd. Worker volumes and ODF disks use their own separate keys.](../images/08-encrypt-cluster-masters-with-key-protect.drawio.svg)

[Download the diagram (SVG with the draw.io source embedded)](../images/08-encrypt-cluster-masters-with-key-protect.drawio.svg). Bold items are created in this tutorial. Grey items exist from earlier parts.

1. The etcd root key in Key Protect, one per cluster.
2. KMS enablement on each cluster's masters.
3. Existing worker volume keys (part 1) and ODF keys (part 2) stay separate.

## Before you begin

- You finished parts 2 and 3. ODF is `Ready` on `prod` and `dr`, and ACM is `Running` on the hub.
- Each cluster's Key Protect instance exists. The IAM authorization `containers-kubernetes` to `kms` (Reader) exists.

Placeholders:

- `<KP_INSTANCE_ID>` is the Key Protect instance of that cluster.
- `<ETCD_CRK_ID>` is the ID of a root key made only for etcd in that instance.
- `<CLUSTER_NAME>` is `hub-cluster`, `prod-cluster` or `dr-cluster`.

## Terms used in this tutorial

- **etcd:** the database where Kubernetes keeps cluster state and secrets. It runs on the masters.
- **KMS enablement:** the IBM-managed operation that encrypts etcd with your root key.
- **Root key:** the Key Protect key that wraps the cluster's encryption keys.
- **Purpose-separated keys:** one root key per job: worker volumes, ODF drives, etcd.

## Step 1: Create an etcd root key

Create a root key used only for etcd in each cluster's Key Protect instance. Keep it separate from the worker volume key and the ODF key. Note its ID.

```bash
ibmcloud kp key create <KEY_NAME> -i <KP_INSTANCE_ID>
```

The command prints the key ID.

## Step 2: Enable KMS on each cluster

Run the command for each cluster. There is no `-f` flag on `kms enable`, and the command is `ibmcloud oc kms enable`.

```bash
ibmcloud oc kms enable --cluster <CLUSTER_NAME> --instance-id <KP_INSTANCE_ID> --crk <ETCD_CRK_ID>
```

Enabling master KMS before the ACM and ODF add-ons breaks add-on deployment. The IBM add-on controller then places nothing and reports no error. Add-ons installed at create time still work, but an add-on enabled after KMS does not. This is why this part comes last. Master KMS does not affect ODF drive encryption, which uses Key Protect directly through the add-on parameters.

## Step 3: Check each cluster

Read the cluster state and, on the hub, the `MultiClusterHub`.

```bash
ibmcloud oc cluster get --cluster <CLUSTER_NAME>
oc --context hub get multiclusterhub -A
```

Each cluster is `normal` with no failed master operation. The master re-encrypts etcd in a few minutes. The `MultiClusterHub` is still `Running`. A new master enables KMS cleanly. The original masters of the earlier environment had a KMS enablement that stayed failed, and that is why this series builds new clusters.

## Next steps

- KMS enablement is removed with the cluster. Follow [Delete the add-ons, clusters and IBM Cloud resources](11-delete-the-clusters-and-ibm-cloud-resources.md) to remove it.
- Go back to [Fail over protected VMs to DR and relocate them back](07-fail-over-and-relocate-protected-vms.md) to test DR.

## Where these come from

- IBM Cloud, Managing encryption with a KMS provider: https://cloud.ibm.com/docs/openshift?topic=openshift-encryption
