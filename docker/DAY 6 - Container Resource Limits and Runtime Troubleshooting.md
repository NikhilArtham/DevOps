# DAY 6 — Container Resource Limits and Runtime Troubleshooting

## 1. Why resource limits matter

A container is a group of processes sharing the host kernel. Namespaces isolate views of resources; cgroups account for and control resource consumption. A container can still compete with other workloads for host CPU, memory, process IDs and I/O.

Without sensible limits, one memory leak or CPU-heavy workload can degrade the host and neighboring containers. Limits are guardrails, not a substitute for capacity planning and application tuning.

**Core mental model**
- CPU limit: caps how much CPU time a container can consume.
- CPU shares/weight: relative priority when CPU is contended; not a hard CPU cap.
- Memory limit: maximum memory the container can use before the kernel may invoke OOM handling.
- Memory reservation: a soft expectation/pressure hint in supported runtimes; not the same as a hard cap.
- PID limit: caps the number of processes/tasks in the container's cgroup.
- Runtime diagnosis: compare configured limits, live usage, process behavior, kernel/runtime events and application logs.

## 2. Inspect the host before changing limits

Run on a Linux Docker host:

~~~bash
docker version
docker info
uname -r
free -h
nproc
df -h
df -i
uptime
docker stats
docker ps
~~~

What these tell you:
- `docker info`: runtime, storage driver, cgroup driver/version and host capacity.
- `free -h`: host memory and swap view; do not assume host free memory is available to every constrained container.
- `nproc`: CPUs visible to the command; compare with Docker CPU configuration.
- `df -h` and `df -i`: disk blocks and inode exhaustion. A container can fail because the host filesystem is full even when CPU/memory look healthy.
- `docker stats`: live per-container CPU, memory, network and block I/O view. It is a snapshot/stream, not a historical monitoring system.

Check cgroup version and mount:

~~~bash
stat -fc %T /sys/fs/cgroup
findmnt -t cgroup,cgroup2
~~~

On cgroup v2, the unified hierarchy commonly appears as `cgroup2fs`. Paths and available controller files vary by host/runtime. Do not hardcode a cgroup path from another machine.

## 3. Configure Docker resource limits

### CPU controls

~~~bash
docker run -d --name cpu-demo --cpus="1.5" --cpuset-cpus="0-2" --cpu-shares=512 nginx:stable
docker inspect cpu-demo --format '{{.HostConfig.NanoCpus}} {{.HostConfig.CpusetCpus}} {{.HostConfig.CpuShares}}'
docker stats cpu-demo
~~~

- `--cpus=1.5`: hard quota equivalent to up to 1.5 CPU cores over the scheduler's quota period.
- `--cpuset-cpus=0-2`: restricts execution to logical CPUs 0, 1 and 2. It does not mean three full cores if a tighter CPU quota is also configured.
- `--cpu-shares=512`: relative CPU weight under contention. It is not a reservation and does not cap usage when spare CPU is available.
- `--cpu-quota` and `--cpu-period`: lower-level quota controls; prefer `--cpus` unless you need explicit quota tuning.

### Memory controls

~~~bash
docker run -d --name memory-demo --memory="256m" --memory-reservation="192m" --memory-swap="384m" nginx:stable
docker inspect memory-demo --format 'Memory={{.HostConfig.Memory}} MemoryReservation={{.HostConfig.MemoryReservation}} MemorySwap={{.HostConfig.MemorySwap}}'
docker stats memory-demo
~~~

Important semantics:
- `--memory=256m`: hard memory limit for the container.
- `--memory-reservation=192m`: soft reservation/pressure threshold where supported; it is not a guaranteed allocation and must be lower than the hard limit.
- `--memory-swap=384m`: total memory plus swap allowance, not 384 MiB of swap in addition to 256 MiB RAM. With a 256 MiB memory limit, 384 MiB total allows up to roughly 128 MiB swap, subject to host swap availability/configuration.
- If `--memory-swap` equals `--memory`, the container has no additional swap allowance.
- Runtime and host kernel configuration affect swap behavior. Verify actual host swap and Docker support instead of assuming swap is enabled.

Avoid casually setting `--oom-kill-disable`. Disabling OOM killing without a safe memory boundary can put the host at risk. A container memory limit does not guarantee the process will fail gracefully; the kernel may kill a process.

### PID and other limits

