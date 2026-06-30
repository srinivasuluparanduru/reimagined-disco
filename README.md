# reimagined-disco

Docker-based Python web application.

## Run with Docker

```bash
docker build -t reimagined-disco .
docker run -p 5000:5000 reimagined-disco
```

Then open `http://localhost:5000`.

## Run with Docker Compose

```bash
docker compose up --build
```