# Docker Hands-on Labs

Use a disposable Linux host. Never prune volumes/images containing needed data.

## Lab 1 — Architecture/lifecycle
Run docker version/info; pull nginx:stable; inspect image; run named container with port; inspect/logs/exec; stop/remove; verify image remains.
**Expected:** Explain CLI/daemon, image/container and lifecycle.

## Lab 2 — Dockerfile/cache
Build small image with dependency manifests before source. Build twice unchanged, change source and rebuild, inspect cache. Create multi-stage build and compare runtime contents. Exclude .env using .dockerignore; never use real secrets.
**Expected:** Explain cache invalidation and build/runtime separation.

## Lab 3 — Networking
Create user-defined bridge; start two containers and resolve one by name; publish HTTP service to loopback; deliberately map wrong container port and diagnose with docker port/inspect/ss/logs; attach client to different network.
**Expected:** Separate DNS, internal port, host publishing, listener and firewall.

## Lab 4 — Persistence
Create named volume and marker; remove container and read marker from replacement; repeat without volume; create bind mount and edit host file; inspect mounts; design backup/restore without destructive prune.
**Expected:** Explain writable layer, named volume, bind mount and backup distinction.

## Lab 5 — Compose multi-service stack
1. Build the API + Redis project from DAY 5.
2. Validate with docker compose config; start with docker compose up -d --build.
3. Inspect docker compose ps, logs, top, images and docker inspect.
4. Call API twice; confirm counter increments and Redis stores the value.
5. Repeat docker compose up -d; verify services remain healthy and named volume retains data.
6. Change REDIS_HOST to a wrong service name; diagnose with logs and DNS lookup; restore it.
7. Stop with docker compose down; start again and verify Redis data persists. Only in a disposable lab, test down -v and confirm it deletes the named volume.
**Expected:** Explain service DNS, dependency readiness, port publishing, health checks, project network and volume lifecycle.

## Lab 6 — Compose configuration and failure isolation
1. Deliberately occupy the host API port; identify bind failure with ss -lntp.
2. Break the API health endpoint or Redis health check; inspect health state and logs.
3. Compare depends_on short form with condition: service_healthy.
4. Move a non-secret port value to .env and verify docker compose config interpolation.
5. Verify .env is ignored by Git and no secrets appear in logs or image history.
**Expected:** Separate configuration, startup order, readiness, runtime health and secret exposure.

## Lab 7 — CPU, memory and PID limits
1. Record host capacity with nproc, free -h and docker info.
2. Run a disposable container with --cpus=0.5, --memory=128m and --pids-limit=64. Inspect HostConfig and observe docker stats.
3. Compare --cpu-shares behavior conceptually with --cpus: shares are a relative weight under contention; cpus is a hard quota.
4. Run a controlled CPU workload in a disposable container and observe throttling/latency. Stop it after the observation.
5. Run a memory stress workload only in a disposable environment with a strict cap and sufficient host headroom. Inspect State.OOMKilled, ExitCode, events and kernel logs. Do not run an unbounded stress test on a shared host.
6. Set an intentionally low PID limit in a disposable container and observe process creation failure; remove the test container.
**Expected:** Explain hard vs soft controls, CPU quota vs shares, memory+swap semantics, PID caps and safe test boundaries.

## Lab 8 — Runtime incident investigation
1. Start a disposable API/container with a conservative memory limit and a health check.
2. Generate a controlled load that approaches the cap; capture docker stats and timestamps.
3. If it is OOM-killed, inspect State.OOMKilled, ExitCode, RestartCount, docker events and host kernel logs. Do not use exit 137 alone as proof.
4. Inspect process RSS/concurrency and application logs. Identify whether the cause is a leak, unbounded cache, large payload or excessive workers.
5. Apply a measured limit/concurrency change in the lab, rerun representative load and verify health, latency and stable memory.
**Expected:** Present an incident timeline: symptom → evidence → cause → mitigation → verification. Never conduct stress testing on a production/shared host.

## Safety
Use disposable containers/non-sensitive data. Never mount Docker socket into untrusted containers, avoid privileged containers and broad host mounts, do not prune volumes on shared hosts, and test application-consistent restores.
