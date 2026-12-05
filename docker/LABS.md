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

## Safety
Use disposable containers/non-sensitive data. Never mount Docker socket into untrusted containers, avoid privileged containers and broad host mounts, do not prune volumes on shared hosts, and test application-consistent restores.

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
