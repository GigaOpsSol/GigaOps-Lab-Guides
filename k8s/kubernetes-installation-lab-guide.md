# Kubernetes Installation Lab Guide

**Platform:** Ubuntu 22.04 / 24.04 LTS  
**Cluster topology:** 1 Control Plane + 2 Worker Nodes  
**Components:** `kubeadm` · `containerd` · `Calico CNI`

---

## Lab objective

Install a Kubernetes cluster on three preinstalled Ubuntu nodes, join the worker nodes, validate cluster networking, and deploy a sample Nginx application.

> **Scope:** OS installation is out of scope. This guide assumes that all three Ubuntu nodes are already provisioned.

## 1. Lab architecture

| Node | Hostname | IP address | Role |
|---|---|---|---|
| Master | `k8s-master` | `192.168.82.10` | Control plane |
| Worker 1 | `k8s-worker1` | `192.168.82.11` | Worker |
| Worker 2 | `k8s-worker2` | `192.168.82.12` | Worker |

Calico provides Pod networking. `containerd` is the container runtime, `kubeadm` bootstraps the cluster, and `kubectl` administers it.

**Assumptions**

- Ubuntu 22.04 or 24.04 LTS.
- Unique hostnames and stable IP addresses.
- Node-to-node connectivity, SSH, `sudo` access, and internet access.
- Recommended lab resources: at least 2 vCPU and 4 GB RAM per node.

Replace the example IP addresses if your network differs.

## 2. Lab prerequisites

Allow the required traffic between cluster nodes. Apply firewall rules appropriate to your environment.

| Port | Protocol | Purpose |
|---|---|---|
| `6443` | TCP | Kubernetes API server |
| `2379–2380` | TCP | etcd |
| `10250` | TCP | Kubelet API |
| `10259` | TCP | kube-scheduler |
| `10257` | TCP | kube-controller-manager |
| `30000–32767` | TCP | NodePort services |
| `4789` | UDP | Calico VXLAN |

## 3. Configure hostnames

Run the appropriate command on each node.

**Master:**
```bash
sudo hostnamectl set-hostname k8s-master
```

**Worker 1:**
```bash
sudo hostnamectl set-hostname k8s-worker1
```

**Worker 2:**
```bash
sudo hostnamectl set-hostname k8s-worker2
```

## 4. Configure name resolution

On all three nodes, edit `/etc/hosts`:

```bash
sudo vi /etc/hosts
```

Add:

```text
192.168.82.10 k8s-master
192.168.82.11 k8s-worker1
192.168.82.12 k8s-worker2
```

Verify:

```bash
ping -c 3 k8s-master
ping -c 3 k8s-worker1
ping -c 3 k8s-worker2
```

## 5. Disable swap

Run on all nodes. Kubernetes kubelet requires swap to be disabled for the standard configuration used in this lab.

```bash
sudo swapoff -a
sudo sed -i '/ swap / s/^/#/' /etc/fstab
free -h
```

Confirm that the `Swap` row reports `0B`.

## 6. Configure kernel modules and networking

### 6.1 Load kernel modules

Run on all nodes:

```bash
sudo tee /etc/modules-load.d/k8s.conf <<EOF
overlay
br_netfilter
EOF

sudo modprobe overlay
sudo modprobe br_netfilter
lsmod | grep -E 'overlay|br_netfilter'
```

### 6.2 Configure networking parameters

Run on all nodes:

```bash
sudo tee /etc/sysctl.d/k8s.conf <<EOF
net.bridge.bridge-nf-call-iptables = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward = 1
EOF

sudo sysctl --system
sysctl net.ipv4.ip_forward
```

These settings enable IP forwarding and allow bridged traffic to pass through the Linux firewall.

## 7. Install containerd

Perform these steps on all nodes.

### 7.1 Install

```bash
sudo apt update
sudo apt install -y containerd
containerd --version
```

### 7.2 Generate configuration

```bash
sudo mkdir -p /etc/containerd
sudo containerd config default | sudo tee /etc/containerd/config.toml
```

### 7.3 Set the systemd cgroup driver

Set `SystemdCgroup = true` in `/etc/containerd/config.toml`:

```bash
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml
```

Verify that the CRI plugin is not disabled. If `cri` appears in the `disabled_plugins` list, remove it from that list.

### 7.4 Restart and enable

```bash
sudo systemctl restart containerd
sudo systemctl enable containerd
sudo systemctl status containerd
```

