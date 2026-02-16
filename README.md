# Simple Deca App (Docker)

This is a minimal **Deca** app built with Python + Flask and packaged with Docker.

## Run with Docker

```bash
docker build -t deca-app .
docker run --rm -p 5000:5000 deca-app
```

Then open:
- `http://localhost:5000/`
- `http://localhost:5000/health`

## Run with Docker Compose

```bash
docker compose up --build
```

## Expected response

`GET /`

```json
{
  "app": "deca",
  "message": "Hello from the simple deca app!",
  "status": "ok"
}
```
