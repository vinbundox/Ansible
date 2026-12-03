# Kubernetes Infrastructure & Lifecycle Automation with Ansible

This repository contains a production-grade suite of Ansible playbooks designed to manage the entire lifecycle of Kubernetes clusters. From initial multi-master high-availability bootstrapping to granular resource deployments, network troubleshooting, cluster backups, and absolute environment decommissioning, these playbooks automate day-1 and day-2 operations end-to-end.

---

## 📌 Repository Overview & Exact Scenarios

The playbooks in this repository are categorized into four lifecycle areas. Below is the precise operational scenario and backend behavior for every file:

### 1. Cluster Provisioning & Architecture

#### `stacked-ha-k8s.yaml`
* **Exact Scenario:** When you need to provision a **production-ready, multi-master Highly Available (HA) Kubernetes cluster** from scratch using a stacked etcd topology[cite: 1].
* **Backend Behavior:** Orchestrates a robust 9-phase rollout[cite: 1]. It passes pre-flight system checks, provisions Docker and `cri-dockerd`, boots up the primary control node, and generates dynamic configurations for **HAProxy** and **Keepalived**[cite: 1]. It deploys these load balancers as static pods fronted by a Virtual IP (VIP), installs the Calico CNI plugin, untaints master nodes, and sequentially scales out additional control planes and worker nodes[cite: 1].

#### `master-worker-k8s.yaml`
* **Exact Scenario:** When you need a **lightweight, non-HA development, testing, or staging cluster** featuring a single control plane node and multiple workers[cite: 3].
* **Backend Behavior:** Bypasses the infrastructure footprint of external load balancers, Keepalived, and dedicated VIPs[cite: 1, 3]. It handles cross-distribution OS configuration (Ubuntu, Debian, RHEL, CentOS, Rocky Linux), permanently disables system swap, installs the Docker/containerd runtime via `cri-dockerd`, configures the master using its standard host IP, installs Calico, and joins your worker nodes[cite: 3].
* **Bootstrap versions:** Kubernetes packages are sourced from the `v1.37` stable channel (currently `1.37.3`); Docker packages track the latest version in Docker's stable repository; `cri-dockerd` uses release `0.4.11`. These settings affect fresh installations only—the playbook does not upgrade Docker or Kubernetes when it detects they are already installed.

### 2. Day-2 Management & Resource Deployment

#### `add-kubeconfig-local.yaml`
* **Exact Scenario:** Right after initializing a new cluster, when you want to **securely configure access from your local laptop/admin machine** without overwriting, wiping out, or disrupting your existing `~/.kube/config` profiles.
* **Backend Behavior:** Connects to the primary control plane, slurps the raw `admin.conf` via Ansible, and uses an integrated local Python script to intercept and rewrite the cluster, user, and context metadata blocks to a name you specify at a terminal prompt[cite: 10]. It merges these components into your local config, sets it as current, and runs a validation test (`kubectl get nodes`)[cite: 10]. If connectivity fails due to firewalls or routing, it automatically rolls back the entire merge to preserve file integrity[cite: 10].

#### `k8s-apps-deployments.yaml`
* **Exact Scenario:** When you have an active cluster and need to **deploy a full application stack** (e.g., a multi-tier QA environment) directly from YAML manifests residing on your local administration machine[cite: 6].
* **Backend Behavior:** Connects to the remote control plane, installs host-level dependencies (`python3-pip`, `python3-kubernetes`), creates the target application namespace, and uses local fileglob lookups to apply your local manifests in a strict, logical sequence: **Secrets ➡️ ConfigMaps ➡️ Deployments ➡️ Services ➡️ StatefulSets**[cite: 6]. It uses an intentional block-level `ignore_errors: true` toggle to ensure that a single failing manifest does not catastrophically abort the entire application rollout block[cite: 6].

### 3. Backup, Restore, & Cluster Diagnostics

