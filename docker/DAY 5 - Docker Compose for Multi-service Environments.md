# DAY 5 — Docker Compose for Multi-Service Environments

## 1. What Compose solves

A real application often needs multiple containers: an API, a database/cache, a reverse proxy, and supporting services. Docker Compose defines these services, networks, volumes, build settings, environment and health checks in one YAML file.

- **Service:** desired configuration for a container or group of containers.
- **Container:** running instance created for a service.
- **Network:** service-to-service communication boundary.
- **Volume:** persistent storage managed outside a container lifecycle.
- **Compose project:** resources grouped under one project name.

Compose is an orchestration tool for a single Docker host / development environment; it is not a replacement for Kubernetes or a multi-host scheduler.

## 2. Example project

Create this directory:

~~~text
compose-lab/
├── compose.yaml
├── api/
│   ├── Dockerfile
│   ├── requirements.txt
│   └── app.py
└── .env
~~~

### api/requirements.txt

~~~text
flask
redis
~~~

For a reproducible production build, pin reviewed dependency versions and use a lock/constraints file. The unpinned list here keeps the first lab short.

### api/app.py

~~~python
import os
from flask import Flask, jsonify
from redis import Redis

app = Flask(__name__)
cache = Redis(
    host=os.getenv("REDIS_HOST", "redis"),
    port=int(os.getenv("REDIS_PORT", "6379")),
    decode_responses=True,
    socket_connect_timeout=2,
)

@app.get("/")
def home():
    count = cache.incr("visits")
    return jsonify(message="Compose API is running", visits=count)

@app.get("/health")
def health():
    cache.ping()
    return jsonify(status="healthy"), 200

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
~~~

### api/Dockerfile

~~~dockerfile
FROM python:3.12-slim
WORKDIR /app
ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app.py .
RUN useradd --create-home --uid 10001 appuser
USER appuser
EXPOSE 5000
CMD ["python", "app.py"]
~~~

### compose.yaml

~~~yaml
services:
  api:
    build:
      context: ./api
    ports:
      - "127.0.0.1:5000:5000"
    environment:
      REDIS_HOST: redis
      REDIS_PORT: "6379"
    depends_on:
      redis:
        condition: service_healthy
    healthcheck:
      test:
        - CMD
        - python
        - -c
        - "import urllib.request; urllib.request.urlopen('http://127.0.0.1:5000/health', timeout=2)"
      interval: 10s
      timeout: 3s
      retries: 3
      start_period: 5s
    restart: unless-stopped

  redis:
    image: redis:7-alpine
    command: ["redis-server", "--appendonly", "yes"]
    volumes:
      - redis-data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 3s
      retries: 5
    restart: unless-stopped

volumes:
  redis-data:
~~~

Compose automatically creates a project-scoped default network. The API reaches Redis using the service name redis and its container port 6379. Do not use localhost from the API container to reach Redis: localhost means the API container itself.

The API port is published only on host loopback (127.0.0.1). Redis has no published host port; only services on the Compose network need to reach it.

## 3. Run and inspect

Run from the project directory:

~~~bash
docker compose version
docker compose config
docker compose config --services
docker compose build
docker compose up -d
docker compose ps
docker compose ps --all
docker compose logs --tail=100
docker compose logs -f api
curl http://127.0.0.1:5000/
curl http://127.0.0.1:5000/
curl http://127.0.0.1:5000/health
~~~

Expected: API responds with JSON; the visits counter increments; health endpoint returns success. Redis stores the counter in redis-data.

Inspect service/container state:

~~~bash
docker compose images
docker compose top
docker compose exec api sh
docker compose exec redis redis-cli ping
docker compose exec redis redis-cli get visits
docker inspect "$(docker compose ps -q api)"
docker inspect "$(docker compose ps -q redis)"
docker volume ls
docker volume inspect compose-lab_redis-data
~~~

Compose project names can differ, so use docker volume ls / docker volume inspect to confirm the actual generated volume name instead of assuming it.

Useful command distinctions:
- docker compose up -d: create/start services in background.
- docker compose up -d --build: build images before starting/updating.
- docker compose down: stop/remove project containers and networks; named volumes remain.
- docker compose down -v: also removes project named and anonymous volumes; destructive to persisted data.
- docker compose restart: restart existing containers; does not rebuild changed images or recreate changed configuration.
- docker compose logs -f api: stream logs for one service.
- docker compose exec api sh: run a command in a running service container.
- docker compose run --rm api <command>: start a one-off container for a command.

