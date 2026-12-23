# Kubernetes Basic `kubectl` Commands

**Cluster health · Nodes · Namespaces · Pods · Deployments · Services · Events · Contexts**

> **Command convention:** Replace placeholders such as `<pod-name>`, `<node-name>`, and `<context-name>` with actual names from your cluster. Most examples use a practice namespace named `demo`. Run `kubectl` from a machine where your kubeconfig is configured for the target cluster.

## 1. Check cluster status and version

```bash
# Cluster endpoint and control-plane services
kubectl cluster-info

# Client and Kubernetes server versions
kubectl version

# Current context
kubectl config current-context

# API resources and supported API versions
kubectl api-resources
kubectl api-versions

# Nodes and workloads across the cluster
kubectl get nodes
kubectl get nodes -o wide
kubectl get all -A
kubectl get pods -A
```

`kubectl cluster-info` displays cluster endpoint information. `kubectl get nodes` and `kubectl get pods -A` are useful first checks when validating a cluster.

## 2. Inspect nodes

```bash
# List nodes and their addresses
kubectl get nodes
kubectl get nodes -o wide

# Describe one node
kubectl describe node <node-name>

# Display node labels
kubectl get nodes --show-labels

# Describe all nodes, including capacity and allocatable resources
kubectl describe nodes

# Resource usage (requires Metrics Server)
kubectl top nodes
```

When describing a node, review `Conditions` (especially `Ready`), `Capacity`, `Allocatable`, `Addresses`, `Allocated resources`, and `Events`.

## 3. Create and manage a namespace

Namespaces provide logical separation for Kubernetes resources.

```bash
# List namespaces
kubectl get namespaces

# Create and inspect a namespace
kubectl create namespace demo
kubectl describe namespace demo

# List resources in the namespace
kubectl get all -n demo

# Delete the namespace and its namespaced resources
kubectl delete namespace demo
```

Use `-n` or `--namespace` to target a namespace:

```bash
kubectl get pods -n demo
kubectl get deployments -n demo
kubectl get services -n demo
```

List resources across all namespaces:

```bash
kubectl get pods -A
kubectl get deployments -A
kubectl get services -A
```

## 4. Create and manage a standalone Pod

A Pod is the smallest deployable unit in Kubernetes. The following commands create a single NGINX Pod in the `demo` namespace.

```bash
# Create a Pod
kubectl run nginx-pod --image=nginx:latest -n demo

# List Pods and show node/IP details
kubectl get pods -n demo
kubectl get pods -o wide -n demo

# Inspect the Pod and its events
kubectl describe pod nginx-pod -n demo

# View logs (or follow them live)
kubectl logs nginx-pod -n demo
kubectl logs -f nginx-pod -n demo

# Run a command or open a shell in the container
kubectl exec nginx-pod -n demo -- hostname
kubectl exec -it nginx-pod -n demo -- /bin/sh

# Delete the Pod
kubectl delete pod nginx-pod -n demo
```

Useful Pod checks:

```bash
kubectl get pods -n demo
kubectl get pods -o wide -n demo
kubectl get pods --show-labels -n demo
kubectl describe pods -n demo
```

Common Pod states include `Pending`, `Running`, `Succeeded`, `Failed`, `ImagePullBackOff`, and `CrashLoopBackOff`.

## 5. Create and manage Deployments

A Deployment manages ReplicaSets and Pods. It helps maintain the desired number of replicas and supports rolling updates and rollbacks.

```bash
# Create a Deployment with one replica
kubectl create deployment web --image=nginx:latest -n demo

# Create a Deployment with three replicas
kubectl create deployment web-app --image=nginx:latest --replicas=3 -n demo

# List and inspect Deployments
kubectl get deployments -n demo
kubectl get deployments -o wide -n demo
kubectl describe deployment web-app -n demo

# Inspect ReplicaSets and Pods
kubectl get replicasets -n demo
kubectl get pods -o wide -n demo
kubectl get pods --show-labels -n demo
```

