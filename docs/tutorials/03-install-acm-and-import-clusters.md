# Install ACM on a ROKS hub and import two clusters

<!-- evidence: executed where="hub-cluster in eu-es" date=2026-07-21 -->

Install Red Hat ACM 2.16 on the hub cluster as an IBM Cloud add-on, then import the production and DR clusters as managed clusters. Part 3 of 8.

By the end of this tutorial you will have:

- a trusted profile and a metering secret on the hub that the ACM add-on needs;
- the ACM 2.16.0 add-on running, with a `MultiClusterHub` in phase `Running`;
- the `prod` and `dr` clusters imported, in the `default` cluster set, and available to the hub.

![The hub cluster runs ACM and manages the production and DR clusters through an agent on each.](../images/03-install-acm-and-import-clusters.drawio.svg)

[Download the diagram (SVG with the draw.io source embedded)](../images/03-install-acm-and-import-clusters.drawio.svg). Bold items are created in this tutorial. Grey items exist from parts 1 and 2.

1. The trusted profile and the `ibm-cloud-credentials` secret on the hub.
2. The ACM add-on and its `MultiClusterHub`.
3. A klusterlet agent on each managed cluster, which connects back to the hub.

## Before you begin

- You finished [Enable ODF with Key Protect encryption on ROKS](02-enable-odf-with-key-protect-encryption.md).
- The `hub`, `prod` and `dr` contexts work.
- Rights to create a trusted profile and its access policies in the account.

## Terms used in this tutorial

- **Hub and managed cluster:** the hub runs ACM and decides. A managed cluster runs workloads and reports to the hub.
- **Klusterlet:** the agent that ACM installs on a managed cluster. It reports status to the hub and applies the work the hub sends.
- **`ManagedCluster`:** the hub-side object that represents one managed cluster. `hubAcceptsClient: true` lets the hub accept the cluster's agent.
- **`ManagedClusterSet`:** a group of managed clusters. Submariner needs the clusters in a set.
- **`KlusterletAddonConfig`:** the hub-side settings for the add-on agents on one managed cluster.
- **Trusted profile:** an IBM Cloud IAM identity that a workload assumes. Here pods in `kube-system` assume it.
- **Metering secret:** the `ibm-cloud-credentials` secret. The ACM add-on checks for it before it installs the product.

## Step 1: Create the trusted profile

ACM's billing check needs a trusted profile that pods in `kube-system` can assume. Create it once for the account. The trust rule allows any ROKS service account in `kube-system` to assume the profile. The three policies give it the roles the metering needs. The `billing` service has no plain `Reader` role, and `satellite` exposes `Manager,Reader`. Check role names with `ibmcloud iam roles --service <service>`.

```bash
PROF=roks-addon-metering-profile
ibmcloud iam trusted-profile-create $PROF --description "Metering for ROKS ACM add-on"
ibmcloud iam trusted-profile-rule-create $PROF --name kube-system-roks-sa --type Profile-CR \
  --cr-type ROKS_SA --conditions "claim:namespace,operator:EQUALS,value:kube-system"
ibmcloud iam trusted-profile-policy-create $PROF --roles Editor,Operator --service-name billing
ibmcloud iam trusted-profile-policy-create $PROF --roles Manager,Editor  --service-name containers-kubernetes
ibmcloud iam trusted-profile-policy-create $PROF --roles Manager,Reader  --service-name satellite
PID=$(ibmcloud iam trusted-profiles --output json | jq -r '.[]|select(.name=="'$PROF'")|.id')
echo "PROFILE_ID=$PID"
```

The last line prints the profile ID, which starts with `Profile-`. Step 2 uses it.

## Step 2: Create the metering secret on the hub

The ACM add-on does not create the `MultiClusterHub` until the secret `ibm-cloud-credentials` exists in `kube-system`. Create it on the hub only. On the ODF clusters this secret breaks volume creation (part 2, step 1).

