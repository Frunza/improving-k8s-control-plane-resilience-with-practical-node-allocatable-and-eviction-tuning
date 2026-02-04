# Improving k8s Control Plane Resilience with Practical Node Allocatable and Eviction Tuning

## Scenario

You have a `k8s` cluster and you want to improve control-plane stability under resource pressure. These changes do not replace high availability, backups, or proper sizing. If you have some applications that do not use limits and requests, this becomes more relevant since your control plane pods might stop working, making some of your nodes unstable and your cluster unreliable and slow. We will cover some configuration you can do at node level, without changing any of the applications running on the cluster.

## Prerequisites

A `k8s` cluster.

## Changes

In the https://kubernetes.io/docs/tasks/administer-cluster/reserve-compute-resources/ documentation we find an example of a node and values for the following settings: *kubeReserved*, *systemReserved* and *evictionHard*:
```sh
Here is an example to illustrate Node Allocatable computation:
Node has 32Gi of memory, 16 CPUs and 100Gi of Storage
kubeReserved is set to {cpu: 1000m, memory: 2Gi, ephemeral-storage: 1Gi}
systemReserved is set to {cpu: 500m, memory: 1Gi, ephemeral-storage: 1Gi}
evictionHard is set to {memory.available: "<500Mi", nodefs.available: "<10%"}
```

The https://kubernetes.io/docs/concepts/scheduling-eviction/node-pressure-eviction/ documentation explains us how *eviction-minimum-reclaim* should be configured.

Since most clusters have control plane nodes and worker nodes, let's look at them separately, just to get more training.

To get some basic info about the nodes in the cluster, we can call
```sh
kubectl get nodes -o custom-columns="NAME:.metadata.name,CPU_CAPACITY:.status.capacity.cpu,MEMORY_CAPACITY:.status.capacity.memory,STORAGE_CAPACITY:.status.capacity.ephemeral-storage"
```
to get something like:
```sh
NAME    CPU_CAPACITY   MEMORY_CAPACITY   STORAGE_CAPACITY
node0   12             16098454Ki        958431543Ki
node1   16             64986413Ki        208754687Ki
```

To find out which of them are control plane nodes and which of them are worker nodes, you can use the following command:
```sh
kubectl get nodes -o jsonpath='{range .items[*]}{.metadata.name}{" CP:"}{.metadata.labels.node-role\.kubernetes\.io/control-plane}{" Worker:"}{.metadata.labels.node-role\.kubernetes\.io/worker}{"\n"}{end}' | \
  sed 's/CP: /CP:false /g; s/Worker:$/Worker:false/'
```
which will show something like:
```sh
node0 CP:true Worker:false
node1 CP:false Worker:true
```
Your cluster probably has more control plane nodes and more worker nodes, but this should be enough for now. Let's look into each of them separately.

### Control plane nodes

Let's find out the actual usage by running:
```sh
kubectl top pods -n kube-system --use-protocol-buffers --no-headers | grep node0
```
, which will return something like:
```sh
cloud-controller-manager-node0                 2m     22Mi
etcd-node0                                     55m    344Mi
kube-apiserver-node0                           93m    1855Mi
kube-controller-manager-node0                  2m     26Mi
kube-proxy-node0                               1m     39Mi
kube-scheduler-node0                           9m     96Mi
```
, so in total 162 millicores of CPU and 2382Mi RAM. Let’s add
```sh
Kubelet: ~100m CPU and ~300Mi RAM
Container runtime: ~100m CPU and ~200Mi RAM
```
which results in
```sh
~362m CPU, ~2882Mi RAM
```
This would mean the following configuration:
```sh
"--kube-reserved=cpu=800m,memory=6Gi,ephemeral-storage=5Gi",
"--system-reserved=cpu=500m,memory=1Gi,ephemeral-storage=1Gi",
"--eviction-hard=memory.available<1Gi,nodefs.available<10%",
"--eviction-minimum-reclaim=memory.available=500Mi,nodefs.available=5%"
```
Let's go over the values.

