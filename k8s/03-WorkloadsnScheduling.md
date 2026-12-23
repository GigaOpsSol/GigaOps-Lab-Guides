# 03 – Workloads and Scheduling

## Lab Scenario

# KubeWorks Technologies Pvt. Ltd. – Architectural Diagram

The KubeWorks Kubernetes environment is distributed across three datacenters. Each worker node is assigned to a specific environment:

- **Development:** `worker01` — South datacenter, Rack `R08`
- **Testing:** `worker02` — East datacenter, Rack `R15`
- **Production:** `worker03` — West datacenter, Rack `R25`

![KubeWorks datacenter architecture](./images/kubeworks-datacenter-architecture.webp)

### Multi-Tenant Namespace Architecture

KubeWorks hosts multiple customers on a shared Kubernetes cluster. Each customer is logically separated using namespaces for Development, Test, and Production environments.

![KubeWorks tenant and namespace architecture](./images/kubeworks-tenant-namespace-architecture.webp)

In this lab, the exercises use **FinBank** as the example customer.

### In this lab, you will

- Label nodes based on their purpose and topology.
- Use `nodeName` and `nodeSelector` to control workload placement.
- Apply taints and tolerations to control which Pods can run on selected nodes.
- Use node affinity and Pod anti-affinity for flexible scheduling rules.
- Deploy DaemonSets and understand Static Pods.

---

## Lab 3.1: Creating Namespaces

In this step, logically partition the shared Kubernetes cluster by creating dedicated namespaces for the FinBank customer. Although all workloads run on the same cluster, namespaces provide logical separation for resources, configurations, and policies across environments.

Create the namespaces:

| Customer | Development | Test | Production |
|---|---|---|---|
| FinBank | `finbank-dev` | `finbank-test` | `finbank-prod` |

```bash
kubectl create namespace finbank-dev
kubectl create namespace finbank-test
kubectl create namespace finbank-prod
```

Verify:

```bash
kubectl get namespaces
```

**Outcome:** The cluster now has separate namespaces for FinBank Dev, Test, and Prod. This provides organizational separation and a foundation for applying RBAC, ResourceQuotas, and NetworkPolicies.

---

## Lab 3.2: Working with Labels

### Task

Assign meaningful labels to nodes and namespaces to describe their role, environment, and hardware characteristics.

Worker nodes are labeled based on the environment they serve and their compute characteristics. Namespaces are labeled with customer and environment information.

### Node label plan

| Node | Purpose | Environment | Disk type | CPU architecture |
|---|---|---|---|---|
| `worker01` | worker | `env=dev` | `disk-type=hdd` | `cpu-arch=amd` |
| `worker02` | worker | `env=test` | `disk-type=ssd` | `cpu-arch=amd` |
| `worker03` | worker | `env=prod` | `disk-type=nvme` | `cpu-arch=intel` |

### Label the nodes

```bash
kubectl label node worker01 env=dev disk-type=hdd cpu-arch=amd
kubectl label node worker02 env=test disk-type=ssd cpu-arch=amd
kubectl label node worker03 env=prod disk-type=nvme cpu-arch=intel
```

If a label already exists and you need to change its value, use `--overwrite`:

```bash
kubectl label node worker01 env=dev disk-type=hdd cpu-arch=amd --overwrite
kubectl label node worker02 env=test disk-type=ssd cpu-arch=amd --overwrite
kubectl label node worker03 env=prod disk-type=nvme cpu-arch=intel --overwrite
```

### Label the namespaces

```bash
kubectl label namespace finbank-dev customer=FinBank env=dev
kubectl label namespace finbank-test customer=FinBank env=test
kubectl label namespace finbank-prod customer=FinBank env=prod
```

Verify node labels:

```bash
kubectl get nodes --show-labels
kubectl get nodes -L env,disk-type,cpu-arch
```

Verify namespace labels:

```bash
kubectl get namespaces --show-labels
```

**Outcome:** Workloads can now be targeted using label selectors. Administrators can also use the labels as the basis for environment-specific rules, customer-level policies, and hardware-aware deployments.

---

## Lab 3.3: Working with Kubernetes Annotations

### Task

Annotations add descriptive metadata to Kubernetes objects. In this lab, annotate nodes with their datacenter and rack information, and annotate the FinBank namespace with customer and environment information.

