# 🧭 Quick Start

A clean setup order keeps the map easy to understand.

## 1. Add Networks First

Create your networks with name, subnet, gateway and color.

Example:

```text
Core LAN
192.168.10.0/24
Gateway: 192.168.10.1
```

Labby uses this information to automatically match IP addresses to networks.

---

## 2. Add Hardware

Add physical or core devices such as router, switch, hypervisor, server, NAS, backup server or PC.

Useful metadata:

- Manufacturer
- OS
- CPU
- RAM
- Disks
- IP address
- Web URL
- Notes

---

## 3. Add VMs and LXCs

For VMs and LXCs, select the host they run on.

Example:

```text
VM: docker-01
Hosted on: Proxmox Node 1
```

---

## 4. Add Apps

Apps can be linked to a VM or LXC.

Example:

```text
App: Portainer
IP:Port: 192.168.20.21:9000
Web URL: https://portainer.home.local
Hosted on: docker-01
```

---

## 5. Use the Views

- **IP View** shows all used IPs sorted by subnet
- **Tree View** shows hosting relationships
- **Graph View** shows a visual relationship map
- **Rack View** shows physical rack placement

---

## 6. Back Up Your Setup

Use:

```text
Config → Export Config
```

The export includes resources, locations, racks, custom themes and active theme.