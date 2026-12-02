# Block 1 Notes

## Architecture answers

The PDF gives the overall CI/CD lab context but does not define specific job names or a concrete rollback policy. The following are architecture-level assumptions to confirm with the instructor:

1. GitHub-hosted runners should run non-sensitive validation and build jobs, such as tests and image builds that do not require private infrastructure access. A self-hosted runner should run deployment and cluster-facing jobs because it can have controlled network access and credentials for AWS/self-managed Kubernetes.
2. The Docker image should be retained in a container registry between CI and CD. The approved CI build should publish a versioned immutable tag and CD should deploy that exact tag.
3. A rollback should be triggered when the deployed image fails readiness/health checks or when the release validation or deployment job reports failure. CD should redeploy the last known-good immutable image tag.

## Docker notes

- A pinned `node:26.13.1-slim` tag makes builds repeatable and reduces the image surface compared with the full Node image.
- Package manifests are copied before source code so a source-only change can reuse the cached `npm ci` layer.
- `npm ci --omit=dev` installs exactly the locked dependency graph and excludes Jest and Supertest from the runtime image.
- `USER node` prevents application processes from running as root when the image is compromised.
- `.dockerignore` keeps host dependencies, secrets, tests, logs, and unnecessary documentation out of the build context.
- Docker caching is expected to reuse dependency layers until package manifests change. The source-copy layer and later layers must rebuild when source changes.

## Verification results

- Local Node.js version: 24.14.0 (workspace runtime); the project declares Node.js >=26 and Docker uses the Node 26 pinned slim image.
- npm test: 1 test suite passed with 3/3 tests passing.
- Docker image build: succeeded using `node:26.13.1-slim`.
- Docker caching verification: a second build showed `CACHED` for `WORKDIR`, `COPY package.json package-lock.json`, and `RUN npm ci --omit=dev`; the source `COPY` and final export rebuilt after the source message change.
- Docker image size: `365MB`.
- Docker Compose health: the `app` service reached `healthy` status and mapped port 3000.
- Endpoint verification: `/` returned HTTP 200 with the expected message and `APP_VERSION=local`; `/health` returned HTTP 200 with `{"status":"ok"}`.
- Container user and UID: `whoami` returned `node`; `id` returned `uid=1000(node) gid=1000(node) groups=1000(node)`.
