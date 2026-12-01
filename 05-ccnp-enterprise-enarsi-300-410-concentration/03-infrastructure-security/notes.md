# 05.03 — Infrastructure Security

> **Domain:** [05 — CCNP Enterprise — ENARSI 300-410 Concentration](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.

## Learning objectives
- Harden routers and the IPv6 first hop.

## Topic map

| Topic | What you must understand |
|---|---|
| **Device security with IOS AAA** | TACACS+, RADIUS, and local database; method lists; fallback. |
| **Router security features** | IPv4 ACLs (standard, extended, time-based), IPv6 traffic filters, unicast RPF (strict/loose). |
| **Control plane policing** | Classifying control-plane traffic and policing it. |
| **IPv6 first-hop security** | RA guard, DHCPv6 guard, binding table, ND inspection/snooping, source guard. |

## Lab

**Topology:** R1 edge router; SW1 with IPv6 hosts and a rogue IPv6 router (Linux running `radvd`).

**Tasks** (configure without looking up a finished config, then verify):
1. Enable uRPF strict mode on the customer-facing interface and prove spoofed sources are dropped.
2. Enable RA guard on SW1 so only the legitimate router can send RAs; show the rogue RAs being dropped.
3. Write a CoPP policy that protects BGP, OSPF, and SSH while limiting ICMP.

**Verify with:**
- `show ip interface <int> | include verify`
- `show ipv6 snooping policies`
- `show policy-map control-plane`

> Save the topology and configs in your lab repo (`labs/<group>/`). Bring your configs and `show` outputs for review; I'll question your reasoning before confirming.

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **Device security with IOS AAA** — I can explain it from first principles and apply it.
- [ ] **Router security features** — I can explain it from first principles and apply it.
- [ ] **Control plane policing** — I can explain it from first principles and apply it.
- [ ] **IPv6 first-hop security** — I can explain it from first principles and apply it.
