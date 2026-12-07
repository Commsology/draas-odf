# Delete the ODF and ACM add-ons, ROKS clusters and resources

<!-- evidence: cited -->

Disable ODF and ACM, delete the three ROKS clusters, and remove the IBM Cloud resources that supported them. Part 2 of 2.

By the end of this tutorial you will have:

- ODF and ACM disabled and their storage released;
- `hub-cluster`, `prod-cluster` and `dr-cluster` deleted with their worker volumes;
- a checked inventory of the remaining IBM Cloud resources, and the ones you chose to remove.

![The teardown removes the add-ons, the clusters and then the IBM Cloud resources around them.](../images/11-delete-the-clusters-and-ibm-cloud-resources.drawio.svg)

[Download the diagram (SVG with the draw.io source embedded)](../images/11-delete-the-clusters-and-ibm-cloud-resources.drawio.svg). Bold items are removed in this tutorial. Grey items stay.

1. The ODF add-on on `prod` and `dr`, and the ACM add-on on the hub.
2. The three clusters and their worker volumes.
3. Key Protect, Cloud Object Storage, VPCs and IAM items you created for the series.

## Before you begin

- You finished [Tear down the ODF DR layer on three ROKS clusters](10-tear-down-the-odf-dr-layer.md).
- This deletes all Ceph data and the clusters. It cannot be undone. Never run it against production without explicit authorization. Confirm every cluster ID before each delete.
- The following steps are complete without any script.

## Terms used in this tutorial

- **Add-on disable:** ROKS removes ODF and ACM through the add-on, not by deleting their namespaces.
- **`--force-delete-storage`:** the cluster delete flag that also deletes the worker boot volumes and the attached VPC volumes.
- **Region-scoped CLI:** `ibmcloud is` lists only the targeted region. Production is in `eu-de`. Hub and DR are in `eu-es`.
- **Shared resource:** a resource that something outside this series also uses. Do not delete it.

## Step 1: Disable the ODF add-on

Disable ODF through the add-on. Deleting `openshift-storage` by hand makes the add-on controller recreate it.

```bash
for cluster in prod-cluster dr-cluster; do
  ibmcloud oc cluster addon disable openshift-data-foundation -c $cluster -f
done
oc --context prod get pods -n openshift-storage
ibmcloud is volumes --resource-group-name <RESOURCE_GROUP> | grep -i ocs
```

The pods drain: OSDs, monitors, the CephCluster and then the namespace. The volume list shows no OSD volume still attached. If OSD volumes stay `Released` but attached, delete the stuck claims so Rook releases the VPC volumes before you delete the cluster. The cluster delete in step 3 with `--force-delete-storage` also cleans them. The check passes when `oc --context prod get storagecluster,cephcluster -A` lists nothing.

## Step 2: Disable the ACM add-on

Delete the `MultiClusterHub` first for a graceful drain, then disable the add-on. Remove the metering secret.

```bash
oc --context hub delete multiclusterhub multiclusterhub -n open-cluster-management --ignore-not-found --timeout=900s
ibmcloud oc cluster addon disable acm -c hub-cluster -f
oc --context hub delete secret ibm-cloud-credentials -n kube-system --ignore-not-found
```

`oc --context hub get multiclusterhub -A` lists nothing and the ACM CSVs are gone.

## Step 3: Delete the clusters

Deleting a cluster removes its masters and its etcd KMS enablement. Check each ID before you run the command.

```bash
ibmcloud oc cluster rm --cluster <PROD_CLUSTER_ID> --force-delete-storage -f
ibmcloud oc cluster rm --cluster <DR_CLUSTER_ID> --force-delete-storage -f
ibmcloud oc cluster rm --cluster <HUB_CLUSTER_ID> --force-delete-storage -f
ibmcloud oc clusters | grep -E 'hub-cluster|prod-cluster|dr-cluster' || echo "all deleted"
```

A deleted cluster name stays reserved for about 60 to 90 seconds. The delete also removes the cluster's VPC load balancers and worker VSIs. It does not remove the VPCs and subnets.

## Step 4: Remove the IBM Cloud resources

This step is optional. Run it only to remove the whole footprint. Check each resource first, because a resource group can hold things that are not part of this series. A group may contain other environments and a shared Transit Gateway. Delete only the resources you created, and never the group when it holds anything else.

Delete these in this order, and confirm each is not used by anything you keep:

- **Key Protect:** delete the clusters first, so the key registrations clear. Then delete each Key Protect instance, or its root keys with `ibmcloud kp key delete <KEY_ID> -i <KP_INSTANCE_ID>`.
- **Cloud Object Storage, Cloud Logs, Cloud Monitoring, Workload Protection, DNS Services:** delete each instance with `ibmcloud resource service-instance-delete <NAME> -f --recursive`.
- **IAM:** delete the Service ID `odf-kms-reader` and the trusted profile for ACM metering.
- **Transit Gateway:** delete only the connections of your VPCs. Never delete a gateway that other VPCs use.
- **VPCs:** delete the endpoint gateways, then the subnets, then the public gateways, then the VPC. A subnet does not delete while a VPE, load balancer or VSI holds an IP on it.

Leave the authorization `containers-kubernetes` to `is`. It is account-wide, and every ROKS VPC cluster in the account needs it for volume provisioning. Leave the `containers-kubernetes` to `kms` authorizations as well. They are shared and harmless once the Key Protect instances are gone. Several deletes are asynchronous or have ordering rules, so the script `scripts/teardown-ibmcloud.sh` needed 2 to 5 runs, and it ignores resources that are already gone. After step 3, list what remains. The `iks-*`, `kube-*`, `pvc-*` and `nlb-*` entries and the floating IPs belong to the clusters and disappear when the clusters go. Do not delete them by hand.

## Next steps

- To build the environment again, start at [Create three OpenShift clusters for ODF Regional DR](01-create-three-openshift-clusters-for-odf-dr.md).

## Where these come from

- IBM Cloud, Removing clusters: https://cloud.ibm.com/docs/openshift?topic=openshift-remove
- IBM Cloud, Disabling add-ons: https://cloud.ibm.com/docs/openshift?topic=openshift-managed-addons
