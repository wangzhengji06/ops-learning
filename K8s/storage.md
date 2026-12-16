# Type

In tree and out tree.
kubenetes also use volume to manage the storage.

# EmptyDir

Kind of like docker named volume.
EmptyDir is automatically created and you dont need to assign a location for it. However it does not guarantee data persistence.

Why do we need it then? to share data for different containers inside the pod. The containers inside pod share network, uts, ipc, but they do not share the file.

A typical use is to run the log collector in the same pod and send it to elastic search.

# hostPath

Kind of like docker bind mount. After the pod was redeployed to other node, it loses its config. Usually pair together with daemonset.

HostPath has type. An empty string means no check would be done. A DirectoryOrCreate means it will create directory for you. Directory just means path must already exist. FileOrCreate means must be a file and will create. File means must be existing file.

It is useful when you are trying to mount the timezone file into the container. Also the file saved on the host is not going to be destroyed after the container is deleted.

# Network Shared Storage

## NFS

use a nfs mounted folder that allows cross pod storage persistence.

```bash
apt update && apt install nfs-server
```

Example:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: volumes-nfs
spec:
  nodeName: node1.wang.org
  volumes:
    - name: redisdatapath
      nfs:
        server: nfs.wang.org
        path: /nfsdata
  containers:
    - name: redis
      image: redis:6.2.5
      volumeMounts:
        - name: redisdatapath
          mountPath: /data
```

This allows no matter what node the pod is deployed to, it still has the persistent data. By it has performance issue.

# PV and PVC

Persistent volume clain: used to meet user requirement, like how large is the data, what is the property(read-only, write-only).
PV: define the practical storage realization, like what type: hostpath, nfs, how large, readonly or write only.

PVC and PV are pair-to-pair relationship, use K8s bonding.

PVC has namespace, while PV has no namespace. PVC has namespace because it is used together with pod.

Storage ways: DAS -> like hard disk NAS: netowrk SAN: storage block

## Access Mode

- ReadWriteOnce single node read write, does not support multi thread
- ReadOnlyMany Many pos readable
- ReadWriteMany Many pods read and write
- ReadWriteOncePod Volume can be read and write by only one pod

## Resource Management

- Retain: after PVC is deleted, the later deletion require human intervention
- Delete: After PVC is deleted, PV is also deleted.

We can patch so that the pv taht is in a weird state become available and bondable again using

```bash
kubectl patch pv pv-nfs-1 -p '{"metadata":{"finalizers":null}}'
```

Also the storageClass needs to be the same, so there are three requirements: size, access mode and storage class.

## Storage Class

For example, we want to make it such that gold can be bounded to gold, silver can be bounded to silver etc...

We have storage class name for that. storageClassName must be the same so that PV and PVC can be bounded.
By using subPath, container in one pod can mount to different subpath of the pv.

It can also enable the delay of bind between PV and PVC until a pod is created.

# Local Volume

Local Volume can designate how large the PV is compared to hostPath.

Which node is pod deployed to is determined by the node of the Loacl volume PV, whiel HostPAth is determined by Pod. Of course PV is better because SRE created the PV.

## Storage CLass(Dynamic) NFS as example

By using third-party provisioner, it allows us to automaitcally get pv when we declare pvc using the set storage class name.

The order is, we define the sc, and we define a pvc, and the pv is atuomatically created for us, then we define the pod to use that pvc.
When we delete, we delete pod, then delete pvc, then delete sc.
