# Kubernetes Highly Available Multi-Control-Plane Deployment Guide

## 1. Purpose and scope

This document describes how to deploy a highly available Kubernetes
cluster using Ansible and `kubeadm`.

The reference architecture includes:

-   Three Kubernetes control-plane nodes.
-   Three stacked etcd members (one local etcd member per control-plane
    node).
-   Two dedicated HAProxy load-balancer nodes.
-   Keepalived to provide a floating virtual IP (VIP).
-   One or more worker nodes.
-   `containerd` as the container runtime.
-   Calico as the Container Network Interface (CNI).
-   Ansible automation for node preparation, cluster initialization,
    control-plane joining, worker joining and verification.

The specific Debian-family Linux distributions used is Ubuntu. The playbook implementation use `apt`, `systemd`, and Debian package management.

This is a **stacked-etcd topology**. Three control-plane/etcd members provide quorum tolerance for one member failure, provided the remaining two members can
communicate.

## 2. Target architecture

``` text
                 Administrators / Kubernetes clients
                               |
                               v
                k8s-api.vip-domain-name.internal:6443
                               |
                         VIP 10.10.10.100
                               |
                  +------------+------------+
                  |                         |
           +-------------+           +-------------+
           | k8s-lb-01   |           | k8s-lb-02   |
           | HAProxy     |           | HAProxy     |
           | Keepalived  |           | Keepalived  |
           | Active      |           | Standby     |
           +------+------+           +------+------+
                  |                         |
                  +------------+------------+
                               |
                    TCP load balancing :6443
                               |
            +------------------+------------------+
            |                  |                  |
      +-----+------+     +-----+------+     +-----+------+
      | master-01  |     | master-02  |     | master-03  |
      | API server |     | API server |     | API server |
      | scheduler  |     | scheduler  |     | scheduler  |
      | controller |     | controller |     | controller |
      | etcd       |     | etcd       |     | etcd       |
      +-----+------+     +-----+------+     +-----+------+
            |                  |                  |
            +------------------+------------------+
                               |
                           Calico CNI
                               |
                 +-------------+-------------+
                 |             |             |
             Worker 01     Worker 02     Worker 03
```

The load balancer VIP is the stable Kubernetes API endpoint. All kubeadm
joins and administrator clients must use that endpoint rather than an
individual control-plane IP.

## 3. Infrastructure requirements

### 3.1 Suggested starting specification

The following is an initial planning baseline. Final sizing depends on
workload scale, API object churn, etcd write rate, Pod density, storage
and monitoring components.

``` text
  --------------------------------------------------------------------------------
  Component                  Quantity Suggested vCPU  Suggested RAM Suggested disk
  -------------------- -------------- -------------- -------------- --------------
  HAProxy/Keepalived                2              2        2--4 GB          20 GB

  Control plane +                   3              4       8--16 GB     100 GB SSD
  stacked etcd                                                      

  Worker                    3 or more              8          16 GB     150 GB SSD
  --------------------------------------------------------------------------------
```
Use low-latency, reliable storage for etcd. Avoid placing all VMs on one
physical hypervisor or one storage failure domain.

### 3.2 VMware placement

For a VMware deployment:

-   Place each control-plane VM on a different ESXi host where possible.
-   Place the two load-balancer VMs on separate ESXi hosts.
-   Configure VM anti-affinity rules for control-plane nodes and load
    balancers.
-   Use stable port groups and VLANs for node, API and workload traffic.
-   Ensure the virtual switch and port-group security settings permit
    the VIP to move between load-balancer VMs.
-   Ensure VRRP traffic is permitted between the load balancers. Specifically, unicast VRRP.
-   Use independent backup storage for etcd snapshots.
-   Synchronize time on all nodes.

If all VMs are placed on one physical ESXi host, the design does not
protect against that host's failure.

### 3.3 IP addressing Plan

Addresses from the nodes. You can replace the addresses below with a prefer address and choosen subnet mask.

``` text
  Host                                Role                    Example address
  -------------------------------     ----------------------- -----------------
  `k8s-lb-01`                         Active load balancer    `10.10.10.11`
  `k8s-lb-02`                         Standby load balancer   `10.10.10.12`
  `k8s-api.vip-domain-name.internal`  API VIP                 `10.10.10.100`
  `k8s-master-01`                     Control plane + etcd    `10.10.10.21`
  `k8s-master-02`                     Control plane + etcd    `10.10.10.22`
  `k8s-master-03`                     Control plane + etcd    `10.10.10.23`
  `k8s-worker-01`                     Worker                  `10.10.10.31`
  `k8s-worker-02`                     Worker                  `10.10.10.32`
  `k8s-worker-03`                     Worker                  `10.10.10.33`
```

