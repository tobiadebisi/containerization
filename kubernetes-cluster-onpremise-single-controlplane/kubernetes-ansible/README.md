# Kubernetes Single-Control-Plane Deployment Guide

## 1. Purpose and scope

This is a single-control-plane design. The control plane and its etcd
instance are a single point of failure. Worker workloads may continue
running temporarily if the control plane becomes unavailable, but
cluster management, scheduling and many recovery operations will be
impaired.

However, hypervisor fault tolerance helps mitigate a single point of failure.

This document describes how to deploy a Kubernetes cluster with:

-   One control-plane node.
-   One or more worker nodes.
-   `containerd` as the container runtime.
-   `kubeadm`, `kubelet` and `kubectl` for cluster lifecycle and
    administration.
-   Calico as the Container Network Interface (CNI).
-   Ansible for repeatable operating-system preparation, installation,
    cluster initialization and worker registration.

The specific Debian-family Linux distributions used is Ubuntu. The playbook implementation use `apt`, `systemd`, and Debian package management.


## 2. Target architecture

``` text
                 Administrator / Ansible workstation
                               |
                               | SSH
                               v
                    +----------------------+
                    | Kubernetes Control   |
                    | Plane                |
                    | kubeadm / API server |
                    | scheduler / manager  |
                    | stacked etcd         |
                    +----------------------+
                         |            |
                         | Kubernetes |
                         | API :6443  |
                         |            |
              +----------+------------+----------+
              |                                   |
      +------------------+                +------------------+
      | Worker 01        |                | Worker 02        |
      | kubelet          |       ...      | kubelet          |
      | containerd       |                | containerd       |
      +------------------+                +------------------+

              Calico provides Pod networking
```

## 3. Infrastructure requirements

### 3.1 Suggested starting specification

These are planning values, not hard minimums. Size nodes based on
workload count, Pod density, storage, observability and expected growth.
``` text
  ------------------------------------------------------------------------------
  Node               Quantity   Suggested vCPU   Suggested RAM    Suggested disk
  --------------- ----------- ---------------- --------------- -----------------
  Control plane             1                4            8 GB        100 GB SSD
  Worker            1 or more             4--8        8--16 GB   100--150 GB SSD
```

For a production workload, size the control plane and etcd storage for the expected API and object churn as best fix.

### 3.2 Operating system and access

-   Ubuntu 26.04.1 LTS.
-   A supported CPU architecture, such as `amd64`.
-   Static IP addresses or stable DHCP reservations.
-   Unique hostnames.
-   SSH access from the Ansible controller.
-   A user with sudo password supplied at runtime.
-   Working DNS and time synchronization (NTP).
-   Outbound access to the Kubernetes `apt` repository and container image
    registries.
-   Sufficient disk space and memory on every node.

### 3.3 Addressing plan

Addresses from the nodes. You can replace the addresses below with a prefer address and choosen subnet mask.

``` text

  Host              Role            Example address
  ----------------- --------------- -----------------
  `k8s-master-01`   Control plane   `10.10.10.10`
  `k8s-worker-01`   Worker          `10.10.10.11`
  `k8s-worker-02`   Worker          `10.10.10.12`
```

All nodes must be able to communicate with one another over the required
Kubernetes and CNI ports.

### 3.4 Network and firewall requirements

The exact CNI ports depend on the selected Calico routing and
encapsulation mode. Apply firewall rules only for the features actually
enabled.
``` text
  -----------------------------------------------------------------------
  Source            Destination       Protocol/port     Purpose
  ----------------- ----------------- ----------------- -----------------
  Admin workstation Control plane     TCP 22            SSH
                                                        administration

  Worker nodes      Control plane     TCP 6443          Kubernetes API

  Control plane     Worker nodes      TCP 10250         Kubelet API

  Control plane     Control plane     TCP 2379--2380    etcd client/peer
                                                        traffic (single
                                                        node uses local
                                                        etcd)

  Nodes             Nodes             UDP 4789          Calico VXLAN, if
                                                        enabled

  Nodes             Nodes             TCP 179           Calico BGP, if
                                                        enabled

  Nodes             DNS resolvers     UDP/TCP 53        DNS

  Nodes             NTP servers       UDP 123           Time
                                                        synchronization
  -----------------------------------------------------------------------
```