Unlike labels, annotations are not intended for selecting or scheduling objects. They provide useful context for administrators, automation, monitoring, auditing, and operations.

### Annotate nodes

```bash
kubectl annotate node worker01 dc=south rack=08
kubectl annotate node worker02 dc=east rack=15
kubectl annotate node worker03 dc=west rack=25
```

Expected responses:

```text
node/worker01 annotated
node/worker02 annotated
node/worker03 annotated
```

### Annotate the namespace

```bash
kubectl annotate namespace finbank-dev customer="FinBank" environment="dev"
```

### Verify annotations

```bash
kubectl describe node worker01
kubectl describe node worker02
kubectl describe node worker03

kubectl describe namespace finbank-dev
```

**Outcome:** Kubernetes objects now contain useful operational and business context. This improves traceability, documentation, troubleshooting, and auditing without changing workload scheduling behavior.

### Cleanup

Remove node annotations:

```bash
kubectl annotate node worker01 dc- rack-
kubectl annotate node worker02 dc- rack-
kubectl annotate node worker03 dc- rack-
```

Remove namespace annotations:

```bash
kubectl annotate namespace finbank-dev customer- environment-
```

---

## Lab 3.4: Manual Scheduling

### Task

Deploy the FinBank Dev frontend Pod and explicitly place it on `worker01`, the Development worker node.

The `nodeName` field directly specifies the node for a Pod. This bypasses the normal node-selection process performed by the Kubernetes scheduler.

### Step 1: Generate a Pod manifest

```bash
kubectl run frontend-dev \
  --image=gigaops/finbank-dev:v1 \
  --dry-run=client -o yaml > finbank-frontend-dev.yaml
```

### Step 2: Edit the manifest

```bash
vi finbank-frontend-dev.yaml
```

Use the following Pod manifest:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: frontend-dev
  labels:
    run: frontend-dev
spec:
  nodeName: worker01
  containers:
    - name: frontend-dev
      image: gigaops/finbank-dev:v1
```

### Step 3: Create the Pod in the FinBank Dev namespace

```bash
kubectl create -f finbank-frontend-dev.yaml -n finbank-dev
```

Expected response:

```text
pod/frontend-dev created
```

### Step 4: Verify Pod placement

```bash
kubectl get pods -o wide -n finbank-dev
```

Example output:

```text
NAME           READY   STATUS    RESTARTS   AGE   IP             NODE
frontend-dev   1/1     Running   0          30s   192.168.5.16   worker01
```

**Outcome:** The `frontend-dev` Pod is assigned directly to `worker01` through `spec.nodeName`. This demonstrates node-specific placement without the normal scheduler selection process.

### Cleanup

```bash
kubectl delete -f finbank-frontend-dev.yaml -n finbank-dev
```

---

## Lab 3.5: Node Selector

### Task

Deploy the FinBank Production application and ensure that its Pod is scheduled on a node with the label `disk-type=nvme`.

A `nodeSelector` is a simple way to constrain a Pod to nodes that have specified labels.

### Step 1: Assign disk labels to nodes

These labels may already have been applied in Lab 3.2. Use `--overwrite` so the commands work in either case.

```bash
kubectl label node worker01 disk-type=hdd --overwrite
kubectl label node worker02 disk-type=ssd --overwrite
kubectl label node worker03 disk-type=nvme --overwrite
```

Verify the NVMe node:

```bash
kubectl get nodes -l disk-type=nvme
```

Example output:

```text
NAME       STATUS   ROLES    AGE    VERSION
worker03   Ready    worker   159m   v1.35.0
```

### Step 2: Generate a Deployment manifest

```bash
kubectl create deployment finbank-prod \
  --image=gigaops/finbank-prod:v1 \
  --dry-run=client -o yaml > frontend-prod.yaml
```

### Step 3: Edit the manifest and add `nodeSelector`

```bash
vi frontend-prod.yaml
```

Use the following Deployment manifest:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: finbank-prod
  labels:
    app: finbank-prod
spec:
  replicas: 1
  selector:
    matchLabels:
      app: finbank-prod
  template:
    metadata:
      labels:
        app: finbank-prod
    spec:
      nodeSelector:
        disk-type: nvme
      containers:
        - name: finbank-prod
          image: gigaops/finbank-prod:v1
```

