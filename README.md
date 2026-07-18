# k8s-ha-cluster-ansible

Ansible automation to provision a **highly available, multi-master Kubernetes cluster** with an **external etcd** topology, a **keepalived (VRRP) virtual IP** in front of the API servers, and a batteries-included networking stack (Calico CNI, MetalLB load balancer, Contour ingress).

The playbooks take a set of bare/virtual machines from a clean OS to a production-style HA control plane, fully driven by a single inventory file.

---

## Highlights

- **HA control plane** — 3 stacked-role masters fronted by a keepalived VIP so the API server survives the loss of any single master.
- **External etcd cluster** — dedicated etcd running on the masters with mutual TLS certificates generated via `cfssl`.
- **containerd** runtime installed from the Docker CE repository (Docker Engine is no longer used).
- **Calico** for pod networking, **MetalLB** for bare-metal `LoadBalancer` services, and **Contour** for ingress.
- **Idempotent, role-based** layout — every concern is a reusable Ansible role driven by inventory variables.

---

## Architecture

```mermaid
flowchart TB
    subgraph clients[Clients / kubectl]
        U[Users & CI]
    end

    U -->|"https://VIP:6443"| VIP{{"Keepalived VIP<br/>192.168.120.109"}}

    subgraph cp["Control Plane (HA)"]
        direction LR
        M1["k8s-master01<br/>prio 110<br/>apiserver • scheduler • controller"]
        M2["k8s-master02<br/>prio 100<br/>apiserver • scheduler • controller"]
        M3["k8s-master03<br/>prio 90<br/>apiserver • scheduler • controller"]
    end

    VIP -.VRRP failover.- M1
    VIP -.-> M2
    VIP -.-> M3

    subgraph etcd["External etcd cluster (mTLS)"]
        direction LR
        E1[(etcd01)]
        E2[(etcd02)]
        E3[(etcd03)]
    end

    M1 --> etcd
    M2 --> etcd
    M3 --> etcd
    E1 --- E2 --- E3

    subgraph workers["Worker nodes"]
        W1["k8s-worker01<br/>kubelet • kube-proxy • containerd"]
    end

    M1 --> W1
    M2 --> W1
    M3 --> W1

    subgraph addons["Cluster add-ons"]
        C["Calico CNI<br/>pod net 10.244.0.0/16"]
        MB["MetalLB<br/>pool 192.168.120.114-116"]
        CT["Contour Ingress"]
    end

    workers -.hosts.-> addons
```

### Topology summary

| Component            | Role                                              | Example value            |
|----------------------|---------------------------------------------------|--------------------------|
| Keepalived VIP       | Single stable API endpoint (VRRP failover)        | `192.168.120.109:6443`   |
| Masters              | API server / scheduler / controller-manager       | `master01/02/03`         |
| External etcd        | Cluster datastore with mutual TLS                 | etcd `3.5.15`            |
| Workers              | Run application workloads                          | `worker01`               |
| CNI                  | Pod networking                                     | Calico, `10.244.0.0/16`  |
| LoadBalancer         | Bare-metal service IPs                             | MetalLB pool             |
| Ingress              | HTTP/HTTPS routing                                 | Contour                  |
| Container runtime    | OCI runtime on every node                          | containerd               |
| Kubernetes           | Cluster version                                    | `1.29.0`                 |

---

## Repository layout

```
.
├── ansible.cfg                 # points at inventory/mycluster, disables host key checking
├── inventory/
│   ├── mycluster               # hosts + all cluster variables (edit this)
│   └── group_vars/
│       └── all.yml             # secrets (encrypt with ansible-vault)
├── playbooks/                  # one entrypoint playbook per stage
└── roles/                      # reusable roles (docker, etcd, keepalived, calico, ...)
```

---

## Prerequisites

- A control machine with **Ansible** installed and SSH access (key-based) to all nodes.
- Target nodes running a supported Linux distribution with `sudo`/root privileges.
- Odd number of masters (3 recommended) and at least one worker.
- Network interface name and a free VIP on the node subnet.

---

## Configuration

All cluster settings live in **`inventory/mycluster`**. Define your hosts and the `[all:vars]` block:

```ini
[k8s-masters]
k8s-master01 ansible_host=192.168.120.114 keepalived_priority=110
k8s-master02 ansible_host=192.168.120.112 keepalived_priority=100
k8s-master03 ansible_host=192.168.120.113 keepalived_priority=90

[k8s-workers]
k8s-worker01 ansible_host=192.168.120.115

[all:vars]
kubernetes_version=1.29
kubelet_version=1.29.0
kubeadm_version=1.29.0
kubectl_version=1.29.0
etcd_version=3.5.15
virtual_ip=192.168.120.109          # keepalived VIP / control_plane_endpoint
kube_api_server=192.168.120.109
pod_network=10.244.0.0/16           # must not overlap the node subnet
metallb_ip=192.168.120.114-192.168.120.116
network_interface=ens192            # NIC keepalived binds the VIP to
```

> `keepalived_priority` must be **distinct per master**; the highest value becomes the initial VIP holder.

### Secrets

`inventory/group_vars/all.yml` holds the keepalived/VRRP shared password. **Encrypt it before use:**

```bash
ansible-vault encrypt inventory/group_vars/all.yml
# then run playbooks with --ask-vault-pass (or --vault-password-file)
```

---

## Installation

Run the playbooks **in order** once `inventory/mycluster` is configured:

```bash
ansible-playbook playbooks/etc-hosts-entry.yaml
ansible-playbook playbooks/add-repository.yaml
ansible-playbook playbooks/docker-setup.yaml
ansible-playbook playbooks/pre-requisities-kubeadm.yaml
ansible-playbook playbooks/kubernetes-setup.yaml
ansible-playbook playbooks/firewall-setup.yaml
ansible-playbook playbooks/cfssl-setup.yaml
ansible-playbook playbooks/generate-etcd-certs.yaml
ansible-playbook playbooks/etcd-prerequisite.yaml
ansible-playbook playbooks/etcd-setup.yaml
ansible-playbook playbooks/keepalived.yaml
ansible-playbook playbooks/kubeadm-init-prep.yaml
ansible-playbook playbooks/kubeadm-init-first-master.yaml
ansible-playbook playbooks/kubeadm-init-other-master.yaml
ansible-playbook playbooks/insecure-registry.yaml
ansible-playbook playbooks/calico.yaml
ansible-playbook playbooks/metallb-setup.yaml
ansible-playbook playbooks/contour-setup.yaml
```

`ansible.cfg` already points at `inventory/mycluster`, so `-i` is optional.

### What each stage does

| Stage | Playbook | Purpose |
|-------|----------|---------|
| 1 | `etc-hosts-entry` | Populate `/etc/hosts` on every node |
| 2 | `add-repository` | Add Kubernetes / container runtime repos |
| 3 | `docker-setup` | Install and configure containerd |
| 4 | `pre-requisities-kubeadm` | Kernel modules, sysctl, swap off |
| 5 | `kubernetes-setup` | Install kubelet / kubeadm / kubectl |
| 6 | `firewall-setup` | Open required ports |
| 7 | `cfssl-setup` | Install cfssl for cert generation |
| 8 | `generate-etcd-certs` | Generate the etcd CA and mTLS certs |
| 9-10 | `etcd-prerequisite`, `etcd-setup` | Deploy the external etcd cluster |
| 11 | `keepalived` | Bring up the VRRP virtual IP |
| 12 | `kubeadm-init-prep` | Render `kubeadm-config.yaml` |
| 13-14 | `kubeadm-init-first-master`, `kubeadm-init-other-master` | Bootstrap and join the control plane |
| 15 | `insecure-registry` | Configure registry access (optional) |
| 16 | `calico` | Install the Calico CNI |
| 17 | `metallb-setup` | Install MetalLB + address pool |
| 18 | `contour-setup` | Install the Contour ingress controller |

---

## Verifying the cluster

From any master (or with the fetched kubeconfig pointed at the VIP):

```bash
kubectl get nodes -o wide
kubectl get pods -A
```

All masters should show `Ready` control-plane roles, and the API should stay reachable through the VIP even if a master is rebooted.

---

## Contributing

Pull requests are welcome. For major changes, please open an issue first to discuss what you would like to change.

## License

[MIT](https://choosealicense.com/licenses/mit/)
