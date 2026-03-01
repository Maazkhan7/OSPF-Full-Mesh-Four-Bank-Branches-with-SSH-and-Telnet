<div align="center">

# OSPF Full Mesh: Four Bank Branches

![Lab](https://img.shields.io/badge/Lab-Cisco%20Packet%20Tracer-0A66C2)
![Level](https://img.shields.io/badge/Level-CCNA-1f6feb)
![Topic](https://img.shields.io/badge/Topic-OSPF-2ea44f)

</div>

---

## Overview

Four routers, and every router is connected to every other one. Six serial links in OSPF area 0 carry eight VLANs.

| Item | Detail |
|---|---|
| **Lab date** | 2 March 2026 |
| **Topology** | Full mesh, 4 routers and 6 serial links |
| **Routing** | OSPF area 0 |
| **VLANs** | 8, two per branch |
| **Management** | SSH and Telnet, split between the branches |

## Topology

<p align="center">
  <img src="topology.png" alt="Topology" width="900">
</p>

## Verification

### OSPF routes

Every branch LAN costs 65, one hop away. The far WAN links have two paths each.

![OSPF routes](01-ospf-routes.png)

### R3 route table

The full table on R-3.

![R3 route table](02-r3-route-table.png)

### Telnet R2 OSPF routes

Telnet to R-2 as user1, then the OSPF routes.

![Telnet R2 OSPF routes](03-telnet-r2-ospf-routes.png)

### Telnet R2 second user

The same check as user2.

![Telnet R2 second user](04-telnet-r2-second-user.png)

### Ping three branches

Ping to three other branches: 0% loss.

![Ping three branches](05-ping-three-branches.png)

### SSH user1

SSH to R-1.

![SSH user1](06-ssh-user1.png)

### SSH user2

Two users in `show ssh`.

![SSH user2](07-ssh-user2.png)

## Key Takeaways

- In a full mesh every site is one hop from every other site.
- The number of links is n(n-1)/2: 4 sites need 6 links, 10 sites need 45.
- Full mesh buys the best redundancy at the highest cost. A partial mesh is the usual compromise.

## Files

| File | Description |
|---|---|
| `OSPF-Full-Mesh-Four-Bank-Branches-with-SSH-and-Telnet.pkt` | Packet Tracer lab file |
| `topology.png` | Network diagram |
| `01-ospf-routes.png` to `07-ssh-user2.png` | Verification screenshots |

*Lab completed on 2 March 2026. Uploaded to GitHub in December 2026.*

---

<div align="center">

**Maaz Khan** · CCNA-Certified Network & NOC Engineer

[Portfolio](https://maazkhan7.github.io) · [More labs](https://github.com/Maazkhan7?tab=repositories)

</div>