### 5.1 Understand replica details

```bash
# Show desired/current/ready replica information
kubectl get deployments -n demo

# Detailed Deployment status and ReplicaSet information
kubectl describe deployment web-app -n demo

# List ReplicaSets and their replica counts
kubectl get rs -n demo
```

| Deployment column | Meaning |
|---|---|
| `READY` | Ready replicas / desired replicas. |
| `UP-TO-DATE` | Replicas updated to the latest Deployment specification. |
| `AVAILABLE` | Replicas available to serve requests. |
| `AGE` | Time since the Deployment was created. |

### 5.2 Scale a Deployment

```bash
# Scale up to five replicas
kubectl scale deployment web-app --replicas=5 -n demo

# Scale down to two replicas
kubectl scale deployment web-app --replicas=2 -n demo

# Verify and watch Pods during scaling
kubectl get deployments -n demo
kubectl get pods -w -n demo
```

### 5.3 Update and roll back a Deployment

```bash
# Update the container image (container name is nginx)
kubectl set image deployment/web-app nginx=nginx:1.27 -n demo

# Check rollout status and history
kubectl rollout status deployment/web-app -n demo
kubectl rollout history deployment/web-app -n demo

# Undo the most recent rollout
kubectl rollout undo deployment/web-app -n demo

# Restart Pods managed by the Deployment
kubectl rollout restart deployment/web-app -n demo
```

## 6. Expose a Deployment using ClusterIP

`ClusterIP` is the default Service type. It provides an internal virtual IP and DNS name that workloads inside the cluster can use.

```bash
# Create a Deployment with two replicas
kubectl create deployment nginx-app --image=nginx:latest --replicas=2 -n demo

# Expose the Deployment using ClusterIP
kubectl expose deployment nginx-app \
  --name=nginx-clusterip \
  --port=80 \
  --target-port=80 \
  --type=ClusterIP \
  -n demo

# Inspect the Service
kubectl get services -n demo
kubectl get svc -o wide -n demo
kubectl describe service nginx-clusterip -n demo

# Inspect EndpointSlices selected for the Service
kubectl get endpointslices -n demo
```

Example output (addresses and values will differ):

```text
NAME              TYPE        CLUSTER-IP      PORT(S)
nginx-clusterip   ClusterIP   10.96.120.10    80/TCP
```

### 6.1 Test the ClusterIP Service from inside the cluster

Start a temporary curl container:

```bash
kubectl run curl-test \
  --image=curlimages/curl \
  --restart=Never \
  -it --rm \
  -n demo -- sh
```

Run these commands inside the temporary container:

```bash
curl http://nginx-clusterip
curl http://nginx-clusterip.demo.svc.cluster.local
```

Service DNS format:

```text
<service-name>.<namespace>.svc.cluster.local
```

## 7. Expose a Deployment using NodePort

`NodePort` exposes a Service on a port on each Kubernetes node. The default NodePort allocation range is `30000–32767`.

```bash
# Expose the nginx-app Deployment using NodePort
kubectl expose deployment nginx-app \
  --name=nginx-nodeport \
  --port=80 \
  --target-port=80 \
  --type=NodePort \
  -n demo

# Inspect the Service
kubectl get services -n demo
kubectl describe service nginx-nodeport -n demo

# Get node addresses
kubectl get nodes -o wide
```

Example output (the assigned NodePort will vary):

```text
NAME             TYPE       CLUSTER-IP      EXTERNAL-IP   PORT(S)
nginx-nodeport   NodePort   10.96.120.11   <none>        80:31234/TCP
```

In this example:

- `80` is the Service port.
- `31234` is the NodePort assigned by Kubernetes.
- `10.96.120.11` is the internal ClusterIP.

Access the application using `http://<NODE-IP>:<NODEPORT>`, replacing both placeholders with values from your cluster.

> For cloud-hosted nodes, confirm that network security rules and host firewalls allow the selected NodePort. For local clusters, access also depends on how the cluster exposes its node network.

