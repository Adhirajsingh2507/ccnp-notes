# 01.01 — Models and Encapsulation

> **Domain:** [01 — Networking Fundamentals](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.

## Learning objectives
- Trace a web request through every layer and name the header each layer adds.

## Topic map

| Topic | What you must understand |
|---|---|
| **OSI model** | Seven layers as a troubleshooting vocabulary; PDUs (bits, frames, packets, segments, data). |
| **TCP/IP model** | Link, internet, transport, application; how it maps to OSI. |
| **Encapsulation** | Each layer wraps the one above; decapsulation at the receiver; headers vs trailers. |
| **Network devices by layer** | Hubs (L1), switches (L2), routers (L3), firewalls and load balancers (L3–L7). |
| **Topologies** | Star, mesh, hierarchical; physical vs logical topology. |
| **Network types** | LAN, WAN, MAN, PAN, WLAN, SAN. |

## Lab

**Topology:** PC1 — SW1 — R1 — R2 — Linux host.

**Tasks** (configure without looking up a finished config, then verify):
1. Ping from PC1 to the Linux host and capture on every link.
2. For each capture point, write which MAC and IP addresses appear in the source/destination fields and explain why the MACs change hop by hop but the IPs don't.

**Verify with:**
- `show mac address-table`
- `show ip arp`

> Save the topology and configs in your lab repo (`labs/<group>/`). Bring your configs and `show` outputs for review; I'll question your reasoning before confirming.

## Quiz — answer *before* studying, then again after (no answers here: bring them to a session)
1. At which hops do the Ethernet source/destination MACs change, and why don't the IP addresses?
2. Which layer does a TCP port belong to?

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **OSI model** — I can explain it from first principles and apply it.
- [ ] **TCP/IP model** — I can explain it from first principles and apply it.
- [ ] **Encapsulation** — I can explain it from first principles and apply it.
- [ ] **Network devices by layer** — I can explain it from first principles and apply it.
- [ ] **Topologies** — I can explain it from first principles and apply it.
- [ ] **Network types** — I can explain it from first principles and apply it.
