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