#### `k8s_backup.yml`
* **Exact Scenario:** When implementing a **GitOps pipeline or routine backup schedule** to capture the exact, stateful blueprint of running workloads across custom namespaces[cite: 5].
* **Backend Behavior:** Detects available control plane cluster credentials, excludes standard platform domains (`kube-system`, `kube-public`, `kube-node-lease`), and sweeps selected API objects[cite: 5]. It checks for host installations of `yq` or `kubectl-neat` to intelligently strip out transient, auto-generated platform metadata (such as `creationTimestamp`, `uid`, `resourceVersion`, and `status` fields)[cite: 5]. It aggregates these clean YAML blueprints into a remote archive, pulls the tarball locally to your controller, extracts it into a structured directory tree, and scrubs the remote host footprint[cite: 5].

#### `k8s_restore.yml`
* **Exact Scenario:** When recovering from a **critical namespace-level failure** or replicating an isolated application workspace layout into a completely blank cluster[cite: 4, 5].
* **Backend Behavior:** Systematically reads through your extracted backup directory, builds missing namespaces on the target cluster (safely avoiding platform namespace collisions), and passes the files through an inline `yq` filter to strip any residual cluster footprints (like `volumeName`, `clusterIP`, or `status` parameters) before piping them directly into `kubectl apply`[cite: 4].

#### `diagnose-network.yaml`
* **Exact Scenario:** When nodes are dropping to a `NotReady` state, pods cannot establish cross-node communications, or you suspect **underlying network blockages/firewall constraints** in an HA setup[cite: 7].
* **Backend Behavior:** Validates listening states on all core cluster ports (such as `6443`, `10250`, `2379`, and `2380`), maps host routing tables, checks active status of host firewalls (`ufw` or `firewalld`), and runs a comprehensive mesh connectivity matrix checking `ping`, `SSH`, `kubelet`, and `etcd` peer-to-peer traffic between control elements[cite: 7]. It also prints out the active `cali-INPUT` and `cali-FORWARD` iptables rule structures to catch breaking Calico network policies[cite: 7].

#### `debug-kubelet.yaml`
* **Exact Scenario:** When a single node is showing a **persistent `NotReady` status**, or the underlying host `kubelet` service is actively crashing and failing to talk to the container layer[cite: 9].
* **Backend Behavior:** Directly targets the failing node to inspect `/etc/default/kubelet` arguments, reads active service properties, and pulls down the last 50 lines of system logs out of `journalctl`[cite: 9]. It goes deep into the host environment to check the runtime status of `cri-docker` and `containerd`, confirms whether host swap has accidentally been re-enabled, and verifies that the `br_netfilter` and `overlay` kernel modules remain successfully loaded[cite: 9].

### 4. Teardown & Decommissioning

#### `reset-cluster.yaml`
* **Exact Scenario:** When a cluster provisioning run fails mid-way, or you want to **cleanly un-join a node or reset the cluster core** back to a blank slate without deleting the docker runtime package itself[cite: 2].
* **Backend Behavior:** Safely drains and deletes the target node out of the API (if reachable), executes a forced `kubeadm reset`, terminates the `kubelet` daemon, and recursively deletes all residual directories (`/etc/kubernetes`, `/var/lib/etcd`, CNI binaries, etc.)[cite: 2]. It completely flushes all iptables/ipvs rule tables generated by `kube-proxy`/`calico`, drops virtual network adapters (`cni0`, `cali*`), and bounces the container runtime daemons to clear out zombie tasks[cite: 2].

#### `destroy-docker-k8s.yaml`
* **Exact Scenario:** When you want to **completely decommission an entire infrastructure fleet**, wipe out every trace of the environment, and return all servers to a clean, base OS state.
* **Backend Behavior:** Serves as a total infrastructure eraser[cite: 8]. It triggers a prominent terminal warning banner detailing the extent of the data loss and halts execution until you manually type the phrase `destroy`[cite: 8]. Once verified, it executes a clean cluster reset and then **purges and uninstalls all Kubernetes, Docker, containerd, HAProxy, and Keepalived application packages**[cite: 8]. It forces the destruction of all local container images, persistent volumes, host kernel overrides, network interfaces, routing configurations, and cached temp files[cite: 8].