Additional requirements:

-   Do not expose the Kubernetes API to untrusted networks.
-   Permit Pod-to-Pod traffic according to the selected Calico
    configuration.
-   Permit access to approved container registries.
-   Ensure all control planes can reach each other on etcd peer port
    2380.
-   Restrict etcd ports 2379 and 2380 to the control-plane nodes only.
-   Do not expose etcd to worker nodes, load balancers or public
    networks.
-   Confirm that network firewalls do not block health checks or return
    traffic.

## 4. Ansible controller requirements

Run Ansible from a Linux, macOS or WSL administration system with
network access to all target nodes.

The Ansible controller requires:

-   Ansible Core compatible with the project's modules and collections.
-   Python 3.
-   SSH access to every load balancer and Kubernetes node.
-   Sudo privileges on target nodes.
-   `community.general` if the preparation role uses
    `community.general.modprobe`.
-   `ansible.posix` if the configured callback or roles use it.

Install the collection:

``` bash
ansible-galaxy collection install community.general
ansible-galaxy collection install ansible.posix
```

Enables the `ansible.posix.profile_tasks` callback in `ansible.cfg`.

Check version:

``` bash
ansible --version
ansible-galaxy collection list
```

## 5. Repository structure

The single-control-plane playbook structure below:

``` text
kubernetes-ansible/
├── ansible.cfg
├── inventory/
│   └── hosts.yml
├── group_vars/
│   └── kubernetes.yml
│   └── all/
│       └── vault.yml (.gitignore)
├── site.yml
└── roles/
    ├── containerd/
    │   ├── tasks/main.yml
    │   └── handlers/main.yml
    ├── kubernetes_prerequisites/
    │   ├── tasks/main.yml
    │   └── handlers/main.yml
    ├── kubernetes_packages/
    │   └── tasks/main.yml
    ├── kubernetes_control_plane/
    │   └── tasks/main.yml
    ├── calico/
    │   └── tasks/main.yml
    └── kubernetes_verification/
        └── tasks/main.yml
```

The actual files and role names in the repository must match the
playbook.

## 6. Configure Ansible

### 6.1 `ansible.cfg`

Content below:

``` ini
[defaults]
inventory = ./inventory/hosts.yml
host_key_checking = False
interpreter_python = auto_silent
retry_files_enabled = False
timeout = 30
forks = 10
callbacks_enabled = ansible.posix.profile_tasks

[privilege_escalation]
become = True
become_method = sudo
become_ask_pass = False
```

For production, enable SSH host-key checking and managing
known hosts securely rather than disabling host-key verification.

### 6.2 Inventory: `inventory/hosts.yml`

``` yaml
---
all:
  children:
    kubernetes_control_plane:
      hosts:
        k8s-master-01:
          ansible_host: 10.10.10.10
          ansible_user: ubuntu
          kubernetes_node_ip: 10.10.10.10

    kubernetes_workers:
      hosts:
        k8s-worker-01:
          ansible_host: 10.10.10.11
          ansible_user: ubuntu
          kubernetes_node_ip: 10.10.10.11

        k8s-worker-02:
          ansible_host: 10.10.10.12
          ansible_user: ubuntu
          kubernetes_node_ip: 10.10.10.12

  vars:
    ansible_python_interpreter: /usr/bin/python3
```

Use stable, unique hostnames and addresses. The `kubernetes_node_ip`
variable should be the node's routable address used for Kubernetes node
communication.

### 6.3 Variables: `group_vars/kubernetes.yml`

Keep versions and network settings in one place, as shown below:

