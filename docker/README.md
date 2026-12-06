# Docker

Docker packages applications/dependencies into images and runs containers using the host kernel.

## Learning Structure
- [DAY 1 — Architecture: Daemon, Images, Containers and Namespaces](DAY%201%20-%20Docker%20Architecture%20Daemon%20Images%20Containers%20and%20Namespaces.md)
- [DAY 2 — Dockerfile Layers, Cache and Multi-stage Builds](DAY%202%20-%20Dockerfile%20Layers%20Cache%20and%20Multi-stage%20Builds.md)
- [DAY 3 — Networking: Bridge, Host, DNS and Port Mapping](DAY%203%20-%20Docker%20Networking%20Bridge%20Host%20DNS%20and%20Port%20Mapping.md)
- [DAY 4 — Volumes, Bind Mounts and Persistence](DAY%204%20-%20Docker%20Volumes%20Bind%20Mounts%20and%20Persistence.md)
- [DAY 5 — Docker Compose for Multi-Service Environments](DAY%205%20-%20Docker%20Compose%20for%20Multi-service%20Environments.md)
- [DAY 6 — Container Resource Limits and Runtime Troubleshooting](DAY%206%20-%20Container%20Resource%20Limits%20and%20Runtime%20Troubleshooting.md)
- [Hands-on Labs](LABS.md)
- [Interview Questions](INTERVIEW%20QUESTIONS.md)

## Study sequence
1. Inspect Docker client/daemon, image/container lifecycle and Linux isolation.
2. Build images, observe cache invalidation and use multi-stage builds.
3. Trace container DNS, bridge networking, host publishing and listener failures.
4. Persist data with named volumes/bind mounts; inspect mounts and test recovery.
5. Define multi-service stacks with Compose; inspect service DNS, health, configuration and volume lifecycle.
6. Set CPU, memory and PID boundaries; diagnose runtime failures using stats, inspect, events, kernel logs and application evidence.

Use docker build/run/inspect/logs/exec, Compose, resource controls and Linux host diagnostics. Verify behavior after every change. Never run destructive prune or unbounded stress commands on hosts containing data or shared workloads.
