# DAY 4 — Docker Volumes, Bind Mounts and Persistence

## Storage options
- **Writable layer:** ephemeral, tied to container lifecycle.
- **Named volume:** Docker-managed and independent of a container; common default for persistent data.
- **Bind mount:** maps a specific host path; useful for development/config but coupled to host paths/permissions.
- **tmpfs:** temporary memory-backed storage; not persistent after stop/removal.

## Named volume lab
~~~bash
docker volume create app-data
docker run -d --name data-demo -v app-data:/data alpine:3.20 sh -c 'echo persistent > /data/value.txt && sleep 3600'
docker exec data-demo cat /data/value.txt
docker rm -f data-demo
docker run --rm -v app-data:/data alpine:3.20 cat /data/value.txt
docker volume inspect app-data
~~~
Replacement container reads marker because volume outlives first container.

## Bind mount lab
~~~bash
mkdir -p ./site
echo "hello from host" > ./site/index.html
docker run -d --name site-demo -p 127.0.0.1:8082:80 \
  --mount type=bind,src="$(pwd)/site",dst=/usr/share/nginx/html,readonly \
  nginx:stable
curl http://127.0.0.1:8082
~~~
readonly prevents container writes. Bind mounts depend on host path and permissions.

## Inspect mounts
~~~bash
docker inspect --format '{{json .Mounts}}' site-demo
docker volume ls
docker volume inspect app-data
~~~
Record source, destination, mode and type. Avoid broad host paths and Docker socket mounts.

## Deliberate failure
Write marker to volume, remove container without removing volume, read from replacement, then run without volume and compare. Point bind mount to incorrect host path and inspect behavior/logs. Never run docker volume prune or docker system prune --volumes on hosts with needed data.

## Backup and troubleshooting
A volume is persistence, not backup. Back up application-consistent data; database dumps/snapshots need consistency, encryption, retention and restore tests. Cannot write → compare container UID/GID and host ownership. Data missing → check writable layer vs mounted volume. Wrong content → inspect source/destination. Missing volume → check Docker context/host. Disk full → inspect data-root, layers, logs and volumes.

## Production
Use named volumes for persistent data, intentional bind mounts, read-only mounts where possible, explicit backup/restore and disk monitoring. Test restores, not only backup creation.

## Interview mental model
**Writable layer belongs to container; named volume belongs to Docker storage lifecycle; bind mount maps a host path. Persistence is not backup.**