``` yaml
---
# Select a currently supported Kubernetes minor release.
# The package revision must be checked in the configured APT repository.
kubernetes_version: "v1.38.0"
kubernetes_minor_version: "v1.38"
kubernetes_package_version: "1.38.0-1.1"

kubernetes_apt_repository: "https://pkgs.k8s.io/core:/stable:/v1.38/deb/"
kubernetes_apt_key_url: "https://pkgs.k8s.io/core:/stable:/v1.38/deb/Release.key"
kubernetes_apt_keyring: /etc/apt/keyrings/kubernetes-apt-keyring.gpg
kubernetes_apt_repo_file: /etc/apt/sources.list.d/kubernetes.list

containerd_package: containerd
containerd_config_file: /etc/containerd/config.toml
kubernetes_cri_socket: unix:///run/containerd/containerd.sock

kubernetes_kernel_modules:
  - overlay
  - br_netfilter

kubernetes_pod_network_cidr: 192.168.0.0/16
kubernetes_service_network_cidr: 10.96.0.0/12

kubernetes_admin_user: ubuntu
kubernetes_admin_group: ubuntu
kubernetes_admin_home: /home/ubuntu

calico_version: "v3.33.1"
calico_operator_url: "https://raw.githubusercontent.com/projectcalico/calico/v3.33.1/manifests/tigera-operator.yaml"
calico_custom_resources_url: "https://raw.githubusercontent.com/projectcalico/calico/v3.33.1/manifests/custom-resources.yaml"
calico_manifest_directory: /opt/kubernetes/calico

```

The Pod CIDR in Calico's IP pool must match `kubernetes_pod_network_cidr`.

Replace version placeholders with chosen and confirmed versions. The Kubernetes APT
package revision must be checked.

``` bash
sudo apt-get update
apt-cache madison kubeadm
apt-cache madison kubelet
apt-cache madison kubectl
apt-cache madison cri-tools
```

The `cri-tools` package revision may not match or have the same Kubernetes component package revision. If so, define and pin it independently.

## 7. Pre-deployment checks

### 7.1 Confirm SSH access

``` bash
ansible all -m ping
```

For privilege escalation with a password, use `-K` when running the
playbook.

### 7.2 Confirm inventory

``` bash
ansible-inventory --graph
ansible-inventory --list
```

### 7.3 Verify OS, IP addresses, NTP and routing

On each target:

``` bash
hostnamectl
ip -br address
ip route
timedatectl
```

Confirm that each `kubernetes_node_ip` is assigned to the correct
interface.

### 7.4 Confirm required ports

From a worker, test the control-plane API:

``` bash
nc -vz 10.10.10.10 6443
```

If `nc` is not installed, install the appropriate netcat package or use
another TCP connectivity test.

### 7.5 Ansible Vault

Create a Vault file:

``` bash
ansible-vault create group_vars/all/vault.yml
```

Add the Keepalived secret:

``` yaml
---
vault_keepalived_auth_pass: "ChangeMe"
```

Replace the example with a unique secret that meets Keepalived's
authentication constraints. Keepalived's simple `PASS` authentication
uses only the first eight characters; it is not a substitute for network
security.

Do not store bootstrap tokens, certificate keys, kubeconfigs or private
keys in inventory or source control. The playbook should generate
temporary join credentials at deployment time and suppress them from
logs.

## 8. Run the Ansible deployment

Run all commands from the repository root.

### Step 1: Validate syntax

``` bash
ansible-playbook site.yml --syntax-check
```

Resolve all syntax errors before proceeding.

### Step 2: Review the target hosts

``` bash
ansible-playbook site.yml --list-hosts
```

### Step 3: Run a preliminary check

``` bash
ansible-playbook site.yml --check --diff --ask-vault-pass
```

Note: Check mode cannot fully simulate kubeadm initialization, token
generation, CNI installation or Kubernetes API operations. Treat it as a
configuration review, not proof that deployment will succeed.

### Step 4: Deploy the control plane and workers

``` bash
ansible-playbook site.yml --ask-vault-pass -K
```

For SSH authentication password add small `-k` flag:

``` bash
ansible-playbook site.yml -k --ask-vault-pass -K
```


## 9. Deployment sequence and what the playbook should do

The expected sequence is:

1.  Validate the target operating system and connectivity.
2.  Install containerd.
3.  Load `overlay` and `br_netfilter`.
4.  Configure bridge netfilter and IP forwarding sysctl settings.
5.  Disable swap persistently and immediately.
6.  Configure the Kubernetes `apt` repository and signing key.
7.  Install and hold the selected Kubernetes packages.
8.  Initialize the control plane with the selected Pod CIDR and
    Kubernetes version.
9.  Configure the administrator kubeconfig.
10. Install the Tigera operator and Calico custom resources.
11. Generate a short-lived kubeadm join command on the control plane and
    join worker nodes.
12. Wait for nodes and the test workload to become ready.

The playbook should be safe to re-run for normal configuration
convergence. A failed, partially completed `kubeadm init` or
`kubeadm join` needs investigation before reset or retry; the presence
of a kubeconfig file alone is not a complete recovery strategy.

## 10. Verify the deployment

Run these commands on the control-plane node using the administrator
kubeconfig.

### 10.1 Verify nodes

``` bash
kubectl get nodes -o wide
```

All expected nodes should eventually show `Ready`.

### 10.2 Verify system Pods

``` bash
kubectl get pods -A -o wide
```

CoreDNS, kube-proxy, control-plane static Pods and Calico components
should become healthy. Some Pods may briefly show `Pending` or
`ContainerCreating` while networking initializes.

### 10.3 Verify Calico

``` bash
kubectl get pods -n calico-system -o wide
kubectl get installations.operator.tigera.io
```

### 10.4 Verify containerd

On each node:

``` bash
systemctl is-active containerd
grep -n "SystemdCgroup" /etc/containerd/config.toml
```

The active runtime should use the systemd cgroup driver.

### 10.5 Verify kubelet

``` bash
systemctl status kubelet
journalctl -u kubelet -n 100 --no-pager
```

## 11. Troubleshooting

### Node remains `NotReady`

``` bash
kubectl describe node <node-name>
kubectl get pods -n calico-system -o wide
```

On the affected node:

``` bash
systemctl status kubelet
journalctl -u kubelet -f
systemctl status containerd
crictl info
```

Check node-to-node routing, Pod CIDR consistency, CNI logs, MTU and
firewall rules.

### Worker cannot join

On the worker:

``` bash
nc -vz <control-plane-ip> 6443
journalctl -u kubelet -n 100 --no-pager
```

On the control plane, generate a fresh join command:

``` bash
sudo kubeadm token create --print-join-command
```

Treat the output as a secret. Do not paste it into source control,
tickets or shared logs.

### Containerd problems

``` bash
systemctl status containerd
journalctl -u containerd -n 100 --no-pager
containerd config dump
```

Confirm that the CRI plugin is enabled and that the kubelet CRI socket
points to the correct containerd socket.

### Calico Pods are not healthy

``` bash
kubectl describe pods -n calico-system
kubectl logs -n calico-system <calico-pod-name>
```

Check that the Calico IP pool matches the kubeadm Pod CIDR and that the
selected encapsulation ports are allowed.

## 12. Security and operational guidance

-   Do not expose the Kubernetes API publicly without appropriate
    network controls and authentication.
-   Protect `/etc/kubernetes/admin.conf`; it grants cluster-admin
    access.
-   Store secrets in Ansible Vault or an approved secrets manager.
-   Do not commit kubeconfig files, bootstrap tokens or private keys to
    Git.
-   Keep Kubernetes packages pinned deliberately and plan controlled
    upgrades.
-   Back up etcd regularly and test restoration.
-   Monitor certificates, disk space, API availability and node health.
-   Use dedicated worker nodes for production workloads where practical.
-   Use Pod replicas, disruption budgets and appropriate storage
    protection for application availability.

## 13. Official references

-   Kubernetes kubeadm installation:
    https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/
-   Kubernetes cluster creation with kubeadm:
    https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/create-cluster-kubeadm/
-   Kubernetes release: https://kubernetes.io/releases/
-   containerd documentation: https://containerd.io/docs/
-   Calico Kubernetes installation:
    https://docs.tigera.io/calico/latest/getting-started/kubernetes/
-   Ansible documentation: https://docs.ansible.com/ansible/latest/

------------------------------------------------------------------------
