# Notes API
[![CI](https://github.com/a-elef93/notes-api/actions/workflows/ci.yml/badge.svg)](https://github.com/a-elef93/notes-api/actions/workflows/ci.yml)
[![Security scan](https://github.com/a-elef93/notes-api/actions/workflows/security.yml/badge.svg)](https://github.com/a-elef93/notes-api/actions/workflows/security.yml)

A simple REST API for creating and reading notes, built with **Flask** and **Redis** and containerized with **Docker Compose**.

## Features

- REST API built with Python and Flask
- Notes stored in a Redis list, persisted across restarts with a named Docker volume
- Containerized with Docker and Docker Compose
- Configuration through environment variables (`REDIS_HOST`)
- Automated tests with pytest
- Security scanning in CI with Trivy

## Tech Stack

Python · Flask · Redis · Docker · Docker Compose · GitHub Actions

## Architecture

```
Client ──HTTP──> Flask API (port 5000) ──> Redis (redis_data volume)
```

## Getting Started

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

Notes are stored in the `redis_data` volume, so they persist after `docker compose down`. Use `docker compose down -v` to delete the data as well.

## API Usage

Base URL: `http://localhost:5000`

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/notes` | Create a note (JSON body with a `text` field) |
| `GET`  | `/notes` | List all notes |

Create a note:

```bash
curl -X POST http://localhost:5000/notes \
  -H "Content-Type: application/json" \
  -d '{"text": "My first note"}'
```

Response (`201 Created`):

```json
{"message": "saved"}
```

If `text` is missing or empty, the API returns `400 Bad Request`:

```json
{"error": "text is required"}
```

List notes:

```bash
curl http://localhost:5000/notes
```

Response (`200 OK`):

```json
{"notes": ["My first note"]}
```

## Configuration

| Variable     | Description       | Default |
|--------------|-------------------|---------|
| `REDIS_HOST` | Hostname of Redis | `redis` |

## Tests

```bash
pip install -r requirements.txt pytest
pytest
```

## Security

- **Trivy** scans dependencies, secrets and Dockerfile misconfigurations on every push (GitHub Actions).
- **GitHub Advanced Security**: secret scanning with push protection, Dependabot alerts and CodeQL code scanning are enabled.
- Vulnerable dependencies flagged by Dependabot are reviewed and updated.

## Author

Anastasios Eleftheriadis · [GitHub](https://github.com/a-elef93) · [LinkedIn](https://www.linkedin.com/in/anastasios-eleftheriadis-43a153414)
