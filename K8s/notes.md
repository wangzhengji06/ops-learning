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

CRI, CNI, CSI -> Used to expand k8s functionality. CRI is the inteface for running container. For example, dockershim to connect to docker containers. But after v1.24, k8s directly use cri-contaoinerd.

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