## 8. Inspect Services and their back-end Pods

A Service uses a label selector to identify matching Pods. EndpointSlices show the backend endpoints currently associated with a Service.

```bash
# List Services, Pods, Deployments and ReplicaSets
kubectl get services -n demo
kubectl get pods -n demo
kubectl get deployments -n demo
kubectl get replicasets -n demo

# Inspect Pod labels and Service details
kubectl get pods --show-labels -n demo
kubectl describe service nginx-nodeport -n demo

# Inspect EndpointSlices selected for Services
kubectl get endpointslices -n demo

# Watch Services for changes
kubectl get svc -w -n demo
```

## 9. Check Kubernetes events

Events help troubleshoot scheduling, image pulls, container startup, health probes, and node conditions.

```bash
# Events in the current namespace
kubectl get events

# Events in demo or across the whole cluster
kubectl get events -n demo
kubectl get events -A

# Sort events by creation timestamp
kubectl get events --sort-by=.metadata.creationTimestamp -n demo

# Watch new events
kubectl get events -w -n demo

# Describe a Pod to see related events
kubectl describe pod <pod-name> -n demo
```

| Event reason | Typical meaning |
|---|---|
| `Scheduled` | Pod was assigned to a node. |
| `Pulling` / `Pulled` | Container image download started / completed. |
| `Created` / `Started` | Container was created / started. |
| `FailedScheduling` | Pod could not be scheduled. |
| `BackOff` | Kubernetes is delaying another retry. |
| `Unhealthy` | A health probe failed. |

## 10. Troubleshooting commands

```bash
# Cluster-wide Pod overview
kubectl get pods -A
kubectl get pods -o wide -n demo

# Inspect a problematic Pod and its logs
kubectl describe pod <pod-name> -n demo
kubectl logs <pod-name> -n demo

# Logs from the previous container instance after a restart
kubectl logs <pod-name> --previous -n demo

# Logs from a specific container in a multi-container Pod
kubectl logs <pod-name> -c <container-name> -n demo

# Inspect Deployment, Service and node
kubectl describe deployment <deployment-name> -n demo
kubectl describe service <service-name> -n demo
kubectl describe node <node-name>
```

## 11. Context and kubeconfig commands

A context combines a cluster, a user (credentials), and an optional default namespace. Contexts make it easier to work with multiple clusters from the same `kubectl` configuration.

### 11.1 List and inspect contexts

```bash
# List configured contexts and identify the current one
kubectl config get-contexts

# Show the currently selected context
kubectl config current-context

# Show configuration for the current context
kubectl config view --minify

# Display the complete kubeconfig
kubectl config view

# Default kubeconfig path (unless KUBECONFIG is set)
echo $HOME/.kube/config
```

### 11.2 Switch between contexts

```bash
# Use the exact context name shown by get-contexts
kubectl config use-context <context-name>

# Verify the active context
kubectl config current-context
```

Example names (use only if they exist in your kubeconfig):

```bash
kubectl config use-context gigaops-eks
kubectl config use-context development
kubectl config use-context production
```

### 11.3 Change the default namespace for the current context

```bash
# Set the default namespace for the current context
kubectl config set-context --current --namespace=demo

# Change it back to default
kubectl config set-context --current --namespace=default

# Set another default namespace
kubectl config set-context --current --namespace=kube-system

# Verify current context and its namespace
kubectl config view --minify
```

You can also specify a namespace per command without changing the context default:

```bash
kubectl get pods -n demo
kubectl get pods -n kube-system
kubectl get pods -n default
```

### 11.4 Create, rename and delete a context

```bash
# Create a context using existing cluster and user entries
kubectl config set-context demo-context \
  --cluster=<cluster-name> \
  --user=<user-name> \
  --namespace=demo

# Select the new context
kubectl config use-context demo-context

# Rename a context
kubectl config rename-context old-context new-context

# Delete a context entry
kubectl config delete-context demo-context
```

