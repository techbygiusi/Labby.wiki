# 🗄️ Data and Backup

The self-hosted main version stores data server-side.

Data is saved in a JSON file inside the Docker volume:

```text
labby-data
```

---

## Docker Volume Backup

Create a backup:

```bash
docker run --rm \
  -v labby-data:/data \
  -v $(pwd):/backup \
  alpine tar czf /backup/labby-backup.tar.gz /data
```

Restore from backup:

```bash
docker run --rm \
  -v labby-data:/data \
  -v $(pwd):/backup \
  alpine tar xzf /backup/labby-backup.tar.gz -C /
```

---

## App-Level Backup

Inside Labby:

```text
Config → Export Config
```

This creates a JSON backup that can be imported later.