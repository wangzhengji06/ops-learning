## Docker

Docker make use of namespace seperation.

Cgroups is used to control the resource computation.

## Docker server and client

Docker server runs a daemon service called dockerd. When docker client make request to it, docker daemon will do the heavy job of pulling etc.

## Container standard

OCI: the organzization that set the rule for container.

Runtime is where containers really run, it has low level and high level. Low level is like runc, and high level is like containerd. Docker uses both containerd and runc.

Docker will run following this order: client, engine, containerd, container-shim, runC, container.

## Running container

Normally people just use `docke run` as this single command incorporates both `docker create` and `docker start`. When doing `docker run`, the docker will first try to search for local images. If not exist, it will try to pull from remote repo. If still not, it will exit with error.

`docker run xxx --restart always ` here the restart always allow the container to be like enabled systemd service, automatically restart after server reboot.

A container actually responds to a `COMMAND`. If you want a container, after being run, without immediately exiting, you need to have a command that

1. Continuously Running
2. Must be at the front.

That is why system container will always immediately exit after being run. Bash command indeed does run continuously. But it is not taking the front.

So how do we make it not exit?

1. Add `it`, which means interactively.
2. Use -e to inject environment variable inside container.

## Getting inside Container

1. Use attach
2. Use exec -it

The good part about exec -it is that they are in fact different process
The attach however is attaching to the same process, so any command you run will show in another container.

After you exit from container, exec will make that container not exit automatically.

## Injecting environment variables inside container

```bash
docker run -it --env-file env.txt image_name sh
```

When docker is running inside the server, it is actually has ip address like `172.17.0.2`, which is only reachable via the same server. We need to do a DNAT for the client, so that it connects to the ip address of the server.

by using `-P` you ask the docker ro publish the service to random port.

You can check

```bash
iptables -vnL -t nat
```

And you will see that indeed it is adding a transport rule under the hood.

But this is not good, the port is random. We want to assign the port, so that it is determined.

```
-p xxx:xxx
```

By using `--add-host www.xxx.com:x.x.x.x` to modify the hostname file.

By using `--dns  x.x.x.x --dns x.x.x.x` . Or you can also directly change `/etc/docker/daemon.json` for all the docker dns settings.

Finally, what if you want to modify repo source? Use `docker cp /etc/apt/sources.list containerid:/etc/apt/sources.list`. Both directions are okay!

## Making docker container

There are two ways to export docker containers to localhost. `docker export` vs `docker save`. Docker export is not recommended because it will lose information like CMD, environment variables.

HOw do we build container?

1. docker commit -> turn container into image
2. docker build -> executing docker file

For example, nginx is by default built on debian, we can change it to use alpine. We can build from source. and then we commit and get the new image. The tricky part here is if we say something like `docker run .... /apps/nginx/sbin/nginx`, it will not run smoothly because this command by default runs in the background. You should use -g "daemon off;", this will force the process to run in the front end.

THe good thing is after you created the image, you can remove all the things that you only use to build, like `gcc`.

### The creation of Dockerfile

`docker build -t "myimage:$(date +%F)" .`

```dockerfile
FROM alpine:3.23.3
LABEL maintainer="xxx@.com" env=test class=m67
RUN sed -i "s#xxxx#xxxx#" /etc/apk/repositories && apk update && apk --no-cache add curl bash tzdata && ln -s /usr/share/zoneinfo/Asia/Shanghai /etc/localtime
# RUN ["apk","update"] # this is another form
ENV VERSION=1.0 TITLE=sre
RUN touch /$TITLE-$VERSION.log
```

`Shell` and `Shell` command use sh shell by default.

`RUN dd if=/dev/zero of=/file bs=1M count=100 && rm -f /file` You have to put these two inside the same layers, because if you do not save them in the same layer, it will be counted and in the end your image is still 100M larger.

This makes a principal: if you can make something inside one layer, make sure to do it.

Notice here that the `ENV` command will be used during the building of the image, but `-e` is used only after running the image as a container.

`COPY` only supports copying from host to container. _Notice that it only seems to support relative path that is inside the same directory as dockerfile._

`ADD` is like an ehnaced COPY. It supports remote url. It will also automatically unzip.

`CMD` is used to declare when image is run as container, what would be the command to run.

`ENTRYPOINT` techincally is the same as CMD when only one of them if there. But when both `CMD` and `ENTRYPOINT` are there, `CMD`'s content where be the parameter for entrypoint.