### Step 4: Create the namespace and deploy the application

```bash
kubectl create namespace finbank-prod
kubectl create -f frontend-prod.yaml -n finbank-prod
```

### Step 5: Verify Pod placement

```bash
kubectl get pods -o wide -n finbank-prod
```

Example output:

```text
NAME                           READY   STATUS    RESTARTS   AGE   IP              NODE
finbank-prod-f697f868c-84jr2   1/1     Running   0          90s   192.168.19.66   worker03
```

**Outcome:** The FinBank Production Pod is scheduled on `worker03` because it is the node matching `disk-type=nvme`. Nodes without that label value are not eligible for this Pod.

### Cleanup

```bash
kubectl delete -f frontend-prod.yaml -n finbank-prod
kubectl delete namespace finbank-prod

kubectl label node worker01 disk-type-
kubectl label node worker02 disk-type-
kubectl label node worker03 disk-type-
```

---

## Lab 3.6: Node Affinity and Pod Anti-Affinity

### Task

Use Node Affinity and Pod Anti-Affinity to control where FinBank Test Pods can run.

You will:

- Create a namespace named `finbank-test`.
- Label worker nodes by environment.
- Deploy the FinBank Test application using Node Affinity.
- Use Pod Anti-Affinity to prevent matching Pods from running on the same node.
- Observe how Kubernetes enforces the scheduling rules.

### Step 1: Create the namespace

```bash
kubectl create namespace finbank-test
```

### Step 2: Label worker nodes

```bash
kubectl label node worker01 env=dev --overwrite
kubectl label node worker02 env=test --overwrite
kubectl label node worker03 env=prod --overwrite
```

Verify:

```bash
kubectl get nodes -L env
```

### Step 3: Create the Deployment manifest

```bash
vi finbank-test-app.yaml
```

Use the following manifest:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: finbank-test-app
  namespace: finbank-test
spec:
  replicas: 3
  selector:
    matchLabels:
      app: finbank-test
  template:
    metadata:
      labels:
        app: finbank-test
    spec:
      affinity:
        nodeAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            nodeSelectorTerms:
              - matchExpressions:
                  - key: env
                    operator: In
                    values:
                      - test
        podAntiAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            - labelSelector:
                matchExpressions:
                  - key: app
                    operator: In
                    values:
                      - finbank-test
              topologyKey: kubernetes.io/hostname
      containers:
        - name: finbank-test
          image: gigaops/finbank-test:v1
          ports:
            - containerPort: 80
```

### Step 4: Deploy the application

```bash
kubectl create -f finbank-test-app.yaml
```

### Step 5: Verify Pod placement

```bash
kubectl get pods -o wide -n finbank-test
```

Example output:

```text
NAME                                      READY   STATUS    RESTARTS   AGE   IP              NODE
finbank-test-app-5fdd658bd5-k9rd9         0/1     Pending   0          20s   <none>          <none>
finbank-test-app-5fdd658bd5-njm65         0/1     Pending   0          20s   <none>          <none>
finbank-test-app-5fdd658bd5-qx989         1/1     Running   0          20s   192.168.30.71   worker02
```

Expected behavior:

- Node Affinity allows Pods only on nodes labeled `env=test`.
- In this scenario, only `worker02` has the `env=test` label.
- Required Pod Anti-Affinity prevents matching Pods from sharing the same hostname.
- Therefore, one Pod can run on `worker02`; the other two remain `Pending` because no other eligible node is available.

Inspect scheduling events for a Pending Pod:

```bash
kubectl describe pod <pending-pod-name> -n finbank-test
kubectl get events -n finbank-test --sort-by=.metadata.creationTimestamp
```

**Outcome:** Node Affinity restricts eligible nodes, while Pod Anti-Affinity prevents matching Pods from being placed together on the same topology domain. The example also demonstrates that strict scheduling rules can leave Pods Pending when the cluster does not have enough eligible nodes.

### Cleanup

Delete the Deployment:

```bash
kubectl delete -f finbank-test-app.yaml
```

Remove node labels:

```bash
kubectl label node worker01 env-
kubectl label node worker02 env-
kubectl label node worker03 env-
```

Delete the namespace:

```bash
kubectl delete namespace finbank-test
```

---

## Lab 3.7: Taints and Tolerations

### Task

Use a taint on the Test worker node to control which Pods are permitted to be scheduled there. Configure the FinBank Test Deployment with a matching toleration and a node selector.

A taint repels Pods that do not tolerate it. A toleration allows a Pod to be considered for a tainted node, but a toleration by itself does **not** force the Pod onto that node. The `nodeSelector` below ensures that this workload targets the Test node.

### Step 1: Label and taint the Test node

```bash
kubectl label node worker02 env=test --overwrite
kubectl taint node worker02 env=test:NoSchedule
```

Verify:

```bash
kubectl describe node worker02
```

The node should show the taint:

```text
Taints: env=test:NoSchedule
```

### Step 2: Generate a Deployment manifest

```bash
kubectl create deployment frontend-test \
  --image=gigaops/finbank-test:v1 \
  --dry-run=client -o yaml > finbank-test-taints.yaml
