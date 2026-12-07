# Connect two ROKS clusters with Submariner on IBM Cloud

<!-- evidence: executed where="prod-cluster and dr-cluster" date=2026-07-21 -->

Install Submariner through ACM so pods and services on the production and DR clusters reach each other over the private network. Part 4 of 8.

By the end of this tutorial you will have:

- a Submariner broker on the hub for the `default` cluster set;
- a Submariner gateway on `prod` and on `dr`, connected over the Transit Gateway with no NAT;
- a check that shows the connection state and the private IP it uses.

![Submariner gateways on the production and DR clusters connect over the private Transit Gateway between the two VPCs. The broker runs on the hub.](../images/04-connect-clusters-with-submariner.drawio.svg)

[Download the diagram (SVG with the draw.io source embedded)](../images/04-connect-clusters-with-submariner.drawio.svg). Bold items are created in this tutorial. Grey items exist from earlier parts.

1. The broker on the hub holds the shared connection data.
2. A gateway pod on `prod` and one on `dr` run an IPsec tunnel between them.
3. The tunnel crosses the Transit Gateway that joins the two VPCs.

## Before you begin

- You finished [Install ACM on a ROKS hub and import two clusters](03-install-acm-and-import-clusters.md). `prod` and `dr` are available in the `default` cluster set.
- A Transit Gateway joins the production VPC and the DR VPC. The gateway pods use their private node IPs across it.
- The pod and service ranges of `prod` and `dr` do not overlap (part 1).

## Terms used in this tutorial

- **Submariner:** open-source software that connects the pod and service networks of several clusters.
- **Broker:** the Submariner component that holds the data clusters use to find each other. It runs on the hub here.
- **Gateway:** a pod on one node of each cluster that builds the tunnel. With `hostNetwork` it advertises the node's private IP.
- **Libreswan:** the IPsec implementation (cable driver) that carries the tunnel.
- **NAT traversal:** Submariner's `NATTEnable` setting. It is `false` here because the tunnel crosses no NAT.
- **Transit Gateway:** the IBM Cloud service that routes between VPCs over IBM's private network.
- **Globalnet:** off in this series (part 1).
- **Private-IP-only workers:** the ROKS VPC workers have no floating IPs.

## Step 1: Understand why the load balancer stays off

Submariner can publish the gateway through a public `LoadBalancer` service. The workers here have private IPs only, so that service stays at `EXTERNAL-IP <pending>`, and a tunnel cannot use it. The setting `loadBalancerEnable: false` makes the gateway pods advertise their private node IPs. Libreswan then connects across the Transit Gateway with `nat_enabled=false`, at about 28 ms between regions.

If you set `loadBalancerEnable` to `true` by mistake, switch it to `false` with this command and delete the leftover `submariner-gateway` service. The operator does not remove an existing load balancer service, and it stays as a billable orphan.

```bash
oc --context hub patch submarinerconfig submariner -n <prod|dr> --type merge -p '{"spec":{"loadBalancerEnable":false}}'
```

## Step 2: Create the broker on the hub

The broker serves the `default` cluster set. Globalnet stays off.

```bash
cat <<'EOF' | oc --context hub apply -f -
apiVersion: submariner.io/v1alpha1
kind: Broker
metadata: { name: submariner-broker, namespace: default-broker }
spec: { globalnetEnabled: false }
EOF
```

This guide places the broker on the hub, and that build worked. Another IBM team advises creating the broker on the primary site. This project has not reproduced their result.

## Step 3: Create the configuration and the add-on for each cluster

Create a `SubmarinerConfig` and a `ManagedClusterAddOn` in the hub namespace of each managed cluster. The settings are `cableDriver: libreswan`, one gateway and port 4500 for NAT traversal. Repeat the commands for `dr` and change the namespace.

```bash
cat <<'EOF' | oc --context hub apply -f -
apiVersion: submarineraddon.open-cluster-management.io/v1alpha1
kind: SubmarinerConfig
metadata: { name: submariner, namespace: prod }
spec:
  cableDriver: libreswan
  IPSecNATTPort: 4500
  NATTEnable: false
  gatewayConfig: { gateways: 1 }
  loadBalancerEnable: false
---
apiVersion: addon.open-cluster-management.io/v1alpha1
kind: ManagedClusterAddOn
metadata: { name: submariner, namespace: prod }
spec: { installNamespace: submariner-operator }
EOF
```

ACM installs Submariner into `submariner-operator` on each cluster.

## Step 4: Check the connection

Read the add-on condition on the hub and the gateway connection on `prod`.

```bash
oc --context hub get managedclusteraddon submariner -n prod -o jsonpath='{.status.conditions[?(@.type=="SubmarinerConnectionDegraded")].status}{"\n"}'
oc --context prod get gateways.submariner.io -n submariner-operator \
  -o jsonpath='{range .items[*].status.connections[*]}{.endpoint.cluster_id}={.status} usingIP={.usingIP} nat={.endpoint.nat_enabled}{"\n"}{end}'
```

The first command prints `False`. The second prints `dr=connected` with a private node IP in the `10.68` range as `usingIP` and `nat=false`. A private IP and no NAT show that the tunnel crosses the Transit Gateway and not a public load balancer.

## Next steps

- For other connection problems, read the Submariner documentation: https://submariner.io/operations/troubleshooting/
- To undo this part, follow [Tear down the DR layer](10-tear-down-the-odf-dr-layer.md), step 5.
- Continue with [Configure ODF Regional DR](05-configure-odf-regional-dr.md).

## Where these come from

- Submariner documentation: https://submariner.io/
- Red Hat ACM, Submariner networking: https://docs.redhat.com/en/documentation/red_hat_advanced_cluster_management_for_kubernetes/2.16/html/networking/index
