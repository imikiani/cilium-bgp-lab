# Cilium BGP Peering Lab

This lab demonstrates eBGP peering between Cilium's BGP control plane on a
Kind Kubernetes cluster and an FRRouting (FRR) router deployed with
Containerlab. It reproduces the lab's `10.0.0.x` peering address plan.

The Vagrant workflow provisions the host tools, deploys the topology, installs
Cilium, and applies the BGP resources. You can also run the topology and
configuration steps directly on a Linux host.

## Topology and address plan

| Device | Interface | Address | ASN |
| --- | --- | --- | --- |
| FRR router `r1` | `eth1` | `10.0.0.2/30` | 65001 |
| Kind worker `k8s-worker` | `eth1` | `10.0.0.1/30` | 65000 |
| FRR router `r1` | `eth2` | `10.0.0.5/30` | 65001 |
| Kind worker `k8s-worker2` | `eth1` | `10.0.0.6/30` | 65000 |

Cilium advertises PodCIDRs to the FRR router. The Kubernetes worker nodes are
labeled `bgp-peer=true`; the Cilium BGP configuration selects those nodes.

## Requirements

- For the Vagrant workflow: Vagrant and a supported provider such as
  VirtualBox or libvirt (with hardware virtualization enabled). Use a host OS
  supported by your provider; the Ansible provisioner requires a supported
  Unix-like environment (for example, Linux or macOS, or WSL on Windows).
- For the direct workflow: a Linux host with Docker, Kind, Containerlab, Helm,
  `kubectl`, and the Cilium CLI

Docker is installed inside the VM by the Vagrant provisioner, so it does not
need to be installed separately on the host for the Vagrant workflow.

The Vagrant VM is configured with 2 CPUs and 4 GB of memory.

## Installation

### With Vagrant

Install Vagrant and a provider (VirtualBox or libvirt) on the host. Create a
Python virtual environment for the Ansible provisioner and install the
`kubernetes.core` collection used by the playbook:

```bash
python3 -m venv venv
source venv/bin/activate
pip install -U pip
pip install ansible
ansible-galaxy collection install kubernetes.core
```

From the project directory, start and provision the VM:

```bash
vagrant up
```

Vagrant runs [playbook.yml](playbook.yml), which installs Docker, Containerlab,
Kind, Helm, `kubectl`, and the Cilium CLI in the VM; deploys the Containerlab
topology; installs Cilium; and applies the BGP manifest. The local `lab/`
directory is synced into the VM.

Connect to the VM to inspect the lab:

```bash
vagrant ssh
kubectl get nodes
cilium status
cilium bgp peers
```

### Without Vagrant (Linux)

Install and start Docker, then install Kind and Containerlab using their
official instructions:

- [Docker Engine installation](https://docs.docker.com/engine/install/)
- [Kind installation](https://kind.sigs.k8s.io/docs/user/quick-start/#installation)
- [Containerlab installation](https://containerlab.dev/install/)

Install Helm, `kubectl`, and the [Cilium CLI](https://docs.cilium.io/en/stable/gettingstarted/k8s-install-default/)
as well. These tools are needed to configure and verify Cilium after the
topology is deployed. Ensure your user can access Docker and run Containerlab.

From the project root, deploy the topology:

```bash
containerlab deploy -t lab/containerlab/clab.yaml
```

Export the Kind kubeconfig, install Cilium, and apply the BGP resources:

```bash
kind export kubeconfig --name k8s

CONTROL_PLANE_IP=$(docker inspect k8s-control-plane \
  --format '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}')

helm repo add cilium https://helm.cilium.io/
helm repo update
helm upgrade --install cilium cilium/cilium \
  --namespace kube-system \
  --set bgpControlPlane.enabled=true \
  --set operator.rollOutPods=true \
  --set routingMode=native \
  --set autoDirectNodeRoutes=true \
  --set ipv4NativeRoutingCIDR=10.0.0.0/8 \
  --set k8sServiceHost="${CONTROL_PLANE_IP}" \
  --set k8sServicePort=6443

kubectl apply -f lab/bgp-peering.yaml
```

Wait for the Cilium pods to become ready, then verify the cluster and BGP
peers:

```bash
kubectl get nodes
cilium status
cilium bgp peers
docker exec -it clab-k8s-bgp-lab-r1 \
  vtysh -c 'show bgp ipv4 unicast summary'
```

The FRR summary on `r1` shows the BGP sessions and their state. Established
sessions display a received-prefix count; a session that is not established
may show a state such as `Active` or `Idle`.

### Optional: test reachability to a pod from `r1`

Deploy a temporary NGINX pod and wait for it to become ready:

```bash
kubectl run nginx --image=nginx --restart=Never
kubectl wait --for=condition=Ready pod/nginx --timeout=120s
kubectl get pod nginx -o wide
```

Use the pod IP from the output to check the BGP-learned route and ping the pod
from the FRR router:

```bash
docker exec -it clab-k8s-bgp-lab-r1 \
  vtysh -c 'show ip route bgp'
docker exec -it clab-k8s-bgp-lab-r1 ping -c 4 <POD_IP>
```

Replace `<POD_IP>` with the address shown by `kubectl get pod`. If the BGP
session is established but ping fails, check the route and whether ICMP is
available or filtered; a failed ping alone does not mean BGP peering is down.
Remove the temporary pod when finished:

```bash
kubectl delete pod nginx
```

## View the topology graph

From the project root, generate a graph of the Containerlab topology:

```bash
containerlab graph -t lab/containerlab/clab.yaml
```

The topology file is `lab/containerlab/clab.yaml` (not `lab/clab.yaml`).

To display only the FRR router and the two Kind workers connected to it, use
Containerlab's `--node-filter` option:

```bash
containerlab graph -t lab/containerlab/clab.yaml \
  --node-filter r1,k8s-worker,k8s-worker2
```

The `k8s` node represents the Kind cluster, and `k8s-control-plane` represents
its control-plane container. Neither has a link to `r1` in this topology:
only the workers participate in the router peering links. Filtering them out
makes the graph focus on the BGP peering topology; it changes the graph display
only and does not alter the deployed lab.

## Tear down

To remove the Containerlab topology, run this from the project root (or inside
the Vagrant VM):

```bash
containerlab destroy -t lab/containerlab/clab.yaml
```

For the Vagrant workflow, you can also stop the VM with `vagrant halt`. To
remove the VM itself, run `vagrant destroy`.

## Project layout

- `Vagrantfile` — VM and Ansible provisioner configuration
- `playbook.yml` and `roles/` — host setup, Containerlab deployment, and
  Cilium installation
- `lab/containerlab/clab.yaml` — FRR and Kind topology
- `lab/containerlab/kind-config.yaml` — Kind cluster configuration and
  BGP-peer node labels
- `lab/containerlab/router-frr.conf` — FRR BGP configuration
- `lab/bgp-peering.yaml` — Cilium BGP cluster, peer, and advertisement
  resources
