# 03.03 — IP Connectivity

> **Domain:** [03 — CCNA](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.

## Learning objectives
- Read routing tables and configure static routes and single-area OSPFv2.

## Topic map

| Topic | What you must understand |
|---|---|
| **Routing table components** | Protocol code, prefix, mask, next hop, AD, metric, gateway of last resort. |
| **Forwarding decision** | Longest match, then administrative distance, then metric. |
| **IPv4/IPv6 static routing** | Default, network, host, and floating static routes. |
| **Single-area OSPFv2** | Neighbour adjacencies, point-to-point vs broadcast (DR/BDR), router ID. |
| **First hop redundancy** | Purpose of FHRPs (HSRP, VRRP, GLBP). |

## Lab

**Topology:** R1–R2–R3 in a line plus R1–R3 as a backup link.

**Tasks** (configure without looking up a finished config, then verify):
1. Configure single-area OSPF on all links with explicit router IDs.
2. Make the R1–R3 link a backup by raising its cost; add a floating static default route to an "ISP" with AD 250.
3. Configure HSRP on two routers for a LAN gateway.

**Verify with:**
- `show ip route`
- `show ip ospf neighbor`
- `show ip ospf interface brief`
- `show standby brief`

**Break/fix:** Mismatch the hello timers on one link and diagnose the adjacency failure from `debug ip ospf adj`.

> Save the topology and configs in your lab repo (`labs/<group>/`). Bring your configs and `show` outputs for review; I'll question your reasoning before confirming.

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **Routing table components** — I can explain it from first principles and apply it.
- [ ] **Forwarding decision** — I can explain it from first principles and apply it.
- [ ] **IPv4/IPv6 static routing** — I can explain it from first principles and apply it.
- [ ] **Single-area OSPFv2** — I can explain it from first principles and apply it.
- [ ] **First hop redundancy** — I can explain it from first principles and apply it.
