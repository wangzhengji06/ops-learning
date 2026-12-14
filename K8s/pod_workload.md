## Software Architect

And you also need to delete all the kubelet pod so that it can restart.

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

#### Pod Health Check

The common api for health checks are:

- process health
- readiness
- liveness
- metrics
- tracing
- logs

startup probe only detects when the model is starting, if it starts successfully, the startup probe will no longer check. If it fails, the startup probe will delete and recreate container. Liveness Probe checks whether container is alive. If check failed, it will kill and restart. Readiness probe checks whether the container can work. If it fails, it will kick the pod out of the available list.

We can actually wait a while before starup probe goes checking. The same goes for other two probes, the first time you start those two probes, you should add some wait interval.

initialDelaySeconds: how long shoudl I wait before starting the probe. By default it is 0.
periodSeconds: frequency.
timeoutSeconds: how long should I wait for the probe's result.
successThreshold / failureThreshold: how many times should I get success/failure before I make sure it really succeeds/fails.

There are three ways to implement the probe: 1. EXEc 2. TCPSocket 3.HTTPGet (4. GPRC)

For example, if we want to detect whether nginx is alive, we can use 1. exec nginx killall -0 nginx 2. telnet xxx 3. httpget for the nginx web

#### Pod Resource Management

Like Docker, k8s can run container with resource management, but it uses 1m, which is 1/1000 cpu core ability.

Limit CPU only would make the program run slower. Limiting Memory could result in OOM. ALl the other things like nvidia.com/gpu belongs to the extended resource.

Request is the lower bound, limit is the upper bound. THe sum of request cannot exceed your machine's capability. It is preallocated, so it does not depend on run time situation.

```bash
kubectl top [pod]|[node]
```

If you want to use docker to check, then `docker stats xxx`.

Make sure to install metric-api.

request must be smaller than limit, otherwise the apply will not be successful. WHen out of usable resource, the status of the pod will be running.

Instead of setting memory limit for each pod, we can instead set the limit in the namespace. This will apply to all the pods inside namespace. But this is not very good in production.

#### Pod Safety

1. User Account

```yaml
runAsUser: 1001
runAsGroup: 1001
```

Even if that user and group does not exist, k8s will still allow it to run.

Also 0-1023 is perviledged port that can only be used by root, by k8s change the kernel sysctl so that you can use normal user owned process to a small number port.

2. capabilities

Kernel allows you to give normal user to have capabilties: like changing file ownership, manage network etc...

```yaml
pabilities:
  add: ["NET_ADMIN"]
  drop: ["CHOWN"]
```

Here we add the ability to work work iptables but drop the abilit of the root to change file ownership

3. sysctl

```yaml
securityContext:
   sysctls:
      - name: kernel.shm_rmid_forced
       value: "1"
```

Directly change the kernel parameters.

4. Priviledges

Make use of initcontainer to set priviledge, but you need to give priviledged to allow it to do crazy stuff

```yaml
initContainers:
  - name: set-sysctl
   image: registry.cn-beijing.aliyuncs.com/wangxiaochun/admin-box:v0.1
   command: ["sysctl","-w","vm.max_map_count=6666666"]
   security Context:   # Add priviledge
     privileged: true
```

#### Pod QOS

Memory Pripority from low to high
BestEffort / Burstable / Guaranteed

When you dont set request and limit, it is best effort.

When you set request and limit to be the same, it is guaranteed.

K8s will use this to determine what pod to delete when out of resource.

#### Pod Types

1. Multicontainer: 1)init, used to start main container and run once 2)sidecar, run at the same time as your main container runs
   sidecar is like a senior secretary, like controlling traffic, security control, log management etc...

Below the init container shares the same kernel as the main container, so this sets the routing policy in main container as well.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: pod-init-container
  namespace: default