> **Important:** `kubectl config use-context` changes the selected context. `kubectl config set-context --current --namespace` changes the default namespace for the currently selected context. Deleting a context entry does not delete the Kubernetes cluster itself.

## 12. Quick reference table

| Task | Command |
|---|---|
| Cluster information | `kubectl cluster-info` |
| Kubernetes client/server version | `kubectl version` |
| List nodes | `kubectl get nodes` |
| Node details | `kubectl describe nodes` |
| List namespaces | `kubectl get ns` |
| List all Pods | `kubectl get pods -A` |
| List Deployments | `kubectl get deployments -A` |
| List Services | `kubectl get svc -A` |
| List ReplicaSets | `kubectl get rs -A` |
| List all common resources | `kubectl get all -A` |
| List events | `kubectl get events -A` |
| Watch Pods | `kubectl get pods -w -n demo` |
| Describe a Pod | `kubectl describe pod <pod-name> -n demo` |
| Delete a Pod | `kubectl delete pod <pod-name> -n demo` |
| Delete a Deployment | `kubectl delete deployment <name> -n demo` |
| Delete a Service | `kubectl delete service <name> -n demo` |
| Current context | `kubectl config current-context` |
| List contexts | `kubectl config get-contexts` |
| Switch context | `kubectl config use-context <context-name>` |
| Set default namespace | `kubectl config set-context --current --namespace=<namespace>` |

## 13. Complete hands-on practice sequence

Run the following sequence in order. It creates a namespace, tests a standalone Pod, creates a Deployment, scales it, exposes it through two Service types, inspects resources and events, and cleans up.

```bash
# 1. Check the cluster
kubectl cluster-info
kubectl version
kubectl get nodes -o wide

# 2. Create a practice namespace
kubectl create namespace demo

# 3. Set it as the default namespace for this context
kubectl config set-context --current --namespace=demo

# 4. Create and inspect a standalone Pod
kubectl run nginx-pod --image=nginx:latest --port=80
kubectl get pods -o wide
kubectl describe pod nginx-pod

# 5. Delete the standalone Pod
kubectl delete pod nginx-pod

# 6. Create a Deployment with three replicas
kubectl create deployment web-app --image=nginx:latest --replicas=3

# 7. Inspect Deployment, ReplicaSet and Pods
kubectl get deployments
kubectl get rs
kubectl get pods -o wide

# 8. Scale the Deployment
kubectl scale deployment web-app --replicas=5
kubectl get pods -w

# 9. Expose the Deployment using ClusterIP
kubectl expose deployment web-app \
  --name=web-clusterip --port=80 --target-port=80 --type=ClusterIP

# 10. Expose the Deployment using NodePort
kubectl expose deployment web-app \
  --name=web-nodeport --port=80 --target-port=80 --type=NodePort

# 11. Inspect Services and endpoints
kubectl get svc
kubectl describe svc web-clusterip
kubectl describe svc web-nodeport
kubectl get endpointslices

# 12. Inspect events and cluster-wide resources
kubectl get events --sort-by=.metadata.creationTimestamp
kubectl get nodes
kubectl get pods -A
kubectl get deployments -A
kubectl get services -A

# 13. Clean up the practice namespace and its resources
kubectl delete namespace demo

# 14. Restore the default namespace in the current context
kubectl config set-context --current --namespace=default
```

> **Cleanup caution:** `kubectl delete namespace demo` removes all namespaced resources inside `demo`. Use a dedicated practice namespace and verify the namespace name before deleting it.

## Key concepts to remember

| Kubernetes object | Purpose |
|---|---|
| Pod | Smallest deployable unit; runs one or more containers. |
| Deployment | Manages ReplicaSets and maintains the desired Pod replicas. |
| ReplicaSet | Ensures that the configured number of matching Pod replicas exists. |
| Service | Provides a stable network endpoint to reach matching Pods. |
| ClusterIP | Provides internal cluster access to a Service; default Service type. |
| NodePort | Exposes a Service on a port on each node, subject to network access. |
