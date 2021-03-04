# forge-server

hosted backend: fastapi api, react dashboard, node worker, infra

## architecture

- **`api/`** — fastapi control-plane api
- **`dashboard/`** — react dashboard
- **`worker/`** — node background worker
- **`infra/`** — terraform + k8s

Each service is independently buildable; `docker-compose.yml` wires them
together for local dev.

## running locally

```
docker compose up --build
```

## layout

```
forge-server/
  api/
  dashboard/
  worker/
  infra/
  docker-compose.yml
  Makefile
```