spec:
  initContainers:
    - name: iptables-init
      image: docker.io/wangxiaochun/admin-box:v0.1
      imagePullPolicy: IfNotPresent
      # restartPolicy: Always
      command: ["/bin/sh", "-c"]
      args:
        [
          "iptables -t nat -A PREROUTING -p tcp --dport 8080 -j REDIRECT --to-ports 80",
        ]
      securityContext:
        capabilities:
          add:
            - NET_ADMIN
  containers:
    - name: demo
      image: docker.io/wangxiaochun/pod-test:v0.1
      imagePullPolicy: IfNotPresent
      ports:
        - name: http
          containerPort: 80
      securityContext:
        capabilities:
          add:
            - NET_ADMIN
```

And the sidecar goes like this, in which the envoy act as a reverse proxy. Notice here that the containers inside the same pod share the network namespace.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: sidecar-test
spec:
  containers:
    - name: proxy
      image: envoyproxy/envoy-alpine:v1.14.1
      command: ["sh", "-c", "sleep 5 && envoy -c /etc/envoy/envoy.yaml"]
      lifecycle:
        postStart:
          exec:
            command:
              - /bin/sh
              - -c
              - wget -O /etc/envoy/envoy.yaml http://www.wangxiaochun.com:8888/testdir/kubernetes/envoy.yaml
    - name: pod-test
      image: docker.io/wangxiaochun/pod-test:v0.1
      env:
        - name: HOST
          value: "127.0.0.1"
        - name: PORT
          value: "8080"
```

### Workload Resources

Deployment

Label can be used to divide functions

kubectl label

```bash
kubectl label node xxx labelxxx
kubectl label node nodeno class- #delete the label
--overwrite # overwrite the label
```

We can use `-l` to filter based on label.

#### Label selector

Very useful, we can use this to select node

```yaml

containers:
    - name: cuda-test
     image: "registry.k8s.io/cuda-vector-add:v0.1"
     resources:
       limits:
         nvidia.com/gpu: 1
 nodeSelector:
   accelerator: nvidia-tesla-p100
```

#### Replicasets

Make sure that the pod number matches user expectation.

template field is used to define what kind of pod we want.

replicasets support the `kubectl apply -f` to hot fix.

Or you can use

```bash
kubectl scale rs controller-replicaset-test --replicas 1
```

But the problem here is teh replicaset only recognize the tag selector, it does not care about the image version etc.

```bash
kubectl set image rs controllerxxx rs-test=pod-test:v0.3
```

So in general replicasets should not be directly used in production.

#### Deployment

Compred to rs, it has strategy. Deployment supports dynamic update, rollback, rolling release.

Deployment actually use replicaset to do the work for it. Replicaset is created based on the name of the hash of the deployment yaml.

This allows for roll back.

```
kubectl rollout undo deployment deployment-name --to-revision=x
```

##### Rolling update by deployment

Twp strateg: recreate / rolling update

Recreate will kill all exsiting pods before creating new ones.

Rolling update: Gradually scale down the old version and scale up the new versions.

maxSurge: the maximum number of pod that can be more than the expected

maxUnAvailable: how many pods can be unavailable at most

```bash
kubectl rollout status deployment deployment-rolling-update # What is the current rollout status
kubectl rollout resume deployment deployment-rolling-update && kubectl rollout pause deployment deployment-rolling-update # DO a quick update
```

A Deployment supports declarative and imperative updates to its Pod template. Changes to the Pod template trigger a rollout unless the Deployment is paused. The rollout strategy determines how existing Pods are replaced.

### Stateless and Stateful

Stateless:
HTTP / UDP

Stateful:
TCP

A good example is zabbix agent, we only want one agent deployed on every node. Exactly one. Can we use deployment? No.

#### DaemonSet

DaemonSet allows to deploy a pod on all (some) nodes with exactly one replica.

#### Jobs

Deployment and DaemonSet are used for application that needs to continue to run, but we have tasks that only need to be run a specific time point.

Once the job is done, the pod's status become completed.

```yaml
completions: 5
parallelism: 1
```

The above settings will start 5 pods, and it must be run one by one

#### CronJobs

Generate a job every time it needs to run. Each job can run on several pods.
