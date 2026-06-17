<<<<<<< HEAD
# README #

This README would normally document whatever steps are necessary to get your application up and running.

### What is this repository for? ###

* Quick summary
* Version
* [Learn Markdown](https://bitbucket.org/tutorials/markdowndemo)

### How do I get set up? ###

* Summary of set up
* Configuration
* Dependencies
* Database configuration
* How to run tests
* Deployment instructions

### Contribution guidelines ###

* Writing tests
* Code review
* Other guidelines

### Who do I talk to? ###

* Repo owner or admin
* Other community or team contact
=======
# ansible
Repository that will entail different ansible Playbooks to perform different functions

# GitOps Kubernetes Backup
Overview
This Ansible playbook performs a full Kubernetes cluster backup by:
Extracting Kubernetes resources (namespaced + cluster-wide)
Cleaning YAML output (optional yq / kubectl-neat)
Packaging backups into a compressed TAR archive
Transferring the backup to the Ansible controller (local machine)
Extracting and organizing files locally
Cleaning temporary files on the remote node
Features
 Full cluster backup (namespaced + cluster-scoped resources)
 Supports:
Deployments
StatefulSets
DaemonSets
Services
ConfigMaps
Secrets (if enabled)
Ingress
PVCs
YAML cleanup using:
yq (preferred)
kubectl-neat (fallback)
raw YAML fallback
Interactive prompt if cleanup tools are missing
20-second auto-timeout (safe default: continue)
TAR-based transfer (fast + reliable)
Local extraction on controller machine
Automatic cleanup of temporary files
 Backup Structure
Backups are stored locally as:
k8s-backups/
└── <ansible_host>-<date>/
   ├── default/
   ├── istio-system/
   ├── production/
Example:
k8s-backups/
└── 192.168.237.202-2026-04-13/

Requirements
On Kubernetes Node:
kubectl
Access to cluster (kubeconfig or admin.conf)
Optional (recommended):
yq v4+
kubectl-neat

Ansible Requirements
Ansible 2.9+
SSH access to Kubernetes control plane node
Inventory configured with:
k8s_control_plane:
 hosts:
   app01:
     ansible_host: 192.168.237.202

Inventory Example
[k8s_control_plane]
app01 ansible_host=192.168.237.202

How to Run
ansible-playbook k8s_gitops_backup.yml
>>>>>>> master
