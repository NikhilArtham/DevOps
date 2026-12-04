# DAY 1 — Docker Architecture: Daemon, Images, Containers and Namespaces

## Architecture
- **Docker CLI:** sends API requests to the Engine.
- **Docker daemon (dockerd):** manages images, containers, networks and volumes.
- **Runtime:** creates/runs container processes.
- **Image:** layered reusable template.
- **Container:** runtime instance with configuration and writable layer.
- **Registry:** stores and distributes images.

A container is not a lightweight VM; it shares the host kernel while process, network and filesystem views are isolated.

## Core commands
~~~bash
docker version
docker info
docker images
docker pull nginx:stable
docker run -d --name web-lab -p 8080:80 nginx:stable
docker ps
docker ps -a
docker inspect web-lab
docker logs web-lab
docker exec -it web-lab sh
docker stop web-lab
docker rm web-lab
~~~
-d detached; --name gives stable name; -p maps host port 8080 to container port 80; -it opens interactive terminal; inspect shows config/state; exec runs a process in an existing container. Verify with curl -I http://localhost:8080.

## Image versus container
Image is the template; container adds runtime config and writable layer. Removing container normally leaves image. Writable-layer data disappears with container. Avoid mutable latest tags; pin production images by digest where reproducibility matters.

## Linux isolation
Namespaces isolate views of processes (PID), network (NET), mounts (MNT), hostname (UTS), IPC and users (USER). cgroups account for/limit CPU and memory. Capabilities split root privileges; seccomp filters syscalls; AppArmor/SELinux add mandatory access controls. Namespaces isolate views; cgroups control resources.

## Inspect runtime
~~~bash
docker inspect --format '{{.State.Status}} {{.State.Pid}}' web-lab
docker top web-lab
docker stats --no-stream web-lab
docker diff web-lab
docker image inspect nginx:stable
~~~

## Deliberate failure and troubleshooting
Use an occupied host port or invalid mapping. Inspect daemon error, ss -lntp, docker ps -a, logs and inspect. CLI cannot connect → daemon/socket/context/DOCKER_HOST. Pull fails → DNS/network/auth/tag. Container exits → logs/exit code/entrypoint. Port unreachable → mapping/listener/firewall. OOM → memory limit/host pressure.

## Production
Use minimal trusted images, pin versions, scan, run non-root, drop capabilities, set resource limits, use read-only filesystems where possible and avoid privileged mode. Docker socket access is effectively host-level control.

## Interview mental model
**CLI requests; daemon manages; image is template; container is runtime instance. Namespaces isolate views; cgroups control resources.**