# 04.06 — Infrastructure — IP Services

> **Domain:** [04 — CCNP Enterprise — ENCOR 350-401 Core](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.

## Learning objectives
- Configure time, translation, gateway redundancy, and multicast.

## Topic map

| Topic | What you must understand |
|---|---|
| **NTP and PTP** | Interpreting NTP config; PTP for high precision. |
| **NAT/PAT** | Static, dynamic, overload, policy NAT. |
| **First hop redundancy** | HSRP (versions, priority, preemption, tracking) and VRRP. |
| **Multicast** | PIM sparse mode, IGMPv2/v3, RP selection, RPF check. |

## Lab

**Topology:** Two distribution routers (D1, D2) for a user VLAN; a multicast source behind R3.

**Tasks** (configure without looking up a finished config, then verify):
1. Configure HSRPv2 with D1 active, preemption, and interface tracking of the uplink; fail the uplink and watch D2 take over.
2. Enable PIM sparse mode with a static RP; have a Linux receiver join a group via IGMP and receive a stream (e.g. `iperf -u -B 239.1.1.1`).

**Verify with:**
- `show standby`
- `show ip pim neighbor`
- `show ip mroute`
- `show ip igmp groups`

**Break/fix:** Break the RPF check with an asymmetric unicast route and explain why multicast stops flowing.

> Save the topology and configs in your lab repo (`labs/<group>/`). Bring your configs and `show` outputs for review; I'll question your reasoning before confirming.

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **NTP and PTP** — I can explain it from first principles and apply it.
- [ ] **NAT/PAT** — I can explain it from first principles and apply it.
- [ ] **First hop redundancy** — I can explain it from first principles and apply it.
- [ ] **Multicast** — I can explain it from first principles and apply it.
