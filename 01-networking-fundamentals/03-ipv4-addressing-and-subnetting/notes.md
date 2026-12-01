# 01.03 — IPv4 Addressing and Subnetting

> **Domain:** [01 — Networking Fundamentals](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.

## Learning objectives
- Subnet any IPv4 block in your head in under 30 seconds.

## Topic map

| Topic | What you must understand |
|---|---|
| **IPv4 header** | Version, IHL, DSCP/ECN, total length, ID/flags/fragment offset, TTL, protocol, checksum, addresses. |
| **Address classes and private ranges** | Historical classes; RFC 1918 (10/8, 172.16/12, 192.168/16); loopback, link-local (169.254/16), CGNAT (100.64/10). |
| **Subnet masks and CIDR** | Prefix length ↔ mask; network, broadcast, usable range. |
| **VLSM** | Different prefix lengths per subnet, largest first. |
| **Summarisation** | Aggregating contiguous prefixes into one route. |
| **Binary and the magic number** | Block size = 256 − mask octet; the fastest mental subnetting method. |

## Lab

**Topology:** R1 with four loopbacks.

**Tasks** (configure without looking up a finished config, then verify):
1. Given 172.16.0.0/22, design VLSM subnets for 300, 120, 50, and 2 hosts; configure them as loopbacks with the correct masks.
2. Write the smallest single summary route that covers all four.

**Verify with:**
- `show ip interface brief`
- `show ip route connected`

> Save the topology and configs in your lab repo (`labs/<group>/`). Bring your configs and `show` outputs for review; I'll question your reasoning before confirming.

## Practice
- Do 20 subnetting drills a day for two weeks (subnettingpractice.com or a self-written script) until each takes under 30 seconds.

## Quiz — answer *before* studying, then again after (no answers here: bring them to a session)
1. How many usable hosts are in 10.1.1.64/26? What's its broadcast address?
2. Summarise 192.168.4.0/24 through 192.168.7.0/24.

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **IPv4 header** — I can explain it from first principles and apply it.
- [ ] **Address classes and private ranges** — I can explain it from first principles and apply it.
- [ ] **Subnet masks and CIDR** — I can explain it from first principles and apply it.
- [ ] **VLSM** — I can explain it from first principles and apply it.
- [ ] **Summarisation** — I can explain it from first principles and apply it.
- [ ] **Binary and the magic number** — I can explain it from first principles and apply it.