The VIP must be unused, reserved outside the DHCP pool, and valid on the
load-balancer interface subnet.

### 3.4 DNS

Create an internal DNS A record:

``` text

  Name                         Type   Value
  ----------------------------------- ------ ----------------
  `k8s-api.vip-domain-name.internal`   A      `10.10.10.100`
```

Verify resolution from all Kubernetes nodes and the Ansible controller:

``` bash
getent hosts k8s-api.vip-domain-name.internal
```

The DNS name must resolve to the VIP, not to one of the control-plane
node addresses.

## 4. Network and firewall requirements

The table below covers common ports for this architecture. Calico
requirements depend on its configured routing, encapsulation and
encryption modes. Enable only the ports and protocols required by the
selected configuration.

``` text
  -----------------------------------------------------------------------
  Source            Destination       Protocol/port     Purpose
  ----------------- ----------------- ----------------- -----------------
  Admin workstation Load              TCP 22            SSH
                    balancers/nodes                     administration

  Kubernetes        VIP               TCP 6443          Kubernetes API
  clients/nodes                                         

  Load balancers    All control       TCP 6443          HAProxy API
                    planes                              backend

  Control planes    Control planes    TCP 2379          etcd client
                                                        communication

  Control planes    Control planes    TCP 2380          etcd peer
                                                        communication

  Control plane     Workers           TCP 10250         Kubelet API

  Workers           VIP               TCP 6443          Kubernetes API

  Load balancer 01  Load balancer 02  IP protocol 112   VRRP

  Nodes             Nodes             UDP 4789          Calico VXLAN, if
                                                        enabled

  Nodes             Nodes             TCP 179           Calico BGP, if
                                                        enabled

  Nodes             Nodes             IP protocol 4     Calico IP-in-IP,
                                                        if enabled

  Nodes             DNS resolvers     UDP/TCP 53        DNS

  Nodes             NTP servers       UDP 123           Time
                                                        synchronization
  -----------------------------------------------------------------------
```

Additional requirements:

-   Do not expose the Kubernetes API or etcd to untrusted networks.
-   Permit Pod-to-Pod traffic according to the selected Calico
    configuration.
-   Permit access to approved container registries.
-   Ensure all control planes can reach each other on etcd peer port
    2380.
-   Restrict etcd ports 2379 and 2380 to the control-plane nodes only.
-   Do not expose etcd to worker nodes, load balancers or public
    networks.
-   Ensure the VIP can move at Layer 2 or through the network design
    used for Keepalived.
-   Confirm that network firewalls do not block health checks or return
    traffic.

## 5. Ansible controller requirements

The Ansible controller requires:

-   Ansible Core compatible with the project's modules and collections.
-   Python 3.
-   SSH access to every load balancer and Kubernetes node.
-   Sudo privileges on target nodes.
-   `community.general` if the preparation role uses
    `community.general.modprobe`.
-   `ansible.posix` if the configured callback or roles use it.

Install the collections:

``` bash
ansible-galaxy collection install community.general
ansible-galaxy collection install ansible.posix
```

Check versions:

``` bash
ansible --version
ansible-galaxy collection list
```

## 6. Repository structure

The HA deployment repository should have a structure similar to:

``` text
kubernetes-ansible/
├── ansible.cfg
├── inventory/
│   └── hosts.yml
├── group_vars/
│   ├── kubernetes.yml
│   └── all/
│       └── vault.yml (.gitignore)
├── site.yml
└── roles/
    ├── load_balancer/
    │   ├── tasks/main.yml
    │   ├── handlers/main.yml
    │   └── templates/
    │       ├── haproxy.cfg.j2
    │       └── keepalived.conf.j2
    ├── kubernetes_node_prepare/
    │   ├── tasks/main.yml
    │   └── handlers/main.yml
    ├── control_plane_init/
    │   └── tasks/main.yml
    ├── control_plane_join/
    │   └── tasks/main.yml
    ├── worker_join/
    │   └── tasks/main.yml
    ├── calico/
    │   └── tasks/main.yml
    └── kubernetes_verification/
    │   └── tasks/main.yml
    └── etcd_backup/
        ├── tasks/
        │   └── main.yml
        └── templates/
            └── etcd-backup.sh.j2
```

