# Docker Interview Questions

## DAY 1 — Architecture
### 1. Image vs container?
<details><summary>Answer</summary>
Image is a layered template; container is runtime instance with config and writable layer.
</details>
### 2. What does daemon do?
<details><summary>Answer</summary>
Manages images, containers, networks and volumes and processes client API requests.
</details>
### 3. What are namespaces?
<details><summary>Answer</summary>
Isolate resource views such as PID, network, mounts, hostname and IPC. Containers share host kernel.
</details>
### 4. Namespaces vs cgroups?
<details><summary>Answer</summary>
Namespaces isolate what processes see; cgroups account for/limit CPU and memory.
</details>
### 5. Writable layer?
<details><summary>Answer</summary>
Per-container filesystem layer above image. It disappears when container is removed.
</details>

## DAY 2 — Dockerfile/build
### 6. Image layer?
<details><summary>Answer</summary>
Filesystem change associated with build instructions; compatible layers can be shared and cached.
</details>
### 7. Improve cache?
<details><summary>Answer</summary>
Copy stable dependency manifests first, install dependencies, then copy source. Keep context small.
</details>
### 8. Multi-stage build?
<details><summary>Answer</summary>
Build in one stage and copy only runtime requirements/output into final stage, excluding compilers.
</details>
### 9. Why .dockerignore?
<details><summary>Answer</summary>
Excludes irrelevant/sensitive files from context; not a secret-management system.
</details>
### 10. Why avoid secrets in ARG/ENV?
<details><summary>Answer</summary>
Values can appear in metadata/history/layers. Use build secrets and runtime injection.
</details>

## DAY 3 — Networking
### 11. User-defined bridge?
<details><summary>Answer</summary>
Bridge network whose containers can generally resolve one another by name through Docker DNS.
</details>
### 12. Meaning of -p 8080:80?
<details><summary>Answer</summary>
Publishes host 8080 and forwards to container 80; they are separate endpoints.
</details>
### 13. Does EXPOSE publish port?
<details><summary>Answer</summary>
No. It documents expected container port; runtime publishing uses -p.
</details>
### 14. Container name DNS?
<details><summary>Answer</summary>
Docker embedded DNS resolves containers attached to same user-defined network. Not public DNS.
</details>
### 15. Troubleshoot unreachable port?
<details><summary>Answer</summary>
Check name, route, host mapping, container port, listener and firewall using docker port/inspect/logs, ss, ip route and curl.
</details>

## DAY 4 — Storage
### 16. Writable layer on removal?
<details><summary>Answer</summary>
Removed with container. Persist required data in volume or intentional bind mount.
</details>
### 17. Named volume?
<details><summary>Answer</summary>
Docker-managed storage independent of a particular container.
</details>
### 18. Bind mount?
<details><summary>Answer</summary>
Maps host path into container; useful for shared files but couples to host path and permissions.
</details>
### 19. Is volume a backup?
<details><summary>Answer</summary>
No. It persists across container replacement but can be deleted/corrupted/lost with host. Back up and test restore.
</details>
### 20. Why cannot container write mount?
<details><summary>Answer</summary>
Container UID/GID may lack host path/volume permissions. Inspect ownership, mount mode, user and security controls.
</details>

## DAY 5 — Docker Compose
### 21. What problem does Docker Compose solve?
<details><summary>Answer</summary>
It defines and manages a multi-container application using one declarative YAML file: services, builds/images, networks, volumes, environment and health checks. It is commonly used for local and single-host environments.
</details>
### 22. Service vs container in Compose?
<details><summary>Answer</summary>
A service is the desired configuration in the Compose model; one or more containers can be created for that service. A container is a runtime instance.
</details>
### 23. How do containers discover one another?
<details><summary>Answer</summary>
Services attached to the same Compose network can use service names as DNS names and connect to the destination container port. For example, API connects to redis:6379, not localhost:6379.
</details>
### 24. What is the difference between ports and expose?
<details><summary>Answer</summary>
ports publishes a container port on the host (host-to-container mapping). expose documents/makes a port available for inter-container communication without publishing it to the host.
</details>
### 25. Does depends_on guarantee an application is ready?
<details><summary>Answer</summary>
Not by itself. Short-form depends_on controls startup order, not readiness. Use a healthcheck and condition: service_healthy where supported, and implement application retries for transient dependency failures.
</details>
### 26. What does docker compose down remove?
<details><summary>Answer</summary>
It stops and removes project containers and networks. Named volumes are retained by default. docker compose down -v also removes project named and anonymous volumes and can destroy persistent data.
</details>
### 27. What is the difference between .env and env_file?
<details><summary>Answer</summary>
The project .env file commonly supplies values for Compose-file interpolation. env_file injects variables into a service container environment. Protect both; neither is a complete secrets-management solution.
</details>
### 28. How do you troubleshoot an API that cannot connect to Redis?
<details><summary>Answer</summary>
Check Compose service status and health, API/Redis logs, shared network membership, service DNS name, Redis container port, application environment and whether Redis is actually ready. Do not use localhost from the API container.
</details>
### 29. What is the purpose of a Compose healthcheck?
<details><summary>Answer</summary>
It reports whether a service passes a configured health test. A running container can still be unhealthy or not ready to serve requests. Health checks should test meaningful service behavior.
</details>
### 30. Is Docker Compose a replacement for Kubernetes?
<details><summary>Answer</summary>
No. Compose is useful for defining and running multi-container applications, commonly on one host. Kubernetes provides a broader multi-node orchestration platform with scheduling, controllers and cluster-level capabilities.
</details>

