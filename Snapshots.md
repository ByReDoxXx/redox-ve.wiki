[Home](Home) · [Installation](Installation) · [Guests](Guests) · [Backups](Backups) · [Networking and security](Networking-and-Security) · [Command line](Command-Line) · [Troubleshooting](Troubleshooting)

> Türkçe: [../tr/Ana-Sayfa.md](Ana-Sayfa)

# Snapshots

A snapshot is the state of the disk (and optionally memory) at a moment; if something goes wrong you return to it. It is
not a backup: it lives on the same disk.

| Kind | When | Contains | Rollback |
|---|---|---|---|
| Stopped | Guest stopped | Disks | While stopped |
| Running (with memory) | Guest running | Disks + memory | Also while running; the guest continues from that moment |
| Production checkpoint | Guest running, **Production (no memory)** ticked | Disks only; file systems frozen if the agent is present | Only while stopped; the guest boots from that disk |

A production checkpoint is small and fast, and consistent for applications such as databases.

```bash
redox snapshot create 103 before-update
redox snapshot create 103 before-update --production
redox snapshot rollback 103 before-update
redox snapshot delete 103 before-update
```