~~~bash
docker run -d --name pid-demo --pids-limit=100 nginx:stable
docker inspect pid-demo --format '{{.HostConfig.PidsLimit}}'
docker exec pid-demo sh -c 'ps -e'
~~~

- `--pids-limit=100`: limits tasks/processes in the container cgroup and helps reduce fork bombs or runaway worker creation.
- `--ulimit nofile=1024:2048`: sets a process resource limit such as open file descriptors; choose values based on application requirements.
- Disk I/O controls such as `--device-read-bps` and `--device-write-bps` are device-specific and depend on storage/cgroup support. They are not general filesystem quotas.

Remove lab containers when finished:

~~~bash
docker rm -f cpu-demo memory-demo pid-demo
~~~

## 4. Configure limits in Docker Compose

For a local Compose service, use resource fields supported by the installed Compose implementation. Example:

~~~yaml
services:
  api:
    image: nginx:stable
    cpus: 1.0
    mem_limit: 512m
    mem_reservation: 256m
    pids_limit: 200
~~~

Validate the rendered configuration and inspect the created container:

~~~bash
docker compose config
docker compose up -d
docker compose ps
docker inspect "$(docker compose ps -q api)" --format '{{json .HostConfig}}'
docker stats
~~~

Compose deploy resource declarations have a history of being interpreted differently by standalone Compose and Swarm-oriented workflows. Do not assume a `deploy.resources` limit is enforced by every runtime/version. Check the installed Compose version, rendered config and actual container HostConfig. For Swarm services, use the Swarm service resource model and verify the deployed service.

## 5. Runtime troubleshooting commands

Start with evidence; do not increase limits just because a container restarted.

~~~bash
docker ps -a
docker stats --no-stream
docker logs --tail=200 CONTAINER
docker logs --since=15m CONTAINER
docker inspect CONTAINER
docker inspect CONTAINER --format 'Status={{.State.Status}} Exit={{.State.ExitCode}} OOMKilled={{.State.OOMKilled}} Error={{.State.Error}} RestartCount={{.RestartCount}}'
docker inspect CONTAINER --format '{{json .HostConfig}}'
docker top CONTAINER
docker events --since=30m
~~~

Interpretation:
- `OOMKilled=true` is strong evidence that Docker recorded an OOM kill for the container.
- Exit code 137 commonly means the process received SIGKILL (128 + signal 9). It can be caused by OOM, but also by a manual/forced kill or another supervisor. **137 alone does not prove OOM.**
- Exit code 143 commonly corresponds to SIGTERM (128 + signal 15), often during a graceful stop, but confirm events and orchestration context.
- Restart count increasing means the container is repeatedly restarting; inspect its previous logs and restart policy.
- A container can be `running` while the application is unhealthy or unresponsive.

On a Linux host, inspect kernel OOM messages where permissions and logging configuration allow:

~~~bash
sudo journalctl -k --since "30 minutes ago" | grep -i -E 'oom|out of memory|killed process'
sudo dmesg -T | grep -i -E 'oom|out of memory|killed process'
~~~

Check the process and filesystem inside the container:

~~~bash
docker exec CONTAINER sh
ps
free -m
df -h
df -i
ulimit -a
~~~

Minimal images may not contain `ps`, `top`, `free`, `curl` or a shell. Use `docker top`, inspect, logs, host tools or a trusted ephemeral debug container/image rather than installing random packages in production.

## 6. Realistic failure scenario — API container is OOM-killed

**Incident:** After a traffic increase, an API container becomes unavailable and restarts. Users see intermittent 5xx errors. The container has a 256 MiB memory limit.

### Step 1 — Establish symptoms

~~~bash
docker ps -a
docker stats --no-stream
docker inspect api --format 'Status={{.State.Status}} Exit={{.State.ExitCode}} OOMKilled={{.State.OOMKilled}} RestartCount={{.RestartCount}}'
docker logs --tail=200 api
~~~

Suppose inspection reports `OOMKilled=true`, the restart count is increasing, and memory usage had been close to the 256 MiB cap. This supports a memory-limit failure; preserve timestamps and logs for the incident record.

### Step 2 — Correlate host evidence

~~~bash
sudo journalctl -k --since "30 minutes ago" | grep -i -E 'oom|killed process'
docker events --since=30m
~~~

Look for the kernel's OOM record and Docker die/restart events. If kernel logs are unavailable, do not claim the cause is proven from exit code 137 alone.

