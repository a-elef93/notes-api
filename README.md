# Notes API

A simple REST API for creating and reading notes, built with **Flask** and **Redis**. The application is containerized with **Docker Compose** and can also be deployed to a local **Kubernetes** cluster (kind).

## Features

- REST API built with Python and Flask
- Notes stored in Redis, with data persisted across restarts
- Containerized with Docker and Docker Compose (persistent named volume)
- Kubernetes manifests: Deployment, Service, ConfigMap and PersistentVolumeClaim
- Configuration through environment variables (`REDIS_HOST`)

## Tech Stack

Python · Flask · Redis · Docker · Docker Compose · Kubernetes (kind) · GitHub Actions

## Architecture

```
Client ──HTTP──> Flask API ──> Redis
                                 │
                        Persistent volume
```

## Getting Started

### Run with Docker Compose

```bash
git clone https://github.com/a-elef93/notes-api.git
cd notes-api
docker compose up --build
```

The API is available at `http://localhost:5000`.

To stop the application:

```bash
docker compose down
```

Notes are stored in a named volume, so they persist after `docker compose down`. Use `docker compose down -v` to delete the data as well.

### Run on Kubernetes (kind)

```bash
kind create cluster
kubectl apply -f k8s/
kubectl get pods
kubectl port-forward service/notes-api 5000:5000
```

## API Usage

Create a note:

```bash
curl -X POST http://localhost:5000/notes \
  -H "Content-Type: application/json" \
  -d '{"text": "My first note"}'
```

List notes:

```bash
curl http://localhost:5000/notes
```

## Configuration

| Variable     | Description          | Default |
|--------------|----------------------|---------|
| `REDIS_HOST` | Hostname of Redis    | `redis` |

## Security

- **Trivy** scans dependencies, secrets and Dockerfile misconfigurations on every push and pull request (GitHub Actions).
- **GitHub Advanced Security**: secret scanning with push protection, Dependabot alerts and CodeQL code scanning are enabled.

## What I Learned

- Containerizing a multi-service application and persisting data with volumes
- Deploying to Kubernetes and debugging pod failures (e.g. `ImagePullBackOff`) with `kubectl`
- Separating configuration from code with environment variables and ConfigMaps

## Author

Anastasios Eleftheriadis · [GitHub](https://github.com/a-elef93) · [LinkedIn](https://www.linkedin.com/in/anastasios-eleftheriadis-43a153414)
