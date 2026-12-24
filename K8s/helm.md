# Helm

Helm is just K8s's usage to manage tar.gz file that manages the yaml file for a certain service setting, like redis, mysql, wordpress, etc.

Helm is like a project management tool, when it roll back it roll back everything inside the project.

## Chart

chart is package unit, Helm-v2 is of client-server architecture. Helm-client directly connects to kube-apiserver. The helm-server is abandoned.

It creates an instance, you can put instance in different namespace for different project.

## mysql

Helm allows you to create mysql replicas using one command. Very powerful...

## chart structure

chart.yaml -> explanation about the helm package, like what version it is...

values.yaml -> define the values for jinja2 template

templates -> the most important folder that defines different kinds of services

## The creation for helm

```bash
helm create myapp-chart # Create the helm folder
```

## Common Object

Self information

```
.Release.Name
.Release.Namespace
.Release.Revision
.Release.Service
.Release.IsInstall
.Release.IsUpgrade
```

Chart
Used to get Chart.yaml's information

Values
Used to get Values.md's information

## Grammar

Functionname1 Functionname 2 obj
or
obj | Functionname1 | Functionname2

To be honest it works just like nix

Has if else end

Has nix's like `with `

## Update and ROllback

Helm allow you to update and rollback

```bash
helm upgrade myweb ./myweb-chart \
  -n demo \
  --set deployment.image=nginx \
  --set deployment.imageTag=1.27-alpine
```

```bash
helm rollback -n demo myweb 1
```