The actual files and role names in the repository must match the
playbook.

## 7. Configure Ansible

### 7.1 `ansible.cfg`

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

For production, enable SSH host-key checking and manage known hosts
securely rather than disabling host-key verification.

### 7.2 Inventory: `inventory/hosts.yml`

``` yaml
---
all:
  children:

    kubernetes_load_balancers:
      hosts:
        k8s-lb-01:
          ansible_host: 10.10.10.11
          ansible_user: ubuntu
          keepalived_state: MASTER
          keepalived_priority: 150
          keepalived_unicast_src_ip: 10.10.10.11
          keepalived_unicast_peers:
            - 10.10.10.12

        k8s-lb-02:
          ansible_host: 10.10.10.12
          ansible_user: ubuntu
          keepalived_state: BACKUP
          keepalived_priority: 100
          keepalived_unicast_src_ip: 10.10.10.12
          keepalived_unicast_peers:
            - 10.10.10.11

    kubernetes_control_plane:
      hosts:
        k8s-master-01:
          ansible_host: 10.10.10.21
          ansible_user: ubuntu
          kubernetes_node_ip: 10.10.10.21

        k8s-master-02:
          ansible_host: 10.10.10.22
          ansible_user: ubuntu
          kubernetes_node_ip: 10.10.10.22

        k8s-master-03:
          ansible_host: 10.10.10.23
          ansible_user: ubuntu
          kubernetes_node_ip: 10.10.10.23

    kubernetes_workers:
      hosts:
        k8s-worker-01:
          ansible_host: 10.10.10.31
          ansible_user: ubuntu
          kubernetes_node_ip: 10.10.10.31

        k8s-worker-02:
          ansible_host: 10.10.10.32
          ansible_user: ubuntu
          kubernetes_node_ip: 10.10.10.32

        k8s-worker-03:
          ansible_host: 10.10.10.33
          ansible_user: ubuntu
          kubernetes_node_ip: 10.10.10.33

  vars:
    ansible_python_interpreter: /usr/bin/python3
```

The first control-plane host in the inventory is the bootstrap node.
Preserve this ordering or explicitly configure a bootstrap host variable
and use it consistently in the playbook.

Use stable, unique hostnames and addresses. The `kubernetes_node_ip`
variable should be the node's routable address used for Kubernetes node
communication.

### 7.3 Global variables: `group_vars/kubernetes.yml`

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

kubernetes_control_plane_group: kubernetes_control_plane
kubernetes_worker_group: kubernetes_workers
kubernetes_load_balancer_group: kubernetes_load_balancers

kubernetes_expected_control_planes: 3

kubernetes_control_plane_endpoint: k8s-api.vip-domain-name.internal
kubernetes_control_plane_vip: 10.10.10.100
kubernetes_api_port: 6443

kubernetes_kernel_modules:
  - overlay
  - br_netfilter

kubernetes_pod_network_cidr: 192.168.0.0/16
kubernetes_service_network_cidr: 10.96.0.0/12

kubernetes_admin_user: ubuntu
kubernetes_admin_group: ubuntu
kubernetes_admin_home: /home/ubuntu

keepalived_interface: ens192
keepalived_vrid: 51
keepalived_advert_interval: 1

keepalived_auth_pass: "{{ vault_keepalived_auth_pass }}"

haproxy_frontend_port: 6443
haproxy_backend_port: 6443
haproxy_health_check_interval: 3s
haproxy_fall_count: 3
haproxy_rise_count: 2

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

### 7.4 Ansible Vault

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

## 8. Pre-deployment checks

Confirm that there are exactly three control-plane hosts, two load
balancers and the expected worker hosts.

### 8.2 Confirm SSH access

``` bash
ansible all -m ping
```

For privilege escalation with a password, use `-K` when running the
playbook.

### 8.1 Confirm inventory

``` bash
ansible-inventory --graph
ansible-inventory --list
```

### 8.3 Verify OS, IP addresses, NTP and routing

On every target:

``` bash
hostnamectl
ip -br address
ip route
timedatectl
```

Confirm that each `kubernetes_node_ip` is assigned to the correct
interface.

### 8.4 Verify DNS and VIP subnet

From the controller and all Kubernetes nodes:

``` bash
getent hosts k8s-api.vip-domain-name.internal
```

The result must be the VIP `10.10.10.100`.

Confirm that the VIP is not already assigned:

``` bash
ip address
```

### 8.5 Verify API load-balancer path

