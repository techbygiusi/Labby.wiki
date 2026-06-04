Welcome to the Labby wiki!
> **Disclaimer:** Labby is a vibe-coded project built mainly with Codex from OpenAI and Claude from Anthropic.

# 🧪 Labby Wiki

Welcome to the Labby Wiki.

Labby is a lightweight homelab inventory, rack and topology tool with persistent, browser-independent storage.

Track your hardware, VMs, LXCs, apps, networks, rack layouts and relationships in one clean dashboard. Self-host it with Docker and keep your homelab map available from every browser and device.

<p align="center">
  <a href="https://www.my-labby.com/" target="_blank" rel="noopener noreferrer">
    <img alt="Test it now" src="https://img.shields.io/badge/%F0%9F%9A%80%20Use%20it%20now-Open%20Labby-1F1F1F?style=for-the-badge&labelColor=F6F0E6">
  </a>
</p>

<p align="center">
  <sub>⚠️ Demo site. Changes are saved in your browser only. Self-host Labby for permanent storage.</sub>
</p>

---

## 📚 Wiki Navigation

## Getting Started

- [Home](Home)
- [Installation](Installation)
- [Quick Start](Quick‐Start)

## Features

- [Features](Features)
- [Rack View](Rack‐View)
- [Tree and Graph View](Tree‐and‐Graph‐View)
- [IP View](IP‐View)
- [Themes](Themes)

## Data

- [Config, Import and Export](Config‐Import‐and‐Export)
- [Data and Backup](Data‐and‐Backup)

## Demo & Help

- [Demo Site](Demo-Site)
- [Troubleshooting](Troubleshooting)

---

## 📸 Screenshots

### Desktop

<table>
  <tr>
    <td align="center">
      <img alt="Screenshot 2026-06-04 121522" src="https://github.com/user-attachments/assets/ce9f13f0-0fbf-418b-8897-fe25348daa69" />
      <br/>
      <sub><b>Dashboard</b></sub>
    </td>
  </tr>
</table>

### Mobile

<table>
  <tr>
    <td width="33%" align="center">
      <img width="100%" src="https://github.com/user-attachments/assets/341270a2-fafa-44ff-b69a-339b530466f0" />
      <br/>
      <sub><b>Dashboard</b></sub>
    </td>
    <td width="33%" align="center">
      <img width="100%" src="https://github.com/user-attachments/assets/6d05ed2a-091c-4606-8d56-56818e5c29ec" />
      <br/>
      <sub><b>IP View</b></sub>
    </td>
    <td width="33%" align="center">
      <img width="100%" src="https://github.com/user-attachments/assets/76ede22a-9953-4e7e-ad38-2c04751b85a2" />
      <br/>
      <sub><b>Config View</b></sub>
    </td>
  </tr>
</table>

---

## ✨ Main Highlights

- 🖥️ Resource tracking for Hardware, VMs, LXCs, Apps and Networks
- 🌐 Topology mapping with Tree and Graph relationship views
- 🗄️ Rack View with locations, racks, front/rear rack layouts and device linking
- 🎨 Built-in themes and custom theme editor
- 🧠 Automatic network matching by IP/CIDR
- 📡 Optional live checks for IP and URL status
- 💾 Export / Import JSON backups including resources, racks, custom themes and active theme
- 📱 Mobile and tablet optimized full-screen views
- 🗄️ Persistent server-side storage in the self-hosted version

---

## 🚀 Fast Start

```bash
docker compose up --build -d
```

Open:

```text
http://localhost:8080
```

Stop:

```bash
docker compose down
```

More details: [Installation](Installation)

