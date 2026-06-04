# ✨ Features

## Core

- 🖥️ Resource tracking for Hardware, VMs, LXCs, Apps and Networks
- 🌐 Topology mapping with Tree and Graph relationship views
- 🗄️ Rack View with locations, racks, front/rear rack layouts and device linking
- 🎨 Theme system with built-in themes and custom theme editor
- 🧠 Automatic network matching by IP/CIDR
- 🧭 Config tutorial built directly into the Config dialog
- 🗄️ Persistent server-side storage saved in JSON on the backend

<img width="3840" height="2160" alt="Labby" src="https://github.com/user-attachments/assets/8273d09a-2548-46c6-960e-9c30dc4db392" />

---

## Resources and Metadata

- OS
- Manufacturer
- CPU
- RAM
- Disks
- Notes
- Links
- Web URLs
- Status
- Hosted-on relationships
- Connected devices

Supported hardware types include Server, Router/Gateway, Switch, Hypervisor, NAS, Backup and PC.

<img width="1920" height="1080" alt="Screenshot 2026-06-04 121546" src="https://github.com/user-attachments/assets/3d7ee761-db8b-4da3-9700-3602c971d419" />

---

## Live Status

Resources can use status values:

- Online
- Offline
- Maintenance
- Live IP check
- Live URL check

For apps, Labby supports IP:Port values such as:

```text
192.168.20.21:9443
```

The live check extracts the host and can ping the address correctly.

---

## Mobile and Desktop UX

Desktop keeps the classic two-panel layout.

Mobile and tablet use full-screen panels with bottom navigation:

- Topology
- Add
- IP View
- Tree
- Config