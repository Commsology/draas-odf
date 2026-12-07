# Enable ODF with Key Protect encryption on ROKS

<!-- evidence: executed where="prod-cluster in eu-de, dr-cluster in eu-es" date=2026-07-20 -->

Enable the ODF add-on on the production and DR clusters with Ceph encryption keyed by IBM Key Protect, then check Ceph health. Part 2 of 8.

By the end of this tutorial you will have:

- a Key Protect root key and a secret on each cluster that holds it;
- the ODF 4.21.0 add-on running on `prod` and `dr` with cluster-wide and per-drive encryption;
- three object storage daemons (OSDs) on each cluster, with Ceph at `HEALTH_OK`;
- NooBaa switched on, which part 5 needs.

![ODF with Key Protect on the production and DR clusters: the secret, the add-on, three OSDs on VPC block volumes and NooBaa.](../images/02-enable-odf-with-key-protect-encryption.drawio.svg)

[Download the diagram (SVG with the draw.io source embedded)](../images/02-enable-odf-with-key-protect-encryption.drawio.svg). Bold items are created in this tutorial. Grey items exist from [part 1](01-create-three-openshift-clusters-for-odf-dr.md).

1. The `ibm-hpcs-secret` secret holds the Key Protect API key and root key ID.
2. The ODF add-on deploys the storage cluster.
3. Three OSDs on VPC block volumes store the data, encrypted with keys wrapped by the Key Protect root key.
4. NooBaa, ODF's object gateway, stores the disaster recovery metadata in part 5.

## Before you begin

- You finished [Create three OpenShift clusters for ODF Regional DR](01-create-three-openshift-clusters-for-odf-dr.md). The `prod` and `dr` contexts work.
- The VPC storage authorization from part 1 exists.
- Each cluster's Key Protect instance has a Service ID with the roles `Reader`, `ReaderPlus` and `Writer` on Key Protect. Wrapping and creating keys needs `Writer`. Create the roles with `ibmcloud iam service-policy-create <SERVICE_ID> --roles Reader,ReaderPlus,Writer --service-name kms`.

Placeholders:

- `<KP_SERVICE_API_KEY>` is an API key of that Service ID. Keep it out of shell history; read it from a file or a secret manager.
- `<KP_ROOT_KEY_ID>` is a root key used only for ODF drive encryption in that cluster's Key Protect instance.
- `<KP_INSTANCE_ID>`, `<KP_SERVICE_NAME>` and `<KP_REGION>` identify the Key Protect instance and its region (`eu-de` for production, `eu-es` for DR).
- `<CLUSTER_NAME>` is `prod-cluster` or `dr-cluster`.

## Terms used in this tutorial

- **OSD:** object storage daemon. The Ceph process that stores data on one disk.
- **Ceph:** the distributed storage system under ODF.
- **Add-on:** ROKS installs and manages ODF as an IBM Cloud add-on, not as a plain operator. Disable it with the CLI. Deleting its namespace by hand makes the add-on controller fight you.
- **`OcsCluster`:** the IBM resource, `ocscluster-auto`, that holds the add-on's settings. Editing it changes the storage cluster. `addon update` changes only the version.
- **Failure domain:** the unit Ceph spreads replicas across. In these clusters it is the host.
- **NooBaa:** ODF's Multicloud Object Gateway. It provides the S3 object storage that stores Ramen metadata.
- **Root key and DEK:** the root key lives in Key Protect. ODF generates a data encryption key (DEK) per drive and stores it wrapped by the root key.
- **Msgr2 secure mode:** Ceph's encrypted wire protocol between daemons. `encryptionInTransit=true` turns it on.
- **Key Protect and HPCS:** Key Protect is the IBM Cloud key management service. The add-on parameter names start with `hpcs` because they were written for Hyper Protect Crypto Services, but they also accept a Key Protect instance.

## Step 1: Do not create the metering secret on the ODF clusters

The `ibm-cloud-credentials` secret in `kube-system` turns on workload identity for a trusted profile. It is needed only by ACM on the hub ([part 3](03-install-acm-and-import-clusters.md)). On an ODF cluster, the VPC block storage driver adopts that profile as its identity on its next token refresh, 30 to 40 minutes later. If the profile has no VPC `is` and resource-group access, every volume creation then fails with `volume_resource_group_not_found`. Volumes made before the switch still work, which makes the failure look intermittent. ODF runs healthy without the secret, so skip it on `prod` and `dr`.

Check that it is absent:

```bash
oc --context prod get secret ibm-cloud-credentials -n kube-system
```

The command reports `NotFound`.

## Step 2: Create the Key Protect secret

The add-on reads the Key Protect API key and the root key ID from a secret named `ibm-hpcs-secret` in `openshift-storage`. The namespace must exist before the add-on is enabled. Use a root key made for ODF in each cluster. Do not reuse the worker-volume or etcd key. Run the command for `prod` first, then repeat it for `dr` with `CTX=dr`.

```bash
CTX=prod
oc --context $CTX create namespace openshift-storage --dry-run=client -o yaml | oc --context $CTX apply -f -
cat <<EOF | oc --context $CTX apply -f -
apiVersion: v1
kind: Secret
metadata: { name: ibm-hpcs-secret, namespace: openshift-storage }
type: Opaque
data:
  IBM_KP_SERVICE_API_KEY: $(echo -n "<KP_SERVICE_API_KEY>" | base64)
  IBM_KP_CUSTOMER_ROOT_KEY: $(echo -n "<KP_ROOT_KEY_ID>" | base64)
EOF
```

