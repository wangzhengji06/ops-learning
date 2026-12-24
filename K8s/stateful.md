# Stateful Service

Like Mysql and Redis, if the previous visit add a record to database, then your next visit would expect something different.

Another scenario is read and write split. Of course you cannot deploy the mysql database as deployment.

Similarity with Deployment: can create multiple replicas of pod. Deployment pod name is deployment + hash + random text.
but stateful service's pod is statefulset<index>

Pod name:
<pod_name>.<headless service_name>.<namespace>.svc.cluster.local
SVC name:
<service_name>.<namespace>.svc.cluster.local

every pod has its order of creation and deletion, 0 -> 1 -> 2, and during deletion it is 2 -> 1 -> 0

Deployment share one pv, pvc. each pod in statefulset has independent pv and pvc.
something like

```
mysql-0 pvc-0
mysql-1 pvc-1
mysql-2 pvc-2
```

## Rolling update

```yaml
updateStrategy:
  rollingUpdate:
    partition: 2
```

Here it means only pod >= 2 will be updated.

And if you want to undo, it is the same as the deployment, `kubectl rollout undo sts myapp`

## Headless service

The idea of stateful set is that each pod has its own network identity.

We cannot call each other with cluster ip, like master mysql pod is trying to do sync with a mysql replica pod, they cannot call each other with clusterip, so we create headless service so that they can call each other by the DNS name.

only statefulset needs to declare which headless service is providing the network identity for it.

That is exactly the reason why we need coreDNS. When you are using deployment, you do not need DNS because accesing whatever node has no difference. But for stateful set, you need the exact pod to access.

A normal ClusterIP Service resolves to a virtual IP address, and traffic sent to that address is load-balanced across backend Pods. A headless Service resolves directly to the IP addresses of the backend Pods, leaving endpoint selection to the client.

## Stateful Service to create Mysql Source replica

Let's do some mental model.

We can use stateful, headless, coredns.

Read: mysql-read.default.svc.cluster.local
Write: mysql-0.mysql.default.svc.cluster.local

### StatefulSet — MySQL Replication

#### Architecture

- One primary (`mysql-0`) and two replicas (`mysql-1`, `mysql-2`).
- StatefulSet provides stable identities, persistent storage, and ordered deployment (`OrderedReady`).
- MySQL replication is implemented by initialization scripts and MySQL itself.

#### Service Discovery

| Endpoint        | Purpose                                                                    |
| --------------- | -------------------------------------------------------------------------- |
| `mysql`         | Headless Service resolving to individual Pod IPs                           |
| `mysql-0.mysql` | Direct access to the primary for writes                                    |
| `mysql-read`    | ClusterIP Service distributing read connections across all ready instances |

#### Container Responsibilities

| Container     | Type    | Responsibility                           |
| ------------- | ------- | ---------------------------------------- |
| `init-mysql`  | Init    | Generate instance-specific configuration |
| `clone-mysql` | Init    | Clone existing database files            |
| `mysql`       | Main    | Run the MySQL server                     |
| `xtrabackup`  | Sidecar | Initialize replication and serve backups |

Init containers run sequentially, followed by regular containers running concurrently.

#### Configuration Management

All Pods share the same template and ConfigMap but generate different configurations based on their ordinal indices.

1. Mount the ConfigMap containing `primary.cnf` and `replica.cnf`.
2. Extract the ordinal index from `$HOSTNAME`.
3. Generate a unique `server-id = 100 + ordinal`.
4. Copy the appropriate configuration into an `emptyDir`.
5. Mount the same `emptyDir` at `/etc/mysql/conf.d` in the MySQL container.

**Pattern:** ConfigMap → Init Container → emptyDir → Application Container.

An `emptyDir` provides writable storage shared across containers within the same Pod, allowing initialization scripts to customize read-only ConfigMap contents.

#### Data Replication

- **Initial full backup:** Each new replica clones data from its immediate predecessor through port `3307`, reducing load on the primary.
- **Continuous replication:** All replicas consume binary logs directly from `mysql-0.mysql` through port `3306`.
- **Pod recreation:** Existing data on persistent storage allows initialization to skip cloning.

#### Storage

| Volume    | Purpose                        | Lifetime                           |
| --------- | ------------------------------ | ---------------------------------- |
| ConfigMap | Shared configuration templates | Independent of Pods                |
| emptyDir  | Generated configuration        | Pod lifetime                       |
| PVC       | Individual database storage    | Survives Pod recreation by default |

`volumeClaimTemplates` automatically provisions a dedicated PVC for each Pod.

#### Health Checks

- **Liveness Probe:** Checks whether MySQL is alive using `mysqladmin ping`.
- **Readiness Probe:** Checks whether MySQL can execute SQL queries using `SELECT 1`.

#### Limitations

- No automatic primary failover.
- Readiness probes verify query availability, not replication health.
- Asynchronous replication may produce stale reads.
- ConfigMap updates require Pod recreation to regenerate configuration in this design.

> **Key takeaway:** StatefulSet manages instance identity, storage, and lifecycle. Application-specific logic manages replication, roles, and data consistency.

## Customer Resource Definition

We can use CRDS to create new resource. We also need a controller for that resource.

So in the future, if we want to use something like mysql, redis, kafka, we use the CRD.

The package for the set of resources for specific service, we call it operator.

## operator

1. Install operator to generate the CRD and controller 2.
2. Write expectation about your demand
3. apply the expectation yaml file, the controller will do the heavy lifting for you