### Step 3 — Find the consuming process

~~~bash
docker top api
docker exec api sh -c 'ps -eo pid,ppid,rss,comm --sort=-rss | head'
~~~

If the container is restarting too quickly to exec into, inspect during a stable window, use a debug build in a reproduction environment, or add application-level memory metrics/profiling. Check for unbounded caches, large in-memory payloads, excessive worker counts, leaks and traffic spikes.

### Step 4 — Apply a controlled mitigation

In a disposable/reproduction environment, increase the memory cap to a value supported by host capacity, for example 512 MiB, and observe under representative load. Do not blindly double every production limit: check total host capacity, concurrent replicas, sidecars and safety headroom first.

Also tune the application: cap worker concurrency, bound caches/queues, stream large payloads and fix leaks. Add alerts for sustained memory usage and restart/OOM events.

### Step 5 — Verify recovery

~~~bash
docker inspect api --format 'OOMKilled={{.State.OOMKilled}} RestartCount={{.RestartCount}}'
docker stats --no-stream
docker logs --since=10m api
curl -fsS http://127.0.0.1:8080/health
~~~

Run a load test representative of peak traffic. Confirm stable memory below the configured limit, no new OOM events, successful health checks and acceptable latency. A higher limit that only delays the next OOM is not a root-cause fix.

**Incident lesson:** distinguish detection, evidence, mitigation, root cause and verification. Never treat exit 137 as automatic proof of OOM.

## 7. Common runtime failure patterns

| Symptom | What to check | Likely direction |
|---|---|---|
| OOMKilled / repeated restarts | State.OOMKilled, memory stats, kernel logs | Memory cap, leak, concurrency, host pressure |
| High CPU / slow requests | docker stats, process list, CPU quota | Hot loop, too many workers, CPU throttling |
| Cannot create process | PIDs limit, process tree, ulimit | Fork/worker explosion or PID exhaustion |
| Container exits immediately | ps -a, logs, inspect State | Entrypoint error, config, missing dependency |
| Running but unhealthy | health status, healthcheck logs, app logs | App readiness/dependency failure |
| Writes fail | df -h, df -i, mount permissions | Disk/inode exhaustion or read-only/permission issue |
| Intermittent I/O latency | block I/O stats, host disk metrics | Storage saturation or device throttling |

## 8. Kubernetes and AWS concepts you may encounter

These are related platform concepts; Docker flags do not configure them.

- **Kubernetes Pod resources:** container `resources.requests.cpu/memory` influence scheduling; `resources.limits.cpu/memory` constrain runtime usage. CPU limit pressure typically appears as throttling; exceeding a memory limit can result in OOMKilled. Use `kubectl describe pod`, `kubectl top pod` and `kubectl logs --previous`.
- **Kubernetes QoS:** Guaranteed, Burstable and BestEffort depend on requests/limits for all containers in a Pod. QoS influences eviction behavior under node pressure; it does not mean Guaranteed workloads can never fail.
- **Amazon ECS task definitions:** task-level CPU/memory and container-level memory settings differ by launch type. For EC2 launch type, container `memory` is a hard limit and `memoryReservation` is a soft reservation. Fargate requires supported task-level CPU/memory combinations; validate the chosen platform's current constraints.
- **ECS diagnosis:** inspect task stopped reason, container exit code/reason, service events, CloudWatch metrics/logs and host/container insights where enabled.

## 9. Production checklist and mistakes

1. Set limits based on measured baseline and peak load, not guesswork.
2. Leave host capacity for the OS, Docker daemon, monitoring agents and other workloads.
3. Set CPU, memory and PID limits intentionally; validate actual runtime configuration.
4. Alert on sustained memory pressure, CPU throttling, restarts, OOM kills and disk/inode pressure.
5. Use application metrics/profiling to find leaks and unbounded concurrency.
6. Keep health checks meaningful; running is not the same as ready.
7. Test graceful shutdown and ensure the application handles SIGTERM.
8. Do not disable OOM killing as a quick fix.
9. Do not infer OOM from exit 137 alone.
10. Record the change, load-test it and verify recovery after mitigation.

## Interview mental model

**Limits define the container's resource boundary; stats show current pressure; inspect and events establish runtime state; kernel logs can confirm OOM activity; application metrics identify why consumption grew. Mitigate safely, fix the workload, then verify under load.**