For *kube-reserved*, the cpu and memory should be around 2 times more than what we calculated as a very safe option, which results in *cpu=800m,memory=6Gi*.
*kubeReserved.ephemeral-storage* reserves node-local disk exclusively for Kubernetes components such as the kubelet and container runtime. It protects the space required for image pulls, writable container layers, and kube-system logs, and removes this capacity from Node Allocatable so that pods are never scheduled assuming it is available. Unlike memory, this reservation does not need to scale with node disk size and is typically set to a fixed value that covers steady-state usage plus short-lived bursts during image pulls and garbage collection.
For control plane nodes, typical values are between 5Gi and 10Gi, while for worker nodes, typical values are between 2Gi and 5Gi. Since this is a small cluster 5Gi is a good pick.

The *system-reserved* values are the same as in the sample. They can stay the same on all nodes.

Let's now go through *memory.available* setting for *eviction-hard* and *eviction-minimum-reclaim*.
Let's assume we have a node with total RAM: 62.8Gi, where pod usage is 61.1Gi; this results in available RAM: 1.7Gi, which is over 1Gi, so no evictions will be scheduled. Let's assume that the typical pod size is 300Mi each. This example assumes relatively uniform pod sizes; eviction behavior will differ if pod memory usage varies significantly.
In this situation, if a new pod that uses 800Mi starts, the available RAM becomes 900Mi, which is under 1Gi, so eviction starts to be scheduled based on QoS (BestEffort > Burstable > Guaranteed), attempting to reclaim at least 500Mi. Assuming that our typical pods are 300Mi each, 2 of them will be evicted, which is 600Mi; this looks good, since it is bigger than 500Mi.
The new available RAM becomes 900Mi + 600Mi = 1.5Gi. This is bigger than 1Gi, so the node is now stable.
You want the *memory.available* for *eviction-minimum-reclaim* to cover at least 2 pods, or maybe more, so that your cluster is stable for a longer period of time; you do not want evictions to happen often. This depends on what kind of applications run in your cluster, so these values might need to be changed for special cases.

Let's now go through *nodefs.available* setting for *eviction-hard* and *eviction-minimum-reclaim*.
This works the same way as *memory.available*, but with disk space instead. This assumes a shared filesystem for nodefs and imagefs; if image storage is on a separate filesystem, imagefs.available should be configured separately. Since this values are given in percentages, 10% and 5% are generally good choices. You can get away with a lower value for *eviction-minimum-reclaim* if the node has a lot of disk space.

Now we have the configuration, but where does it go? This depends on what kind of `k8s` cluster you are running. For example, if you are using `RKE2`, you should find the following file */etc/rancher/rke2/config.yaml.d/50-rancher.yaml* on your nodes. In this case you can add
```sh
{
  "kubelet-arg": [
    "--kube-reserved=cpu=800m,memory=6Gi,ephemeral-storage=5Gi",
    "--system-reserved=cpu=500m,memory=1Gi,ephemeral-storage=1Gi",
    "--eviction-hard=memory.available<1Gi,nodefs.available<10%",
    "--eviction-minimum-reclaim=memory.available=500Mi,nodefs.available=5%"
  ],
```
the following at the beginning, in case *kubelet-arg* is not already present with some values.

### Worker nodes

Let's find out the actual usage by running:
```sh
kubectl top pods -n kube-system --use-protocol-buffers --no-headers | grep node1
```
, which will return something like:
```sh
kube-proxy-node1                               1m     42Mi
```
, so in total 1 millicore of CPU and 42Mi RAM. Let’s add
```sh
Kubelet: ~100m CPU and ~300Mi RAM
Container runtime: ~100m CPU and ~200Mi RAM
```
which results in
```sh
~200m CPU, ~542Mi RAM
```
This would mean the following configuration:
```sh
"--kube-reserved=cpu=400m,memory=1Gi,ephemeral-storage=2Gi",
"--system-reserved=cpu=500m,memory=1Gi,ephemeral-storage=1Gi",
"--eviction-hard=memory.available<1Gi,nodefs.available<10%",
"--eviction-minimum-reclaim=memory.available=500Mi,nodefs.available=5%"
```

For *kube-reserved*, the cpu and memory should be around 2 times more than what we calculated as a very safe option, which results in *cpu=400m,memory=1Gi*.
For a worker node of a small cluster, a pick of 2Gi is a good choice for *ephemeral-storage*.

The *system-reserved* values are the same as in the sample. They can stay the same on all nodes.

While worker node tuning primarily affects application stability, it indirectly protects the control plane by reducing cluster-wide eviction churn and scheduling pressure.