`IBM_KP_SERVICE_API_KEY` is the Service ID key. `IBM_KP_CUSTOMER_ROOT_KEY` is the root key ID, not the key material.

## Step 3: Enable the ODF add-on with encryption

Enable the add-on with its parameters. The parameters do the following:

- `osdSize=512Gi` and `numOfOsd=1` size the disks. `numOfOsd` counts OSDs per failure zone.
- `osdStorageClassName` selects the VPC block storage class for the OSD disks.
- `clusterEncryption=true` encrypts all OSDs. `hpcsEncryption=true` and the `hpcs*` parameters bind the keys to Key Protect. `encryptionInTransit=true` turns on Ceph msgr2 secure mode.
- `hpcsBaseUrl` is the regional Key Protect endpoint. It differs per cluster. `hpcsTokenUrl` is `https://iam.cloud.ibm.com/identity/token`. The `/oidc/token` path does not work.
- `ignoreNoobaa=true` sets the storage cluster's multi-cloud gateway to `ignore`. It does not deploy NooBaa, so step 5 turns it back on.

```bash
ibmcloud oc cluster addon enable openshift-data-foundation \
  -c <CLUSTER_NAME> --version 4.21.0 \
  --param "odfDeploy=true" --param "osdSize=512Gi" --param "numOfOsd=1" \
  --param "osdStorageClassName=ibmc-vpc-block-metro-10iops-tier" \
  --param "billingType=advanced" --param "resourceProfile=balanced" \
  --param "ignoreNoobaa=true" --param "clusterEncryption=true" \
  --param "encryptionInTransit=true" --param "hpcsEncryption=true" \
  --param "hpcsSecretName=ibm-hpcs-secret" \
  --param "hpcsInstanceId=<KP_INSTANCE_ID>" \
  --param "hpcsServiceName=<KP_SERVICE_NAME>" \
  --param "hpcsBaseUrl=https://<KP_REGION>.kms.cloud.ibm.com" \
  --param "hpcsTokenUrl=https://iam.cloud.ibm.com/identity/token" -f
```

The storage cluster takes about 15 to 30 minutes to reach `Ready`. Version 4.21.0 of ODF runs on OpenShift 4.21 and starts with encryption. The log line `empty KMS server connection address` can appear and does not stop the cluster. Judge success by whether the OSDs start and Ceph reaches `HEALTH_OK`.

## Step 4: Raise the OSD count to three

On a single-zone cluster, `numOfOsd=1` produces one OSD with no redundancy, although the Ceph pool wants three replicas. Ceph then stays at `HEALTH_WARN`. Patch the `OcsCluster` to three OSDs. The operator then reconciles one OSD per host. The failure domain is `host`. Run it on each cluster.

```bash
oc --context prod patch ocscluster ocscluster-auto --type merge -p '{"spec":{"numOfOsd":3}}'
```

The patch changes the add-on's source of truth. The add-on parameters cannot be changed with `addon update`.

## Step 5: Switch NooBaa on

Part 5 stores Ramen metadata in an S3 bucket on in-cluster NooBaa. Without NooBaa, the MirrorPeer waits forever. Turn it on in both clusters before you continue.

```bash
for c in prod dr; do oc --context $c patch ocscluster ocscluster-auto --type merge -p '{"spec":{"ignoreNoobaa":false}}'; done
```

NooBaa then adds core, database and endpoint pods, a `noobaa-db` volume claim and a pv-pool backing store to each cluster.

## Step 6: Check ODF and Ceph

Check the storage cluster phase and encryption, and the Ceph health, on both clusters.

```bash
oc --context prod get storagecluster -n openshift-storage \
  -o jsonpath='{.items[0].status.phase}{"  enc="}{.items[0].spec.encryption.enable}{"\n"}'
oc --context prod get cephcluster -n openshift-storage -o jsonpath='{.items[0].status.ceph.health}{"\n"}'
oc --context prod get sc | grep ocs-storagecluster
oc --context prod get noobaa noobaa -n openshift-storage -o jsonpath='{.status.phase}{"\n"}'
```

The storage cluster shows `Ready` with encryption enabled. Ceph shows `HEALTH_OK`. The list of storage classes includes `ocs-storagecluster-ceph-rbd`, `ocs-storagecluster-ceph-rbd-virtualization` and `ocs-storagecluster-cephfs`. NooBaa shows `Ready`. Repeat with `--context dr`.

## Next steps

- To undo this part, follow [Delete the add-ons, clusters and IBM Cloud resources](11-delete-the-clusters-and-ibm-cloud-resources.md), step 1.
- Continue with [Install ACM and import the clusters](03-install-acm-and-import-clusters.md).

## Where these come from

- Red Hat OpenShift Data Foundation planning: https://docs.redhat.com/en/documentation/red_hat_openshift_data_foundation/4.21
- IBM Cloud, Installing ODF on VPC clusters: https://cloud.ibm.com/docs/openshift?topic=openshift-ocs-manage-deployment
- IBM Key Protect: https://cloud.ibm.com/docs/key-protect
