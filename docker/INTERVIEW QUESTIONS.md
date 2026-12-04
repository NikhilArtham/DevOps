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