Before Kubernetes is installed, the HAProxy TCP listener can be active
while its backends are unavailable. A TCP connection to the VIP alone
does not prove the API is ready.

After HAProxy is configured, verify the listener and configuration:

``` bash
sudo haproxy -c -f /etc/haproxy/haproxy.cfg
sudo systemctl status haproxy
sudo systemctl status keepalived
```

After the first control plane is initialized, verify that HAProxy can
reach its API server backend.

### 8.6 Verify node-to-node connectivity

Confirm that all three control-plane nodes can communicate over TCP 2379
and 2380. Confirm that load balancers can reach every control-plane node
on TCP 6443.

## 9. Run the Ansible deployment

Run all commands from the repository root.

### Step 1: Validate syntax

``` bash
ansible-playbook site.yml --syntax-check
```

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

### Step 4: Deploy the HA cluster

``` bash
ansible-playbook site.yml --ask-vault-pass -K
```

For SSH authentication password add small `-k` flag:

``` bash
ansible-playbook site.yml -k --ask-vault-pass -K
```

### Step 6: Run targeted plays only when appropriate

For example, to configure load balancers:

``` bash
ansible-playbook site.yml \
  --limit kubernetes_load_balancers \
  --ask-vault-pass -K
```

Use targeted execution only when the dependent infrastructure and
preceding deployment stages are already complete.

## 10. Deployment sequence and what the playbook should do

The order is important. Do not join additional control-plane nodes
before the first control plane is initialized and the CNI is installed.

The expected sequence is:

1.  Install and configure HAProxy and Keepalived on both load-balancer
    nodes.
2.  Prepare all control-plane and worker nodes.
3.  Configure containerd and the systemd cgroup driver.
4.  Configure kernel modules, sysctl parameters and swap.
5.  Install compatible Kubernetes packages.
6.  Initialize the first control-plane node using the VIP/DNS endpoint.
7.  Configure the administrator kubeconfig.
8.  Install Calico and wait for it to become operational.
9.  Refresh the uploaded control-plane certificates as required.
10. Join the second control-plane node.
11. Verify the second control-plane node and etcd member.
12. Join the third control-plane node.
13. Verify the third control-plane node and etcd member.
14. Generate a short-lived worker join command and join workers.
15. Verify all nodes, etcd members, API endpoint and CNI.

The additional control-plane joins must be sequential. Do not join both
additional control-plane nodes concurrently.

## 11. How the HA deployment works

### 11.1 HAProxy

HAProxy listens on TCP 6443 on both load-balancer nodes and forwards
traffic to the three control-plane API server backends.

The backend should use TCP health checks and stop selecting unavailable
API server endpoints.

Validate the configuration:

``` bash
sudo haproxy -c -f /etc/haproxy/haproxy.cfg
```

### 11.2 Keepalived

Keepalived manages the VIP. One load balancer owns the VIP while the
other remains standby.

The configuration tracks:

-   Use the correct interface and VIP subnet prefix.
-   Use unique VRRP IDs that do not conflict on the network.
-   Use unicast peers where multicast VRRP is not available.
-   Track HAProxy listener/backend health, not just the existence of the
    HAProxy process.
-   Permit VRRP traffic between the two load balancers.
-   Be tested for failover and recovery.

A process-only check such as `pgrep haproxy` does not prove the HAProxy
listener or API backends are healthy. Implement a robust health-check
script for production.

### 11.3 Stacked etcd

Each control-plane node runs an etcd member. The three members form a
quorum-based cluster.

-   Three healthy members: normal operation.
-   One member unavailable: two members remain and quorum is retained.
-   Two members unavailable: quorum is lost and etcd cannot accept
    normal writes.

Keep etcd peer communication private and low latency. Back up etcd to
independent storage.

### 11.4 Control-plane certificates

The first control plane initializes the cluster and uploads certificates
for additional control-plane nodes using kubeadm's certificate-upload
mechanism.

The uploaded certificate Secret and certificate key are time-limited
(approximately two hours). If the join process is delayed, refresh the
uploaded certificates and ensure the same valid certificate key is used
for the joining control-plane node.

Do not print certificate keys or join tokens in Ansible logs.

## 12. Verify the HA cluster

Run the following from the first control-plane node or an administrator
workstation configured with a valid kubeconfig.

### 12.1 Verify nodes

``` bash
kubectl get nodes -o wide
```

All three control-plane nodes and all expected workers should eventually
be `Ready`.

### 12.2 Verify control-plane Pods