## 8. Install Kubernetes packages

This guide uses Kubernetes **v1.34** as an example. Keep all nodes on the same Kubernetes minor version. Repository versions and supported releases change over time.

Perform these steps on all nodes.

### 8.1 Install repository prerequisites

```bash
sudo apt update
sudo apt install -y apt-transport-https ca-certificates curl gpg
sudo mkdir -p -m 755 /etc/apt/keyrings
```

### 8.2 Add the version-specific repository

```bash
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.34/deb/Release.key | \
  sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg

echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.34/deb/ /' | \
  sudo tee /etc/apt/sources.list.d/kubernetes.list
```

### 8.3 Install and hold packages

```bash
sudo apt update
sudo apt install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl
sudo systemctl enable kubelet

kubeadm version
kubelet --version
kubectl version --client
```

- `kubeadm` bootstraps the cluster.
- `kubelet` manages Pods on each node.
- `kubectl` is the Kubernetes administration CLI.

## 9. Initialize the control plane

Run only on `k8s-master`.

### 9.1 Initialize

```bash
sudo kubeadm init \
  --apiserver-advertise-address=192.168.82.10 \
  --pod-network-cidr=10.244.0.0/16
```

> **IP address note:** The supplied source text listed `192.168.82.235` for `--apiserver-advertise-address`, but the architecture and worker join commands identify the master as `192.168.82.10`. This Markdown version uses `192.168.82.10` consistently. If the master's actual IP is different, update the architecture, initialization command, and join commands consistently.

This creates the control plane, certificates, etcd configuration, API server, controller manager, and scheduler. Initialization may take several minutes.

### 9.2 Configure kubectl

Run as the regular user that will administer the cluster:

```bash
mkdir -p "$HOME/.kube"
sudo cp -i /etc/kubernetes/admin.conf "$HOME/.kube/config"
sudo chown "$(id -u):$(id -g)" "$HOME/.kube/config"

kubectl get nodes
```

The master may show `NotReady` until the CNI plugin is installed.

### 9.3 Save the join command

Copy the `kubeadm join` command printed at the end of initialization. You will run it on both worker nodes.

If needed, generate a new command on the master:

```bash
sudo kubeadm token create --print-join-command
```

Use the actual token and CA hash generated by your cluster. Do not reuse placeholder values.

## 10. Install the Calico Pod network

Calico is the CNI plugin that provides Pod networking. The Pod CIDR must match the value passed to `kubeadm init`.

### 10.1 Install the operator

Run on the master:

```bash
kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.29.3/manifests/tigera-operator.yaml
```

### 10.2 Download custom resources and update the CIDR

```bash
curl -O https://raw.githubusercontent.com/projectcalico/calico/v3.29.3/manifests/custom-resources.yaml

sed -i 's/192\.168\.0\.0\/16/10.244.0.0\/16/g' custom-resources.yaml
```

Open `custom-resources.yaml` and confirm that the `cidr` field is set to `10.244.0.0/16`, matching `kubeadm init`.

### 10.3 Apply and verify

```bash
kubectl create -f custom-resources.yaml

kubectl get pods -n tigera-operator
kubectl get pods -n calico-system
kubectl get nodes
```

Wait for Calico Pods to become healthy and the master node to become `Ready`.

## 11. Join worker nodes

Use the actual join command generated in Section 9.3. The following is a format example; replace both placeholders with the real values.

### 11.1 Join worker 1

Connect to `k8s-worker1` and run:

```bash
sudo kubeadm join 192.168.82.10:6443 \
  --token <YOUR_TOKEN> \
  --discovery-token-ca-cert-hash sha256:<YOUR_HASH>
```

### 11.2 Join worker 2

Connect to `k8s-worker2` and run the same generated join command:

```bash
sudo kubeadm join 192.168.82.10:6443 \
  --token <YOUR_TOKEN> \
  --discovery-token-ca-cert-hash sha256:<YOUR_HASH>
```

### 11.3 Verify from master

```bash
kubectl get nodes
kubectl get nodes -o wide
```

**Expected result:** `k8s-master`, `k8s-worker1`, and `k8s-worker2` should all show `Ready`.

## 12. Verify Kubernetes components

Run on the master.

### 12.1 System Pods

```bash
kubectl get pods -n kube-system
kubectl get pods -n calico-system
```