---

## 🛠️ Infrastructure Requirements

Before running the provisioning playbooks, ensure your target hosts meet these baseline parameters:

* **Hardware Footprint:** Minimum `2 GB RAM` (or `1800 MB+` of strictly free memory available) per node[cite: 3].
* **Runtime Layer:** Configured out-of-the-box to track through Docker backed by the `cri-dockerd` engine layer[cite: 1, 3].
* **Inventory Structure:** Configure host addresses once in `inventory/hosts.yaml`, then assign host names to `k8s_control_plane` and `k8s_workers`. Use one control plane for `master-worker-k8s.yaml`; select multiple control planes for `stacked-ha-k8s.yaml`.
* **Global Variables:** Variables such as `k8s_vip`, `kube_api_bind_port`, and `haproxy_frontend_port` must be defined within your group variables or inventory file prior to deploying an HA architecture[cite: 1].

---

## 🚀 Execution Guide

### Configure the shared inventory

Edit `inventory/hosts.yaml` before running a playbook:

* Replace each documentation-only `192.0.2.x` address (including the HA VIP) with an address from your network.
* Set `ansible_user` to the SSH account used on the nodes.
* Each host and its IP is defined once under `all.hosts`; select its role by adding its host name to the relevant groups below.
* For `master-worker-k8s.yaml`, keep exactly one host in `k8s_control_plane` and put other nodes in `k8s_workers`. For `stacked-ha-k8s.yaml`, put the HA control planes in `k8s_control_plane`, configure the VIP and interface, and move those hosts out of `k8s_workers`.
* `node_exporters` contains the two standalone exporter hosts by default. Add any other host names from the inventory map to this group as needed; the total must be between 1 and 9.
* Set the `omdrc-qa` IP for the separate Argo CD onboarding target in `k8s_clusters`. The optional `argocd` group is also defined in this inventory.
* Passwords are not stored in the inventory. Use `--ask-pass` and `--ask-become-pass` when prompted. For HA deployments, store `vault_haproxy_stats_pass` in encrypted `group_vars/all/vault.yml` (`ansible-vault create group_vars/all/vault.yml`) and pass `--ask-vault-pass`.

### Central application and Argo CD settings

Edit `group_vars/all/main.yaml` to change application and GitOps settings in one place:

* `app_namespace` and `manifest_base_dir` control `k8s-apps-deployments.yaml`. The default manifest directory is `../app-manifests` relative to this Ansible project, with `secrets/`, `configmaps/`, `deployments/`, `services/`, and `statefulsets/` subdirectories.
* `argocd_gitops_repo_url`, `argocd_target_revision`, `argocd_applications_path`, `argocd_clusters_path`, and `argocd_namespace` are used to render the Argo CD applications. Replace the example Git URL with your repository URL.
* `argocd_gitops_repo_dir` and `argocd_gitops_branch` control where `argocd-onboard.yml` syncs, commits, and pushes generated cluster secrets.

Render the bootstrap Applications after configuring those values, review the output, then apply it to a cluster where Argo CD is installed:
```bash
ansible-playbook argocd-render-root-app.yml
kubectl apply -f output/root-app.yaml
```
The generated `output/` directory is git-ignored because cluster registration manifests contain bearer tokens.

### 1. Bootstrapping a New HA Cluster
To run the full end-to-end multi-phase deployment for a High Availability cluster:
```bash
ansible-playbook -i inventory/hosts.yaml stacked-ha-k8s.yaml --ask-vault-pass
```
For a single-control-plane cluster:
```bash
ansible-playbook -i inventory/hosts.yaml master-worker-k8s.yaml
```


### 2. Micro-Targeting Deployment Stages (Tags)

The provisioning architecture features built-in tag targets, allowing you to run specific steps without executing the full playbook:

# Run only pre-flight environment validations
ansible-playbook -i inventory/hosts.yaml stacked-ha-k8s.yaml --tags "validation" --ask-vault-pass

# Target only the installation/verification of the container runtime (Docker/cri-dockerd)
ansible-playbook -i inventory/hosts.yaml stacked-ha-k8s.yaml --tags "docker" --ask-vault-pass

# Deploy only Keepalived & HAProxy static control plane load balancers
ansible-playbook -i inventory/hosts.yaml stacked-ha-k8s.yaml --tags "ha" --ask-vault-pass

# Scale out and join only the designated worker nodes to the active cluster
ansible-playbook -i inventory/hosts.yaml stacked-ha-k8s.yaml --tags "join-workers" --ask-vault-pass

3. Merging Remote Contexts Locally
To securely capture cluster credentials and map them locally:

ansible-playbook -i inventory/hosts.yaml add-kubeconfig-local.yaml

Note: You will be prompted directly in your terminal to provide an alphanumeric name for your cluster to keep your context configurations isolated[cite: 10].

4. Executing Smart Workload Backups
  To query your active namespaces, scrub off runtime metadata parameters, and sync a structured GitOps backup tree locally[cite: 5]:
    ``` ansible-playbook -i inventory/hosts.yaml k8s_backup.yml```
    Tip: The resulting archive directory matches the naming convention: ../k8s-backups/<ansible_host>-<date>[cite: 5].

5. Running Full Disaster Recovery Restores
    To apply a controller-local backup to a freshly provisioned cluster, set `backup_dir` to the extracted `k8s-backup` folder and target the destination control plane:
      ```bash
      ansible-playbook -i inventory/hosts.yaml k8s_restore.yml \
        --limit master-app02 \
        -e "backup_dir=$PWD/../k8s-backups/<backup-name>/k8s-backup"
      ```
    The destination cluster must already be initialized and reachable, and `yq` must be installed on its control-plane host. This restores the Kubernetes resource manifests captured by `k8s_backup.yml`; it does not back up persistent volume contents or Secret manifests.

6. Node Diagnostics, Reset, and Full Destruction
   Diagnose kubelet and runtime state across control-plane and worker nodes:
   ```bash
   ansible-playbook -i inventory/hosts.yaml debug-kubelet.yaml --limit master-app01
   ```

   Reset Kubernetes state on one selected node at a time; drain workloads before resetting a live cluster node:
   ```bash
   ansible-playbook -i inventory/hosts.yaml reset-cluster.yaml --limit master-app02
   ```
   This stops kubelet and removes node-local Kubernetes/CNI state. It preserves Docker/containerd, firewall rules, CNI binaries, and user kubeconfig files. `kubeadm reset` does not delete the old Node object from the API; remove it from a reachable cluster with `kubectl delete node <node-name>` if needed.

   To completely decommission all control-plane and worker nodes, inspect the inventory first and provide the required explicit confirmation:
   ```bash
   ansible-playbook -i inventory/hosts.yaml destroy-docker-k8s.yaml \
     -e "destroy_confirmation=DESTROY-CLUSTER-AND-DATA"
   ```
   This removes Kubernetes, Docker/containerd, and Docker images, containers, and volumes from the selected cluster nodes, one host at a time. It does not flush host firewall rules, remove user kubeconfig files, or re-enable swap automatically. Back up any data you need before running it.

7. Installing Prometheus Node Exporter
   Configure up to 9 targets in the `node_exporters` group in `inventory/hosts.yaml`, then run:
   ```bash
   ansible-playbook -i inventory/hosts.yaml node-exporter.yaml --ask-pass --ask-become-pass
   ```
   The playbook installs one host at a time and supports Linux distributions that use systemd and have a matching upstream Node Exporter architecture build. The Ansible controller downloads and verifies the release archive, then copies it to each target; target hosts do not need direct GitHub access. Windows and macOS require platform-specific exporters and are not covered by this playbook.