``` bash
kubectl get pods -n kube-system -o wide
```

Check that the API server, scheduler, controller manager, kube-proxy and
etcd Pods are healthy on their respective nodes.

### 12.3 Verify etcd members and health

On a control-plane node, use the etcd client certificates:

``` bash
export ETCDCTL_API=3

etcdctl \
  --endpoints=https://10.10.10.21:2379,https://10.10.10.22:2379,https://10.10.10.23:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/healthcheck-client.crt \
  --key=/etc/kubernetes/pki/etcd/healthcheck-client.key \
  endpoint health
```

All three endpoints should report healthy.

Inspect member status:

``` bash
etcdctl \
  --endpoints=https://10.10.10.21:2379,https://10.10.10.22:2379,https://10.10.10.23:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/healthcheck-client.crt \
  --key=/etc/kubernetes/pki/etcd/healthcheck-client.key \
  endpoint status --write-out=table
```

### 12.4 Verify HAProxy and Keepalived

On both load balancers:

``` bash
sudo systemctl status haproxy
sudo systemctl status keepalived
sudo ss -lntp | grep 6443
ip address show <load-balancer-interface>
```

Only one load balancer should own the VIP at a time.

### 12.5 Verify the Kubernetes API through the VIP

``` bash
kubectl --server=https://k8s-api.vip-domain-name.internal:6443 get nodes
```

The API endpoint must be included in the API server certificate SANs so
that TLS hostname verification succeeds.

### 12.6 Verify Calico

``` bash
kubectl get pods -n calico-system -o wide
kubectl get installations.operator.tigera.io
```

Confirm that the Calico node DaemonSet is running on every applicable
node.

## 13. HA failover testing

Perform controlled failover tests during an approved maintenance window.
Ensure etcd snapshots and recovery procedures are available before
testing.

### 13.1 Load-balancer failover

1.  Identify which load balancer currently owns the VIP.
2.  Confirm that both HAProxy services are healthy.
3.  Stop HAProxy on the active load balancer:

``` bash
sudo systemctl stop haproxy
```

4.  Check the VIP on both nodes:

``` bash
ip address show <load-balancer-interface>
```

5.  Confirm that the standby node acquires the VIP.
6.  Test the API endpoint:

``` bash
kubectl --server=https://k8s-api.vip-domain-name.internal:6443 get nodes
```

7.  Restore HAProxy:

``` bash
sudo systemctl start haproxy
```

Verify the expected failback behaviour. Depending on Keepalived priority
and preemption configuration, the VIP may return to the preferred node.

### 13.2 Control-plane failure

During a maintenance window, stop or shut down one control-plane node.

Verify:

``` bash
kubectl get nodes
kubectl get pods -n kube-system -o wide
```

The API should remain accessible through the VIP if the load balancers
and remaining control-plane nodes are healthy. The remaining two etcd
members should retain quorum.

Restore the failed node and verify that it rejoins and becomes healthy
before testing another failure.

### 13.3 etcd quorum

With one etcd member unavailable, verify that the remaining two members
are healthy. Never intentionally stop a second etcd member while one is
already unavailable.

## 14. Backup and disaster recovery

A highly available cluster is not a substitute for backups.

At minimum:

-   Schedule etcd snapshots.
-   Copy snapshots to independent storage.
-   Encrypt snapshots at rest and in transit.
-   Define retention and off-site replication.
-   Back up relevant PKI material and cluster configuration securely.
-   Document restoration procedures.
-   Test restoration in an isolated environment.

How to take etcd snapshot:

``` bash
ETCDCTL_API=3 etcdctl snapshot save \
  /backup/etcd-snapshot.db \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/healthcheck-client.crt \
  --key=/etc/kubernetes/pki/etcd/healthcheck-client.key
```

Do not store the only snapshot on the control-plane VM or the same
storage system whose failure the backup is intended to protect against.

## 15. Troubleshooting

### 15.1 VIP is not moving

On both load balancers:

``` bash
systemctl status keepalived
journalctl -u keepalived -n 100 --no-pager
ip address show <interface>
```

Check:

-   VRRP protocol 112 is allowed between peers.
-   Both nodes use the same VRID and authentication configuration.
-   Unicast peer and source IPs are correct.
-   The VIP subnet prefix is correct.
-   VMware port-group security permits the VIP to move.
-   Keepalived's health-check script is executable and functioning.

### 15.2 HAProxy cannot reach API servers