```

### Step 3: Edit the manifest

```bash
vi finbank-test-taints.yaml
```

Use the following manifest:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend-test
  labels:
    app: frontend-test
spec:
  replicas: 1
  selector:
    matchLabels:
      app: frontend-test
  template:
    metadata:
      labels:
        app: frontend-test
    spec:
      nodeSelector:
        env: test
      tolerations:
        - key: env
          operator: Equal
          value: test
          effect: NoSchedule
      containers:
        - name: finbank-test
          image: gigaops/finbank-test:v1
```

### Step 4: Create the namespace and deploy the application

```bash
kubectl create namespace finbank-test
kubectl create -f finbank-test-taints.yaml -n finbank-test
```

### Step 5: Verify Pod placement

```bash
kubectl get pods -o wide -n finbank-test
```

The Pod should be scheduled on `worker02`.

**Outcome:** The `env=test:NoSchedule` taint prevents Pods without a matching toleration from being scheduled on the Test node. The FinBank Test Deployment has both a matching toleration and `nodeSelector`, so it can run on the intended Test node.

### Cleanup

Remove the taint:

```bash
kubectl taint node worker02 env=test:NoSchedule-
```

Delete the Deployment and namespace:

```bash
kubectl delete -f finbank-test-taints.yaml -n finbank-test
kubectl delete namespace finbank-test
```

---

## Lab 3.8: DaemonSets

### Task

Deploy Prometheus Node Exporter as a DaemonSet. A DaemonSet ensures that a copy of the specified Pod runs on each eligible node.

Node Exporter collects node-level metrics such as CPU, memory, disk, network, and operating system statistics. Prometheus can scrape these metrics, and Grafana can visualize them.

### Step 1: Create a monitoring namespace

```bash
kubectl create namespace monitoring
```

### Step 2: Create the Node Exporter DaemonSet manifest

```bash
vi node-exporter-daemonset.yaml
```

Use the following manifest:

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: node-exporter
  namespace: monitoring
spec:
  selector:
    matchLabels:
      app: node-exporter
  template:
    metadata:
      labels:
        app: node-exporter
    spec:
      hostPID: true
      hostNetwork: true
      containers:
        - name: node-exporter
          image: prom/node-exporter:latest
          args:
            - "--path.rootfs=/host"
          ports:
            - containerPort: 9100
              name: metrics
          volumeMounts:
            - name: root
              mountPath: /host
              readOnly: true
      volumes:
        - name: root
          hostPath:
            path: /
