# 🌳 Tree and Graph View

Labby provides two relationship views.

---

## Tree View

Tree View groups infrastructure by type and relationship.

It shows hardware groups, hosts, VMs, LXCs, apps running on guests and unassigned resources.

---

## Graph View

Graph View visualizes relationships as connected bubbles.

Features:

- Auto-zoom on open
- Centers around the main component cluster
- Permanent node names below bubbles
- Hover tooltip shows **Edit**
- Clicking a bubble opens the resource editor
- Consistent popup size with IP View and Tree View

---

## Relationship Examples

```text
Router → Switch → Hypervisor → VM → App
```

```text
NAS → Backup Server
```