## 4. Idempotency / repeatability check

1. Run docker compose up -d --build.
2. Call the API twice and note visits increments.
3. Run docker compose up -d again without changing configuration.
4. Check docker compose ps and docker compose logs; services should remain healthy and Compose should not needlessly recreate unchanged containers.
5. Run docker compose exec redis redis-cli get visits to confirm data remains.

Compose is declarative, but do not equate it with Ansible's task-level changed=0 output. Repeating up should converge on the declared service configuration; application state such as the visit counter is expected to change when requests are made.

## 5. Deliberate failure: break service discovery

Change REDIS_HOST from redis to redis-wrong in the API service, then run:

~~~bash
docker compose up -d --build
docker compose ps
docker compose logs --tail=100 api
docker compose exec api python -c "import socket; socket.gethostbyname('redis-wrong')"
~~~

Expected: API cannot resolve/connect to Redis; health checks fail or API requests return an error. Identify the failing dependency from logs and DNS lookup. Restore REDIS_HOST to redis, run docker compose up -d --build, then verify /health and the root endpoint.

Alternative failure: change the API host mapping to a port already occupied on the host. Compose will report a bind/address-in-use error. Use ss -lntp to identify the listener; do not randomly kill an unknown process.

## 6. Compose configuration concepts

- **build:** build an image from a Dockerfile/context.
- **image:** use a registry/local image instead of building.
- **ports:** publish host-to-container ports; use loopback binding when public exposure is not intended.
- **expose:** document/internal service port; it does not publish to the host.
- **environment / env_file:** inject runtime environment values. Protect env files and exclude them from source control.
- **depends_on:** controls dependency startup order. A short-form dependency does not mean the application is ready; use healthcheck plus condition: service_healthy where supported.
- **healthcheck:** tests application/service health; distinguish process running from service ready.
- **volumes:** persist data beyond container replacement.
- **networks:** isolate and connect service groups.
- **restart:** defines restart behavior; it is not a substitute for health checks or application resilience.
- **profiles:** enable optional services such as debug tools only when requested.

## 7. Environment and secrets

Compose can interpolate variables from the shell and a project .env file. An env_file entry injects variables into a container. These are related but not identical mechanisms.

Example .env for non-secret configuration:

~~~dotenv
API_PORT=5000
REDIS_IMAGE=redis:7-alpine
~~~

Use the Compose interpolation expression ${API_PORT:-5000} for a default. Do not commit real .env files; add them to .gitignore and provide a safe .env.example. Avoid placing passwords/tokens directly in compose.yaml, image layers, command arguments or logs. For production secrets, use an approved secrets manager or platform secret mechanism and restrict access. Compose secrets support depends on the Compose/runtime deployment context; do not assume local file-backed secrets provide the same isolation as a managed orchestrator.

## 8. Troubleshooting decision tree

- YAML/config error → docker compose config; check indentation, interpolation and types.
- Image build failure → inspect failing Dockerfile instruction and build context.
- Container exits → docker compose ps --all and docker compose logs SERVICE.
- API cannot reach Redis → service DNS name, shared network, container port, Redis health and app configuration.
- Host cannot reach API → published host IP/port, host listener, firewall and API binding to 0.0.0.0 inside container.
- Dependency starts but is not ready → healthcheck and depends_on condition; application should still retry transient dependency failures.
- Data disappears → verify named volume mount and avoid down -v / volume prune.
- Port already allocated → inspect ss -lntp and adjust host-side port.
- Permission denied on volume → inspect container UID/GID and mount ownership.

## 9. Production practices and common mistakes

1. Pin image tags/digests and dependency versions; avoid floating latest.
2. Use small trusted images, non-root users, resource limits and read-only filesystems where compatible.
3. Publish only required ports; keep databases and caches private to internal networks.
4. Add health checks, startup retries, graceful shutdown and meaningful logs.
5. Persist state in explicit volumes and test backup/restore.
6. Keep secrets out of Git, images, logs and artifacts.
7. Use profiles for optional local tools; keep production and development overrides clear.
8. Do not assume depends_on alone guarantees readiness or high availability.
9. Understand that docker compose down -v deletes project data volumes.
10. For multi-host production orchestration, evaluate a platform designed for that requirement.

## Interview mental model

**Compose file = desired multi-service application topology. Services are connected by project networks, discover each other by service name, and persist data through volumes. up converges the stack; health checks indicate readiness; down removes containers/network, while down -v also deletes volumes.**