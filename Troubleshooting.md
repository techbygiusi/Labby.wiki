# 🛠️ Troubleshooting

## No container named `labby`

If you see:

```text
No such container: labby
```

Use Docker Compose instead:

```bash
cd ~/Labby
git pull
docker compose down
docker compose up --build -d
```

Check containers:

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

## Import Config Button Looks Broken

If native browser text such as `no file selected` appears, make sure the latest CSS is deployed.

---

## App Live Ping Does Not Work

For apps, use IP:Port values like:

```text
192.168.20.21:9443
```

The current live check extracts the host and pings the IP without the port.

For URL checks, use a web URL such as:

```text
https://192.168.20.21:9443
```