## DAY 6 — Resource limits and runtime troubleshooting
### 31. Why should containers have resource limits?
<details><summary>Answer</summary>
Limits prevent one workload from consuming unbounded host resources and degrading neighboring workloads. They must be based on measured demand and host capacity; limits that are too low can cause throttling or OOM kills.
</details>
### 32. What is the difference between Docker CPU shares and --cpus?
<details><summary>Answer</summary>
--cpus sets a hard CPU quota (for example, 1.5 CPU). --cpu-shares is a relative weight used when CPU is contended; it is not a hard cap and does not reserve CPU.
</details>
### 33. What does --memory-swap mean?
<details><summary>Answer</summary>
It sets the total memory plus swap allowance, not swap in addition to RAM. For example, --memory=256m and --memory-swap=384m allows up to roughly 128m swap, subject to host/kernel support.
</details>
### 34. What does docker stats show?
<details><summary>Answer</summary>
A live view of per-container CPU, memory, network and block I/O usage. It is useful for immediate diagnosis but is not historical monitoring or an explanation of application behavior.
</details>
### 35. Does exit code 137 prove the container was OOM-killed?
<details><summary>Answer</summary>
No. 137 commonly means SIGKILL (128 + 9), which can result from OOM but also from a forced/manual kill or another supervisor. Check State.OOMKilled, Docker events and host kernel logs.
</details>
### 36. How do you confirm a Docker OOM kill?
<details><summary>Answer</summary>
Inspect .State.OOMKilled and exit state, correlate Docker events and timestamps, inspect host kernel logs for OOM-killer records, and compare memory usage with the configured cgroup limit.
</details>
### 37. What is the purpose of --pids-limit?
<details><summary>Answer</summary>
It caps the number of tasks/processes in the container cgroup. It can reduce the impact of fork bombs or runaway worker creation, but an overly low value can prevent legitimate child processes from starting.
</details>
### 38. How do you troubleshoot a high-CPU container?
<details><summary>Answer</summary>
Compare docker stats with CPU quota/configuration, inspect processes with docker top or ps, check application logs and profiling, and look for hot loops or excessive concurrency. Determine whether the workload is CPU-bound or being throttled before changing limits.
</details>
### 39. What is the difference between a memory limit and a memory reservation?
<details><summary>Answer</summary>
A memory limit is the hard upper boundary enforced by the runtime/kernel. A reservation is a softer pressure-related setting where supported; it does not guarantee that memory will be allocated to the container.
</details>
### 40. A container is running but the application is unavailable. What do you check?
<details><summary>Answer</summary>
Check health status, application logs, listener/bind address, dependencies, DNS/network, resource pressure and process state. Running only means the container's main process is alive; it does not prove the service is ready.
</details>
### 41. What is CPU throttling?
<details><summary>Answer</summary>
When a container reaches its CPU quota, the scheduler limits its CPU time until the next quota period. The process may remain running but experience latency. Inspect CPU configuration and throttling metrics where available.
</details>
### 42. What Kubernetes objects/settings are analogous to Docker resource limits?
<details><summary>Answer</summary>
Kubernetes container resources.requests and resources.limits in a Pod spec. Requests influence scheduling; CPU limits can cause throttling and memory-limit breaches can cause OOMKilled. Diagnose with kubectl describe pod, kubectl top pod and kubectl logs --previous.
</details>
### 43. How would you investigate a production OOM incident?
<details><summary>Answer</summary>
Establish the timeline and user impact; inspect State.OOMKilled, restart count, stats, Docker events and kernel logs; identify the consuming process and application behavior; mitigate with a measured capacity/concurrency change; then load-test and verify stable memory, health and latency. Do not assume exit 137 alone proves OOM.
</details>
