# 🚀 Installation

## Requirements

- Docker
- Docker Compose

---

## Start Labby

```bash
docker compose up --build -d
```

Open Labby in your browser:

```text
http://localhost:8080
```

---

## Stop Labby

```bash
docker compose down
```

Data is preserved in the Docker volume:

```text
labby-data
```

---

## Update Existing Installation

```bash
cd ~/Labby
git pull
docker compose down
docker compose up --build -d
```

Check running containers:

```bash
docker compose ps
```

---

## Full Clean Rebuild

```bash
cd ~/Labby
git pull
docker compose down --remove-orphans
docker compose build --no-cache
docker compose up -d
```

---

## Change Port

Edit `docker-compose.yml`:

```yaml
ports:
  - "9090:80"
```

Then restart:

```bash
docker compose up --build -d
```

Open:

```text
http://localhost:9090
```