```

### Step 3: Deploy the DaemonSet

```bash
kubectl apply -f node-exporter-daemonset.yaml
```

### Step 4: Verify the DaemonSet

```bash
kubectl get daemonset -n monitoring
```

Example output:

```text
NAME            DESIRED   CURRENT   READY   UP-TO-DATE   AVAILABLE   NODE SELECTOR   AGE
node-exporter   3         3         3       3            3           <none>          38s
```

List the Node Exporter Pods and their nodes:

```bash
kubectl get pods -n monitoring -o wide
```

Example output:

```text
NAME                  READY   STATUS    RESTARTS   AGE   IP              NODE
node-exporter-kgl6x   1/1     Running   0          44s   192.168.82.81   worker01
node-exporter-ql4mw   1/1     Running   0          44s   192.168.82.83   worker03
node-exporter-xwpvh   1/1     Running   0          44s   192.168.82.82   worker02
```

Verify that one Node Exporter Pod is running on each eligible worker node.

### Step 5: Verify the metrics endpoint

Open the following URLs from a system that can reach the worker node IP addresses:

```text
http://192.168.82.81:9100/metrics
http://192.168.82.82:9100/metrics
http://192.168.82.83:9100/metrics
```

Replace these sample IP addresses with the actual worker node IP addresses in your cluster.

**Outcome:** Node Exporter is deployed as a DaemonSet, providing a node-level metrics endpoint on each eligible node. Prometheus can scrape these endpoints, and Grafana can visualize the collected metrics.

### Cleanup

Delete the DaemonSet:

```bash
kubectl delete daemonset node-exporter -n monitoring
```

Delete the monitoring namespace:

```bash
kubectl delete namespace monitoring
```

---

## Lab 3.9: Static Pods

### Task

In this lab, you will:

- Identify the Static Pod manifest directory used by the kubelet.
- Understand how kubelet manages Static Pods directly.
- Create a Static Pod by placing a Pod manifest in the kubelet manifest directory.
- Verify that the Pod is created without submitting it through the Kubernetes API.
- Observe how Static Pods behave differently from regular Pods.

Static Pods are managed directly by the kubelet on an individual node. They are commonly used for Kubernetes control plane components.

### Step 1: Find the kubelet configuration

Inspect the kubelet process:

```bash
ps -ef | grep kubelet
```

Look for the `--config` option. For example:

```text
--config=/var/lib/kubelet/config.yaml
```

### Step 2: Identify the Static Pod directory

Search the kubelet configuration for `staticPodPath`:

```bash
grep -i static /var/lib/kubelet/config.yaml
```

Example:

```text
staticPodPath: /etc/kubernetes/manifests
```

Inspect the directory:

```bash
ls /etc/kubernetes/manifests
```

On a kubeadm control plane, you will typically find manifests such as:

```text
etcd.yaml
kube-apiserver.yaml
kube-controller-manager.yaml
kube-scheduler.yaml
```

### Step 3: Create a Static Pod manifest

Change to the static Pod directory:

```bash
cd /etc/kubernetes/manifests
```

Generate a Pod manifest in that directory:

```bash
kubectl run static-pod \
  --image=nginx \
  --restart=Never \
  --dry-run=client -o yaml > static-pod.yaml
```

The manifest file is the input for kubelet. Kubelet detects the file and starts the Static Pod on that node.

### Step 4: Verify the Static Pod

```bash
kubectl get pods -o wide
```

You should see a mirror Pod with a name suffixed by the node name, for example:

```text
NAME                   READY   STATUS    RESTARTS   AGE
static-pod-master01    1/1     Running   0          51s
```

The exact name and namespace depend on the manifest and node configuration.

### Step 5: Observe kubelet behavior

- If you edit the manifest file, kubelet detects the change and updates the Static Pod.
- If you delete the manifest file, kubelet removes the Static Pod.
- Restarting kubelet causes it to reconcile the Static Pod from the manifest again.

**Outcome:** You have demonstrated that Static Pods are managed directly by kubelet. The API server may display a mirror Pod, but the Static Pod itself is defined and managed through the node's manifest directory.

Static Pods are commonly used for:

- Kubernetes control plane components.
- Node-level critical services.

They are node-specific and are not scheduled to another node by the Kubernetes scheduler.

Useful inspection commands:

```bash
ps -ef | grep kubelet
grep -i static /var/lib/kubelet/config.yaml
ls /etc/kubernetes/manifests
```

### Cleanup

Remove the Static Pod manifest:

```bash
rm -f /etc/kubernetes/manifests/static-pod.yaml
```

Verify that the mirror Pod disappears after kubelet detects the file removal:

```bash
kubectl get pods
```

---

## Lab Completion Checklist

- [ ] Created the FinBank Dev, Test, and Prod namespaces.
- [ ] Applied labels to worker nodes and namespaces.
- [ ] Added and removed Kubernetes annotations.
- [ ] Manually scheduled a Pod using `nodeName`.
- [ ] Scheduled a Deployment using `nodeSelector`.
- [ ] Tested Node Affinity and Pod Anti-Affinity.
- [ ] Applied a node taint and configured a matching toleration.
- [ ] Deployed Node Exporter using a DaemonSet.
- [ ] Created and removed a Static Pod.
