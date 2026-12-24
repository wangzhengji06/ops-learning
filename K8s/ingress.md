# Why do we need ingress

By default, kubernetes only have level 4 forward. Which means that it uses tcp for transforward. But if we want to do something like domain jumping etc, we need to use level 7 forward, so we have to choose something like ingress.

Kubernetes has ingress but not ingress controller.

Think about deployement controller vs deployment. Deployment controller is a software, while deployment itself is a resource that defines client's expectation.

The same goes for ingress, ingress controller is the software that let you achieve level 7 forward, while ingress defines the expectation for the user.

ingreeclass has no namespace while ingress has namespace

# Installation of ingress

Notice that if you want to install ingress by applying yaml, you need to install the load balancer related software beforehanded.

```bash
kubectl create ingress demo-ingress \
  --rule="www.wang.org/=pod-test1:80" \
  --class=nginx \
  -o yaml \
  --dry-run=client
```

client windows -> www.wang.org -> DNS -> 10.0.0.10(External IP) -> 10.0.0.101(EndPoint, the policy is local here) -> Nginx service and Ingress Rule (www.wang.org -> pod-test:80) -> svc pod-test -> endpoint pod-test -> pod

Notice that you can curl from the ip, but you cannot ping it...

# Domain handling

## Subdomain

To support subdomain, you only need to make rule=/*

## Same domain different url

```
kubectl create ingress demo-ingress1 --
rule="www.wang.org/v1=pod-test1:80" --rule="www.wang.org/v2=pod-test2:80" --
class=nginx  --annotation nginx.ingress.kubernetes.io/rewrite-target="/"
```

Also now it is not longer prefix, you must use prefixImplementation

## Mutiple Domain name

Nothing to say, just the same as one domain but you add another one...

# Https

When we are using nginx, we usually need to give the certificate chain: CA -> server -> ...

You need to manage the tls certificate and private key as kubernetes secret.

```bash
kubectl create secret tls tls-wang \
  --cert=./www.wang.org.crt \
  --key=./www.wang.org.key
```

Then you can create ingress as

```bash
kubectl create ingress tls-demo-ingress \
  --rule='www.wang.org/*=pod-test1:80,tls=tls-wang' \
  --class=nginx
```

# Software Publication using ingress

1. Blue green -> PRovide 1.0 and 2.0 at the same 13:40
2. GaryScale -> Pick small proportion for 2.0 and large for 1.0, and adjust the proportion gradually.

If you are doing canary, remember to do cookie and sticky session.

You can use different strategy, like by weight, by cookie, by header etc.
