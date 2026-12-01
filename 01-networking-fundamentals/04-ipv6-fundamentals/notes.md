# 01.04 — IPv6 Fundamentals

> **Domain:** [01 — Networking Fundamentals](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.

## Learning objectives
- Address and route IPv6 as comfortably as IPv4.

## Topic map

| Topic | What you must understand |
|---|---|
| **Address format and shortening** | 8 hextets; leading-zero and `::` compression rules. |
| **Address types** | Global unicast (2000::/3), unique local (fc00::/7), link-local (fe80::/10), multicast (ff00::/8), anycast; no broadcast. |
| **Interface IDs** | EUI-64, random/privacy addresses. |
| **SLAAC and DHCPv6** | Router advertisements (M/O flags), stateless vs stateful DHCPv6. |
| **NDP** | Router/neighbor solicitation and advertisement; replaces ARP; DAD. |
| **Subnetting IPv6** | /48 site, /64 per link — why /64 matters for SLAAC. |

## Lab

**Topology:** R1 — R2 with a PC on each side.

**Tasks** (configure without looking up a finished config, then verify):
1. Enable IPv6 routing; assign GUAs from 2001:db8:12::/64 and let PCs autoconfigure via SLAAC.
2. Capture the RS/RA and NS/NA exchanges and explain each message.

**Verify with:**
- `show ipv6 interface brief`
- `show ipv6 neighbors`
- `show ipv6 route`

> Save the topology and configs in your lab repo (`labs/<group>/`). Bring your configs and `show` outputs for review; I'll question your reasoning before confirming.

## Quiz — answer *before* studying, then again after (no answers here: bring them to a session)
1. Why does IPv6 not need ARP?
2. Shorten 2001:0db8:0000:0000:0001:0000:0000:0001 correctly.

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **Address format and shortening** — I can explain it from first principles and apply it.
- [ ] **Address types** — I can explain it from first principles and apply it.
- [ ] **Interface IDs** — I can explain it from first principles and apply it.
- [ ] **SLAAC and DHCPv6** — I can explain it from first principles and apply it.
- [ ] **NDP** — I can explain it from first principles and apply it.
- [ ] **Subnetting IPv6** — I can explain it from first principles and apply it.