``` bash
sudo haproxy -c -f /etc/haproxy/haproxy.cfg
systemctl status haproxy
journalctl -u haproxy -n 100 --no-pager
nc -vz 10.10.10.21 6443
nc -vz 10.10.10.22 6443
nc -vz 10.10.10.23 6443
```

Check routing, firewall rules and API server health.

### 15.3 Additional control-plane node cannot join

Check:

-   The VIP resolves correctly.
-   The API endpoint is reachable.
-   The API certificate includes the endpoint DNS name and VIP.
-   The certificate upload Secret has not expired.
-   The certificate key is the one used for the refreshed upload.
-   The join token is valid.
-   etcd peer ports 2379 and 2380 are permitted between control planes.

On the joining node:

``` bash
journalctl -u kubelet -n 100 --no-pager
```

### 15.4 etcd is unhealthy

``` bash
ETCDCTL_API=3 etcdctl \
  --endpoints=https://10.10.10.21:2379,https://10.10.10.22:2379,https://10.10.10.23:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/healthcheck-client.crt \
  --key=/etc/kubernetes/pki/etcd/healthcheck-client.key \
  endpoint health
```

Check etcd logs and member connectivity. Do not remove etcd data
directories or force-recreate members as a troubleshooting shortcut.
Follow the documented etcd recovery procedure.

### 15.5 Node is `NotReady`

``` bash
kubectl describe node <node-name>
kubectl get pods -n calico-system -o wide
```

On the affected node:

``` bash
systemctl status kubelet
systemctl status containerd
journalctl -u kubelet -n 100 --no-pager
crictl info
```

Check Pod CIDR consistency, CNI configuration, routing, MTU and firewall
rules.

## 16. Operational and security recommendations

-   Restrict the API VIP to trusted networks and authenticated clients.
-   Restrict etcd access to control-plane nodes.
-   Keep load balancers on a protected network.
-   Store Ansible secrets in Vault or an approved secrets manager.
-   Protect kubeconfigs and Kubernetes PKI files.
-   Monitor etcd latency, disk latency, leader changes and database
    size.
-   Monitor API availability and load-balancer backend health.
-   Configure certificate expiry monitoring and renewal procedures.
-   Use worker replicas, Pod disruption budgets and topology spread
    constraints for application availability.
-   Use storage with its own high-availability and backup strategy.
-   Plan rolling Kubernetes upgrades and etcd backups before each
    upgrade.
-   Test control-plane, load-balancer and restore procedures regularly.

## 17. Important deployment and migration warnings

### Fresh deployment versus conversion

This guide describes a fresh HA cluster. It is not safe to apply the HA
`kubeadm init` procedure directly to an existing single-control-plane
cluster.

For an existing cluster:

1.  Take and verify an etcd snapshot.
2.  Review the existing API endpoint, certificates, kubeadm
    configuration and network topology.
3.  Plan the endpoint migration and certificate SAN changes.
4.  Follow the Kubernetes-supported procedure for converting the
    topology.
5.  Add control-plane nodes sequentially.
6.  Verify etcd membership and quorum after each change.
7.  Test the VIP and API failover before declaring the migration
    complete.

Do not run `kubeadm init` again on an already initialized control-plane
node.

### Ansible idempotency

A check for `/etc/kubernetes/admin.conf` or
`/etc/kubernetes/manifests/kube-apiserver.yaml` is a useful initial
guard, but it does not prove that a partially initialized cluster is
healthy. A failed bootstrap or join must be investigated before
resetting the node.

The control-plane join role must run sequentially. The certificate
upload must be refreshed if its time-limited Secret expires. Bootstrap
tokens and certificate keys must not appear in logs.

The HAProxy health check should validate actual backend availability. A
process-only `pgrep haproxy` check is insufficient for production
failover.

## 18. Official references

-   kubeadm HA clusters:
    https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/high-availability/
-   kubeadm HA topology:
    https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/ha-topology/
-   kubeadm certificate management:
    https://kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-certs/
-   etcd operations: https://etcd.io/docs/
-   Kubernetes releases: https://kubernetes.io/releases/
-   HAProxy documentation: https://www.haproxy.org/documentation/
-   Keepalived documentation: https://www.keepalived.org/manpage.html
-   containerd documentation: https://containerd.io/docs/
-   Calico installation:
    https://docs.tigera.io/calico/latest/getting-started/kubernetes/
-   Ansible documentation: https://docs.ansible.com/ansible/latest/

------------------------------------------------------------------------
    
