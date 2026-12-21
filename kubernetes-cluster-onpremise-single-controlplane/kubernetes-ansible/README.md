**Kubernetes Cluster Deployment Using kubeadm, containerd and Calico**

This implementation automates the installation and configuration of a Kubernetes control-plane single node and worker multiple node using Ansible.

It follows seven installation steps: calico, containerd, packages, prerequisites, control plane node, worker node and verification with additional improvements for idempotency, configuration management, error handling, and security.

Install the automation modules designed to manage standard Unix and Linux (POSIX-compliant) system configurations with the command below.

`ansible-galaxy collection install ansible.posix`

