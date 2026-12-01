# 03.01 — Network Fundamentals

> **Domain:** [03 — CCNA](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.

## Learning objectives
- Explain components, topologies, cabling, addressing, and virtualisation basics.

## Topic map

| Topic | What you must understand |
|---|---|
| **Network components** | Routers, L2/L3 switches, NGFW/IPS, APs, controllers, endpoints, servers, PoE. |
| **Topology architectures** | Two-tier, three-tier, spine-leaf, WAN, SOHO, on-prem vs cloud. |
| **Physical interfaces and cabling** | Single-mode/multimode fibre, copper; shared vs point-to-point; interface and cable issues (collisions, errors, duplex, speed). |
| **TCP vs UDP** | Comparison and use cases. |
| **IPv4 and IPv6 addressing** | Subnetting, private addressing, IPv6 prefix types and EUI-64. |
| **Wireless principles** | Non-overlapping 2.4 GHz channels, SSID, RF, encryption. |
| **Virtualisation fundamentals** | Server virtualisation, containers, VRFs. |
| **Switching concepts** | MAC learning and aging, frame switching and flooding, MAC address table. |

## Lab

**Topology:** R1 + SW1 + two PCs.

**Tasks** (configure without looking up a finished config, then verify):
1. Address everything with both IPv4 and IPv6 (EUI-64 on R1's LAN).
2. Cause a duplex mismatch on purpose and identify it from interface counters.

**Verify with:**
- `show interfaces`
- `show ipv6 interface`
- `show mac address-table dynamic`

> Save the topology and configs in your lab repo (`labs/<group>/`). Bring your configs and `show` outputs for review; I'll question your reasoning before confirming.

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **Network components** — I can explain it from first principles and apply it.
- [ ] **Topology architectures** — I can explain it from first principles and apply it.
- [ ] **Physical interfaces and cabling** — I can explain it from first principles and apply it.
- [ ] **TCP vs UDP** — I can explain it from first principles and apply it.
- [ ] **IPv4 and IPv6 addressing** — I can explain it from first principles and apply it.
- [ ] **Wireless principles** — I can explain it from first principles and apply it.
- [ ] **Virtualisation fundamentals** — I can explain it from first principles and apply it.
- [ ] **Switching concepts** — I can explain it from first principles and apply it.
