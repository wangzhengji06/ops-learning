# Config Management

Instead of putting config inside pod, we put them inside etcd, and make it an api resource called configmap. When we want to change config, we directly modify the configmap. This is good because many pods can share one configmap. We can mdoify one configmap and influence all the pods.

# ConfigMap

Two situations: 1.environment variable 2. Config File
So the config map you defined will enedup either become the file or the envrionment variable inside the pod.

Configmap is in key-value pair format.

`kubectl create configmap NAME [--from-file] [--from-literal]`

Or you can use the following less frequent command

```bash
kubectl create configmap cm-test2 --from-env-file=conf.d/env
kubectl create configmap pod-test-config --fromliteral=host="127.0.0.1" --from-literal=port="8888"
```

How do we use ConfigMap?

1. Use it to define environment variable
   `pod.spec.containers.env` and set name, value etc.
   Or you can use `pod.spec.containers.env.valueFrom.configMapKeyRef` with name, key, optional

2. Use it as config file, by importing it with the volume
   Or you can s

There is something bad about configmap used as env. It does not dynamic update! Even if you change the configmap, it will not take effect in the pod that is using it.

But why does volume can have dynamic update? Becuase it is essentially a double linked file.

You usally dont want to exec into the container and reload the service by yourself, you usually just delete and rebuild.

# Secret

1. generic
2. tls: used to save tls/ssl relateed private secret
3. docker-registry: used to be able to pull image from self-hosted docker registry, because it might need user and password

```bash
kubectl create secret generic secret-mysql-root --from-literal=username=root --from-literal=password=123456
```

to be honest, secret is just using base64, it is not that secure...

## tls

`kubectl create secret tls secret-nginx-ssl --cert=nginxcerts/www.wang.org.crt --key=nginx-certs/www.wang.org.key`

When you updatel, for example crt and key for website, you do it quick, generate new secret, and the volume that your pod use for password would get updated also.

## docker-registry

` kubectl create secret docker-registry NAME --docker-username=user --docker-password=password --docker-email=email [--docker-server=string] [--from-file=[key=]source]`
Even if you add this file, you still need tls sedtting right to connect https to registry.

Also you need to run `systemctl restart docker`

# Downward api

Used to convey host's information into pod, either by env or volume mount.

# Projected

Normally we cannot mount mutiple things inside one folder, but projected allows this.

You need to names the sources though.