Review CoreDNS, etcd, kube-apiserver, kube-controller-manager, kube-scheduler, kube-proxy, and Calico Pods.

### 12.2 Cluster information

```bash
kubectl cluster-info
```

### 12.3 Node details

```bash
kubectl describe node k8s-master
kubectl describe node k8s-worker1
kubectl describe node k8s-worker2
```

Review node capacity, allocatable resources, conditions, Pod CIDR, and container runtime version.

## 13. Deploy a sample Nginx application

Run on the master.

### 13.1 Create a Deployment

```bash
kubectl create deployment nginx --image=nginx --replicas=3 --port=80
kubectl get deployments
kubectl get pods -o wide
```

### 13.2 Expose using NodePort

```bash
kubectl expose deployment nginx --type=NodePort --port=80
kubectl get services
```

### 13.3 Access the application

Identify the assigned NodePort and browse to either worker node IP using that port:

```text
http://192.168.82.11:<NODEPORT>
http://192.168.82.12:<NODEPORT>
```

You should see the Nginx welcome page. Ensure the NodePort range is permitted by any host or network firewall.

## 14. Test node scheduling

### 14.1 Identify Pod placement

```bash
kubectl get pods -o wide
```

### 14.2 Scale the application

```bash
kubectl scale deployment nginx --replicas=6
kubectl get pods -o wide
```

Observe how Kubernetes schedules replicas on eligible nodes based on scheduling rules and available resources.

### 14.3 Drain a worker node (advanced)

```bash
kubectl drain k8s-worker1 --ignore-daemonsets
kubectl get pods -o wide
kubectl uncordon k8s-worker1
```

Draining may not evict certain Pods without additional flags or configuration. Observe how rescheduled workloads move to other eligible nodes.

## 15. Cleanup

```bash
kubectl delete deployment nginx
kubectl delete service nginx
kubectl get all
```

## 16. Install Local Path Storage Provisioner

Install the Local Path Provisioner:

```bash
kubectl apply -f https://raw.githubusercontent.com/rancher/local-path-provisioner/v0.0.31/deploy/local-path-storage.yaml
```

Set it as the default StorageClass:

```bash
kubectl patch storageclass local-path \
  -p '{"metadata":{"annotations":{"storageclass.kubernetes.io/is-default-class":"true"}}}'
```

## 17. Install MetalLB LoadBalancer

Install MetalLB:

```bash
kubectl apply -f https://raw.githubusercontent.com/metallb/metallb/v0.15.3/config/manifests/metallb-native.yaml
```

Verify MetalLB Pods:

```bash
kubectl get pods -n metallb-system
```

### 17.1 Create an IPAddressPool and L2Advertisement

Create `metallb-pool.yaml`:

```bash
vi metallb-pool.yaml
```

Add the following YAML:

```yaml
apiVersion: metallb.io/v1beta1
kind: IPAddressPool
metadata:
  name: default-addresspool
  namespace: metallb-system
spec:
  addresses:
    - 192.168.82.90-192.168.82.99
---
apiVersion: metallb.io/v1beta1
kind: L2Advertisement
metadata:
  name: l2-advertisement
  namespace: metallb-system
spec:
  ipAddressPools:
    - default-addresspool
```

Apply the configuration:

```bash
kubectl create -f metallb-pool.yaml
```

Expected output:

```text
ipaddresspool.metallb.io/default-addresspool created
l2advertisement.metallb.io/l2-advertisement created
```

> **Network requirement:** The MetalLB address range (`192.168.82.90–192.168.82.99`) must be reserved for this purpose, belong to the same Layer 2 network as the nodes, and not be assigned to other devices. This L2Advertisement configuration is intended for a Layer 2 network where MetalLB can advertise addresses.

---

## Lab completion checklist

- [ ] All three Ubuntu nodes have unique hostnames and stable IP addresses.
- [ ] Hostname resolution works between all nodes.
- [ ] Swap is disabled on all nodes.
- [ ] Required kernel modules and sysctl settings are configured.
- [ ] `containerd`, `kubelet`, `kubeadm`, and `kubectl` are installed.
- [ ] The control plane initialized successfully.
- [ ] Calico Pods are healthy.
- [ ] Both worker nodes joined and show `Ready`.
- [ ] The Nginx application is accessible through NodePort.
- [ ] Local Path Provisioner is installed and configured as the default StorageClass.
- [ ] MetalLB is installed and its address pool and L2 advertisement are configured.
