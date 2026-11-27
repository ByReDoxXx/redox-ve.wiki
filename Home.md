[Home](Home) · [Installation](Installation) · [Guests](Guests) · [Backups](Backups) · [Networking and security](Networking-and-Security) · [Command line](Command-Line) · [Troubleshooting](Troubleshooting)

> Türkçe: [../tr/Ana-Sayfa.md](Ana-Sayfa)

# RedoX VE Wiki

RedoX VE is a virtualization platform written in Rust that manages KVM virtual machines and LXC containers on a single
server. It is one executable; its interface is rendered on the server and uses no JavaScript (except on the console,
terminal and security key pages).

## Pages

| Topic | Page |
|---|---|
| Installing on a server, starting the service, first sign-in | [Installation](Installation) |
| Creating and starting guests, console, clones, templates | [Guests](Guests) |
| Disks, network cards, memory, CPU, UEFI/TPM, passthrough | [Hardware](Hardware) |
| Snapshots and production checkpoints | [Snapshots](Snapshots) |
| Taking and restoring backups, jobs, retention, tests, off-site | [Backups](Backups) |
| Several servers, moving, replication, maintenance mode | [Multiple servers](Multiple-Servers) |
| Bridges, VLANs, the firewall, NIC protection | [Networking and security](Networking-and-Security) |
| Users, roles, tokens, two-step verification, four-eyes | [Users and access](Users-and-Access) |
| Alerts, notification channels, metrics, metering | [Monitoring and alerts](Monitoring-and-Alerts) |
| The `redox` command | [Command line](Command-Line) |
| REST API | [API](API) |
| Interface language | [Language](Language) |
| Common problems | [Troubleshooting](Troubleshooting) |

## Finding your way in the panel

The left menu has three groups:

| Group | Pages |
|---|---|
| **Operations** | *Overview* (summary and the **Needs attention** list), *Guests*, *Storage*, *Backups* |
| **Infrastructure** | *Network* (server network, distributed switches, security groups), *Protection* (replication, disk mirroring, fault tolerance, shared storage), *Servers* (peer servers, moving guests, load balancing, support bundle), *Pools* |
| **Administration** | *Tasks*, *Users*, *Audit Log*, *Command Line* |

*My Account* is the user row at the bottom of the menu (click your name); the language and theme buttons are there too.
On a narrow screen the menu opens with the **Menu** button at the top.

The header of a guest page shows only what applies right now: **Start** for a stopped guest; **Console**, **Turn off**
and **Restart** for a running one. Pause, suspend, backup, clone, template and delete are in the **More** menu.

## Know what has been tried

Every feature is covered by automated tests, and the QEMU driver has also been exercised against real QEMU/KVM. Some
parts have **not** been tried on a real server yet: bridged networking, the guest firewall and NIC protection (under
traffic), LXC containers, a real S3/SMTP/OpenID Connect/ntfy/Telegram service, USB/PCI passthrough, and features that
need a guest operating system (dynamic memory, in-guest disk usage, service checks in the boot test). The pages say so
where it applies.