Something alwasy being done is use `entrypoint.sh` as the CMD. usually you will write something like `${PORT:-80}`. In fact, a very good pattern is

```BASH
ENTRYPOINT ["docker-entrypoint.sh"]
CMD ["/usr/local/nginx", "-g", "daemon off;"]
```

The trick here is to use exec "$@" $* to seperate cleanly, so that entry point only runs the start up and CMD is the actually command.

`docker run xxx cmd` can overwrite cmd, and `docker run --entry-point xxx` can overwrite entry point.

`VOLUME` keeps the data persistent under /var/lib/docker/volumes/<volume_id>/_data. Volume is binded to container, not image.

`EXPOSE` work with `-P` only, tells '-P' what file to look at.

### How to make minimal size image

`COPY --from=builder` the idea is that you use multpile build phases. We want to use some parent container that will run the compilation, and we directly copy the exectuable to alpline.

### How to have persistent data

1. Bind Mount `docker run -v /xxx/xxx/xxx or./host_folder:container_folder`
2. Volume `docker run -v`
3. tmpfs `--tmpfs` not really persistent, mount the file inside container onto memory.

## Docker Network Management

When the docker container is running, you can see those network that has name starting with `veth` on host.

You can see that docker0 is of type bridge. It means that it serves as a switch for docker containers. `ethtool -i docker0`

What does `veth` do? So in theory, the docker container network exists in different namespace, they are not supposed to be able to talk to each other.
When container started, it will create a `veth` net drive that spawn to be the pair for the netdrive inside container.

Now can host ping every container? yes! Because the bridge itself is in the same network as 172.0.0.1, and the bridge connects to all the veth, and all the veth si the pair for the netdrive inside the container.

You can use some method to change docker0's subnet.

### Connect to other container

`-link c1` means I want this container to be able to talk to c1 container.

If futher, you use `--link c1:"servera serverb"` it means that you can use alias to connect.

There are 5 modes of docker netowrk.

1. none
2. host
3. bridge
4. container-name

You can check using command like `docker network ls`.

#### Bridge Model

IT is worth noticing that in default bridge mode, docker container can actually ping the outside world. THis is because it does SNAT as use docker0 as gateway.

But the problem is they cannot connect from outside to a random docker container.

If you go inside the container and check `route -n` you will see that the next gateway is indeed docker0 bridge.

The linux kernel use nat to rewrite ip address and send to the eth0.

#### Host Model

`--network host` means directly use host's network instead of bridge.

Share the same eth0 as the host. This means that if you try to run two containers using the same port, it will have conflict.
The `-p` also means nothing in this mode.

#### none

Only leaves IO.... zero internet connection.

#### Contianer Model

Use another container's network.

#### Customized Model

We want the network to be seperated from each other.

Suppose that we have database, nginx, backend, that is using the exactly same config, the best thing to do is to completely use a seperate dabase, network etc...

But in essence, this mode is still bridge mode.

### Connect to Container on other host

By default, a Docker bridge is not directly connected to the host's physical network interface at Layer 2. However, containers can still communicate with external networks through IP forwarding and SNAT performed by the host's Linux kernel. The problem arises when containers on different hosts belong to the same IP subnet. In this case, the source container assumes that the destination is on the same local network and sends an ARP request instead of forwarding the packet to its default gateway. Since the two Docker bridges belong to separate broadcast domains, the ARP request cannot reach the destination container, and SNAT never takes place. One solution is to attach a physical or virtual network interface to each Docker bridge, thereby extending the Layer 2 broadcast domain across multiple hosts. Alternatively, cross-host container communication can be achieved through Layer 3 routing with distinct container subnets or overlay networking technologies such as VXLAN.

## Docker Compose

The main usage is `docker compose up`, `docker compose down`, `docker compose ps`.

Please use this website for yaml `https://www.composerize.com/`. Yep I hate writing yaml file.

You can define the subnet for network in docker-compose.yaml.

Docker compose also supports json.

## Harbor

Pretty good tool. Support bidrection replication. Support offline installation.

You can do two ways replication. For example you can set up 10.0.0.101 and 10.0.0.102 to replicate to each other based on event.

Remember to use its provided install.h to install, by default it is using docker compose.

You can acutally use nginx to set load balancing.

A problem here would be, when you are logging into the harbor load balancing nginx, it will fail due to not sticky session.

## Docker Resource Limitation
