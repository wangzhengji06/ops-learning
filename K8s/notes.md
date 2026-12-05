## Software Architect

MVC -> RPC -> SOA -> MicroService ->

## Cloud native step

Containerize -> CI/CD -> orchestration -> Monitoring/Log -> Service Proxy -> Network -> Distributed Storage

## K8s architecture

Kuerbetes has a master node, and a bunch of worker nodes. There are 4 softwares needed. 1. etcd, key-value paired database. 2. kube-api-server, used to access all the counterparts. 3. scheduler, used to deploy and run 4. Controller Manager, automatically recreate container when monitored there is some container that is down.

Kubernetes achieves control plane high availability through redundant API servers, leader election for schedulers and controller managers, and a distributed etcd cluster. Etcd uses the Raft consensus algorithm and requires a majority of its voting members to remain available and communicate with one another.

Although etcd is a CP (Consistency and Partition Tolerance) system under the CAP theorem, it still supports high availability (HA) through replication and automatic leader election using the Raft consensus algorithm. The key distinction is that CAP availability and operational high availability are different concepts. As long as a majority of etcd members remain operational and can communicate with one another, the cluster can continue serving requests. However, if the cluster loses its quorum, etcd sacrifices availability by rejecting writes and preventing linearizable reads to preserve consistency. Therefore, being a CP system does not mean that etcd cannot provide high availability; rather, it means that etcd prioritizes consistency over availability during network partitions.

K8s worker node has 3 kubelet, kybe-proxy, CRI.

ALl the communication inside k8s is encrypted using https.

## Installation

If you are installing using kubeatm, the default is that, only kubetlet and CRI are not cotainers, all the other things are run as containers.

CRI, CNI, CSI -> Used to expand k8s functionality. CRI is the inteface for running container. For example, dockershim to connect to docker containers. But after v1.24, k8s directly use cri-containerd.

CNI: network interface. Usually use flannel or calico.

CSI: storatge interface. NFS, ceph....

### Prerequisite

Preprequiste is that, unique hostname, MAC address, product_uuid.

We want to make use of 201 202 203 for master node

204-206 to be the worker.

207, 208 is the load balancer, virtual ip address is 10.0.0.200.

So the preparation is like this:

1. Prepare the hostname etc for every host
2. Install docker for every master and node
3. Install cri-dockered
4. Install kubeadm, kubelet, kubectl on every master and node
5. Run kubeadm init in the first master node
6. Install CNI related on master with flannel, calico

### Install from source

Check documents...

### Install using Binary

api-server / controller-manager / scehduler / etcd will be run as container. by default.

Kubeasz is different and support completely installation from binary. This is done via ansible.

## kubectl

it is just http connection to api server.

Use kubectl api-resources to check all the related resources.

kubectl in essense use is a certified http request to api-server, which is running on port 6443.

## K8s resource management

Besides kubectl, k8s mainaly use yaml file

```yaml
apiversion: v1
KIND: Pod
metadata:
spec:
status:(This part is automatcially written by k8s)
```

Main command:

```bash
kubectl create -f apiserver.yaml
kubectp apply -f apiserver.yaml
```

We always recommend using the apply command.

### Namespace

Used to group the resource. It is created by human.

Some rosources are goverened by namespace, some resources are not governed by namespace.

### Pod

Inside pod, there are many containers, and unlike docker, they share the network, ipc, uts.

Chain of management: k8s -> apiserver -> kubelet -> pod -> container

Every pod has a pause container that is automatically created by k8s, it provides the basic environment.

Pod Resource Management:

1. Self-control pod. if node is broken, it cannot self-recovery

2. Workload-controller pod. The management is doen by k8s workload-controller, has self-recovery ability.

3. Static pod. Use Kubetlet to manage the container. Kubelet is a daemon process shown as a systemd service. This is to make sure that the k8s is functional. Use to manage etcd, kube-api-server, kube-controller-manager, kube-scheduler. Under /etc/kubernetes/manifests . Suppose that you remove the scheduler from /etc/kubernetes/manifests, then when you try to deploy a pod, it will show pending because it cannot deploy it on a random server.

You can create custom static pod by adding the yaml file into the folder. It is no longer controlled by you.

```bash
kubectl logs -n xx myapp # use to check the log information of pod
kubectl describe pod -n xx myapp # Check the detailed information of the pod
kubectl get events # Check history events
kubectl exec (POD | TYPE/NAME) [-c Container] -- COMMAND # Use to exec into some container inside some pod
kubectl run mysql --env="MYSQL_ALLOW_EMPTY_PASSWORD=yes" --image registry.cn-beijing.aliyuncs.com/wangxiaochun/mysql:8.0.29-oracle
```

By adding hostNetwork=true, and nodeName: xxxx, you can forcefully make the pod use some worker network specifically.

#### The process of creating a pod

When a user creates a Pod using `kubectl`, the API Server validates the request and stores the Pod object in etcd. The Scheduler watches the API Server for unscheduled Pods, selects a suitable Node, and updates the scheduling information through the API Server. The kubelet on the selected Node detects the newly assigned Pod and instructs the container runtime to start its containers, while the CNI configures its network. Finally, the kubelet reports the Pod's actual state back to the API Server, which persists it in etcd. All these components communicate asynchronously through the API Server rather than directly with each other.

#### Life Management of pod

Kubernetes provides two container lifecycle hooks: postStart and preStop. The postStart hook is triggered immediately after a container is created, but there is no guarantee that it executes before or after the container's main process (command). The preStop hook is executed before the container receives its termination signal (normally SIGTERM), allowing it to perform cleanup tasks or gracefully shut down. The execution time of preStop counts toward terminationGracePeriodSeconds. If the grace period expires and the container is still running, Kubernetes forcibly terminates it with SIGKILL.

pod by default use always, you can make it OnFailure or Never.

If you are trying to use your self-hosted registry, be sure to have CA certificate on every worker node.
