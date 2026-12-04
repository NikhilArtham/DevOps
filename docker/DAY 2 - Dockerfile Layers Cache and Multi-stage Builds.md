# DAY 2 — Dockerfile Layers, Cache and Multi-stage Builds

## Layers and cache
Filesystem-changing Dockerfile instructions generally contribute layers. Cache reuse depends on instructions and relevant inputs. Changes in early layers can invalidate later layers. Copy stable dependency manifests before frequently changing source.

## Example Dockerfile
~~~dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 8000
CMD ["python", "-m", "http.server", "8000"]
~~~
Teaching example only. Build/inspect:
~~~bash
docker build --progress=plain -t demo-app:dev .
docker image history demo-app:dev
docker image inspect demo-app:dev
docker run --rm -p 8000:8000 demo-app:dev
~~~

## Build context and .dockerignore
The build context is the files sent to builder. Exclude .git, .env, *.pem, *.key, caches, node_modules and dist where appropriate. Never rely on .dockerignore as the only secret control. Do not put secrets in context or image layers; use approved build secret mechanisms.

## Multi-stage example
~~~dockerfile
FROM golang:1.23 AS build
WORKDIR /src
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 go build -o /out/app .

FROM gcr.io/distroless/static-debian12:nonroot
COPY --from=build /out/app /app
USER nonroot:nonroot
ENTRYPOINT ["/app"]
~~~
Final stage excludes compiler/source unless copied. Verify runtime/base version against application requirements.

## Cache verification
Build twice unchanged, then change only source and rebuild. Observe cache. --no-cache disables normal layer cache reuse but does not guarantee fully reproducible external dependency resolution.

## Deliberate failure
COPY a nonexistent file and build with --progress=plain. Identify failing instruction/context. Restore file. Then use invalid package name and distinguish context/COPY failure from dependency installation failure.

## Common mistakes / production
Copying all source before dependency manifests; including secrets in context; leaving package caches; mutable base tags; shipping compilers; assuming small image means secure; ignoring PID 1/signal behavior. Use trusted pinned bases, multi-stage, non-root runtime, minimal packages, locked dependencies and scanning. Promote the same tested digest. Never bake credentials into ARG/ENV/source.

## Interview mental model
**Cache depends on instructions and inputs; copy stable dependencies before frequently changing source. Multi-stage separates build tools from runtime.**