## Service Find

Service use Label selector to find the pod, so that it can maintain the address of those related pods.

When you create a service, it will automatically create endpoint resource. service is like the server, endpoint is like the upstream, if we use nginx as analogy.

We usually name our service so that the we can access through ip or name. K8s will automatically do the dns resolution.

Endpoint allows us to track the pods related to each service, but each time even just one pod is updated, the whole endpoint is updated and will propogate to other nodes.

Therefore, the K8s release a new version called Endpoint Slice, which contains only part of the pods.

## Service Work Mode

1. proxy mode
   Pod -> Kernel Space (with iptables rule) -> Kube-Proxy go check the endpoint etc and send request to pod

2. netfilter
   Pod -> Kernel Space(netfilter) -> pod
   Kube-proxy writes rule to iptables, but the transfer does not go through kube proxy.

There is disadvatage though, iptables is O(n), the more the rules the more time it takes.

3. ipvs
   Use ipvs instead of iptables. Use Hash algorithm. so the time complexity is O(1).

4. eBPF
   Relatively new. Can directly edit forward and load balancing at the kernel level. Use Cilium. You dont even need KubeProxy. high performance.
   A new architecture is k8s + containered + cilium + kubevip

5. Envoy / lstio
   Use sidecar to do the load balancing and ip forward.

kubeproxy is inside the config map though. View it as nginx.conf

## Traffic type

1. East - West : traffice inside cluster ClusterIP
2. North - South: Outside Cluster and Inside cluster Node(outside to inside), LoadBalancer(outside to inside), ExternalName(inside to outside)

## Create service

```bash
kubectl create service clusterip myapp --tcp=<port>:<targetport>
```

But this grammar is really bad, it force the label to also be myapp

```bash
kubectl expose deployment myapp --port 99 --protocol=TCP --target-port 80 --name m67Service --type=ClusterIP
```

## Web

Host subnet, pod subnet, service subnet, cannot overlap.

It is worth noting that the ClusterIP creates the vip that exists only in iptables, nat.

## Nodeport

```bash
kubectl create svc nodeport yourapp --tcp 88:80
```

it will assign you the an port address on worker node. And you can work either worker node, even if the pod is not deployed there.
It creates the iptable rule on every node behind the scene.

Nodeport is very convenient, and it also uses nat under the scene, so you cannot see the port being listen using `ss -nutlp` because it is kernel level nat forward!

The exposed port can be fixed!

Also in fact, Nodeport is like ClueterIP + Port

### external traffic policy

Cluster -> every node has that iptable rule SNAT+DNAT
Local -> only the nodes where pod is actually deployed only DNAT

## LoadBalancer

A LoadBalancer Service provides a single external access point and distributes incoming traffic across nodes or directly to backend Pods, depending on its implementation.

```bash
kubectl create svc loadbalancer myapp --tcp 60:88
```

But you need OpenELB and MetaELB plugin to allows the installation.

Weird? where is that vip address applied? Actually still in ip table! We can use arp cache to check ip vs mac address. it actually change for the node where pod is deployed if you are using local mode. Otherwise it will chose whatever worker node for vip if you are using cluster mode, because you are doing full NAT anyway.

internalTrafficPolicy controls endpoint selection for ClusterIP traffic, while externalTrafficPolicy controls endpoint selection for externally originated traffic entering through NodePort or LoadBalancer IPs. When you set the externalTrafficPolicy to be local, then you do not get the load balancing.

## External name

Used for communication from inside cluster to outside cluster.

```bash
kubectl create service externalname mysvc --external-name www.baidu.com
```

it will create a svc that allows you to connect frrom within pod.

## svc domain

`svc_name.namespace.svc.cluster.local` Who resovles this domain name? the k8s has a dnscore.

## Sticky session

The idea is that based on client ip address, within a given period of time, it will send to the same pod.

```yaml
sessionAffinity: ClientIP
sessionAffinityConfig:
  clientIP:
    timeoutSeconds: 10800
```

## ipvs mode

Modify the config map

```yaml
apiVersion: kubeproxy.config.Kubernetes.io/v1alpha1
kind: KubeProxyConfiguration
featureGates:
  SupportIPVSProxyMode: true
mode: ipvs
```

And you also need to delete all the kubelet pod so that it can restart.

Or you can use `kubectl rollout restart daemonset -n kube-system kube-proxy`

## dns core

We have two nodes for dns service. Both pods store the information inside etcd.

The whole process: Pod -> /etc/resolve.conf 10.96.0.10 -> kube-system/kube-dns -> kube-system/endpoint -> coredns pod 1 pod 2 -> api server -> etcd

What if it is something like www.google.com? it will hand it over to the node for the dns pod and use its outside resovle.conf

The problem here now is, the coredns can handle the domain resolution insdie the cluster. But what about the outside inner dns for the company?

```yaml
   forward <域名> <转发至外部DNS的地址> { #转发配置，如果集群内部无法解析,交由宿主机文
件或外部DNS的IP解析
       max_concurrent 最大连接配置
       except 排除的域名
   }
    #示例：转发域名解析至集群外的DNS服务器
   forward . 10.0.0.10 10.0.0.20 {
   prefer_udp    #优先使用UDP
   }
   forward wang.org 10.0.0.200 {
   prefer_udp    #优先使用UDP，多个forward谁在前谁优先生效
   }
```

Another way is directly add the related host information to the yaml file

```yaml

hosts {
       192.168.10.100 www.example.com
       10.0.0.101 gitlab.wang.org nfs.wang.org
       10.0.0.102 jenkins.wang.org
       10.0.0.100 harbor.wang.org
       fallthrough #注意:此为必选项,如果查询的域名没有在 hosts块中里找到，那么就将这个 DNS
请求给配置文件中下一个插件去处理
   }

```

### **Kubernetes DNS Policies**

| `dnsPolicy`               | Description                                                                                              |
| ------------------------- | -------------------------------------------------------------------------------------------------------- |
| `ClusterFirst`            | Uses CoreDNS for internal domains and forwards external queries to upstream DNS servers. Default policy. |
| `Default`                 | Inherits DNS configuration from the host Node.                                                           |
| `ClusterFirstWithHostNet` | Uses cluster DNS even when `hostNetwork: true`.                                                          |
| `None`                    | Ignores Kubernetes DNS defaults and uses custom `dnsConfig`.                                             |

**Note:** `ClusterFirst`, not `Default`, is the default DNS policy.

Essentially, `dnsPolicy` determines how kubelet configures the Pod's `/etc/resolv.conf`.

## Headless Service

Just mean the service without cluster ip. Externalname is headless service.

Normal service:
client -> myapp.default.svc.cluter.local -> coredns -> 10.110.29.25 -> mysvc endpoint -> Pod

Normal service use cluster ip.

Headless service:
client -> myapp.default.svc.cluter.local -> mysvc endpoint -> Pod

But headless service directly call pod ip address, thus might storing cache. THis is bad becuase it might interefere with the load balancing ability.
