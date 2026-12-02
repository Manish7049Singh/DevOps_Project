# Block 1: Express App and Dockerfile

This project implements Block 1 of an end-to-end CI/CD lab. It provides a small Express API, automated Jest/Supertest tests, a production Docker image, and a Docker Compose setup.

## Technologies

- Node.js 26
- Express
- Jest
- Supertest
- Docker and Docker Compose
- Git

## Project structure

```text
cicd-project/
  app/
    src/
      app.js
      server.js
    tests/
      app.test.js
    Dockerfile
    .dockerignore
    package.json
    package-lock.json
  infra/
  k8s/
  .github/
    workflows/
  docker-compose.yml
  .gitignore
  NOTES.md
  README.md
```

## Prerequisites

- Node.js 26 or newer
- npm
- Docker
- Docker Compose
- Git

## Local installation

```sh
cd app
npm install
npm test
npm start
```

The app listens on `0.0.0.0:3000`.

## Running tests

```sh
cd app
npm test
```

## Docker build

```sh
cd app
docker build -t cicd-demo-app:local .
docker images cicd-demo-app
```

The image copies dependency manifests before application source code to maximize Docker layer caching.

## Docker Compose

From the repository root:

```sh
docker compose up --build -d
docker compose ps
```

Stop the stack:

```sh
docker compose down
```

## API endpoints

| Method | Path | Success response |
| --- | --- | --- |
| GET | `/` | `{"message":"Hello from the CI/CD demo","version":"dev"}` locally or `APP_VERSION` when set |
| GET | `/health` | `{"status":"ok"}` |

Example requests:

```sh
curl -i http://localhost:3000/
curl -i http://localhost:3000/health
```

## Health check and non-root verification

Docker Compose uses Node's built-in `fetch` API for its health check.

```sh
docker compose ps
docker compose exec app whoami
docker compose exec app id
docker compose logs app
```

`whoami` must print `node`, and `id` must not have UID 0.

## Troubleshooting

- If port 3000 is occupied, stop the existing process or change the left side of the Compose port mapping.
- If `npm ci` fails, verify that `package.json` and `package-lock.json` are synchronized.
- If the server cannot be reached, verify that `server.js` binds to `0.0.0.0`, not localhost.
- If the health check stays unhealthy, inspect `docker compose logs app`.
- If Docker is unavailable, start Docker Desktop or verify Docker daemon permissions.