```bash
B64=$(printf 'IBMCLOUD_AUTHTYPE=pod-identity\nIBMCLOUD_PROFILEID=%s' "$PID" | base64 | tr -d '\n')
cat <<EOF | oc --context hub apply -f -
apiVersion: v1
kind: Secret
metadata: { name: ibm-cloud-credentials, namespace: kube-system }
type: Opaque
data: { ibm-credentials.env: ${B64} }
EOF
```

If you create the secret after the add-on has started, restart the ACM operator so it runs its check again: `oc --context hub rollout restart deploy/ibm-acm-operator-controller-manager -n kube-system`. The operator log then shows `Billing prerequisite check: secret is configured`.

## Step 3: Enable the ACM add-on

The add-on asks for a license acceptance. `isLicenseAccepted` defaults to `false`, and without `true` the command prompts and cancels. `-f` skips the prompt. The other options, `billingPlan=KUBERNETES` and `managedClusters`, work at their defaults.

```bash
ibmcloud oc cluster addon enable acm --cluster hub-cluster --version 2.16.0 \
  --param "isLicenseAccepted=true" -f
```

The install takes 15 to 20 minutes. The `multiclusterhub` custom resource definition does not exist until the operator is partway through.

## Step 4: Check the hub

Read the `MultiClusterHub` phase and the operator versions.

```bash
oc --context hub get multiclusterhub -A
oc --context hub get csv -A | grep -E 'advanced-cluster-management|multicluster-engine'
```

The `MultiClusterHub` shows phase `Running`. The ACM and multicluster engine operators are listed.

## Step 5: Import production and DR

For each managed cluster, create a `ManagedCluster` and a `KlusterletAddonConfig` on the hub. The label puts the cluster in the `default` cluster set. Submariner needs that set in [part 4](04-connect-clusters-with-submariner.md). The example is for `prod`. Repeat it for `dr`.

```bash
cat <<'EOF' | oc --context hub apply -f -
apiVersion: cluster.open-cluster-management.io/v1
kind: ManagedCluster
metadata:
  name: prod
  labels:
    cluster.open-cluster-management.io/clusterset: default
spec:
  hubAcceptsClient: true
---
apiVersion: agent.open-cluster-management.io/v1
kind: KlusterletAddonConfig
metadata: { name: prod, namespace: prod }
spec:
  clusterName: prod
  clusterNamespace: prod
  applicationManager:   { enabled: true }
  certPolicyController: { enabled: true }
  policyController:     { enabled: true }
  searchCollector:      { enabled: true }
EOF
```

The hub creates a secret named `<cluster>-import` in the namespace `<cluster>`. It holds the manifests that install the agent (the klusterlet). Apply them on the managed cluster, in this order. The commands need an admin context for the managed cluster, and no token. Repeat them for `dr` with `prod` replaced by `dr` in both places.

```bash
oc --context hub get secret prod-import -n prod -o jsonpath='{.data.crds\.yaml}' | base64 -d | oc --context prod apply -f -
oc --context hub get secret prod-import -n prod -o jsonpath='{.data.import\.yaml}' | base64 -d | oc --context prod apply -f -
```

## Step 6: Check the managed clusters

List the managed clusters on the hub.

```bash
oc --context hub get managedcluster
```

The list shows `prod` and `dr` with `HUB ACCEPTED` true and `AVAILABLE` `True`, next to `local-cluster`. Both are in the `default` cluster set.

## Next steps

- To undo this part, see [Tear down the DR layer](10-tear-down-the-odf-dr-layer.md), step 6, and [Delete the add-ons, clusters and IBM Cloud resources](11-delete-the-clusters-and-ibm-cloud-resources.md), step 2.
- Continue with [Connect the clusters with Submariner](04-connect-clusters-with-submariner.md).

## Where these come from

- Red Hat Advanced Cluster Management 2.16 documentation: https://docs.redhat.com/en/documentation/red_hat_advanced_cluster_management_for_kubernetes/2.16
- IBM Cloud, Advanced Cluster Management add-on: https://cloud.ibm.com/docs/openshift?topic=openshift-acm
