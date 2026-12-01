# 04.03 — Infrastructure — Layer 2

> **Domain:** [04 — CCNP Enterprise — ENCOR 350-401 Core](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.

## Learning objectives
- Configure and troubleshoot enterprise L2 at CCNP depth.

## Topic map

| Topic | What you must understand |
|---|---|
| **Static and dynamic 802.1Q trunking** | DTP modes and why you disable DTP; native VLAN security. |
| **EtherChannels** | Static, PAgP, LACP; load-balancing hash; misconfiguration guard. |
| **Spanning Tree** | RSTP and MST (regions, instances, CIST); root guard, loop guard, BPDU filter/guard. |

## Lab

**Topology:** Four switches in a full mesh; VLANs 10–40.

**Tasks** (configure without looking up a finished config, then verify):
1. Configure MST with two instances (VLANs 10–20 → MSTI 1 rooted on SW1; VLANs 30–40 → MSTI 2 rooted on SW2).
2. Bundle two links with LACP and choose a load-balancing method that suits your traffic.
3. Apply root guard on links to access switches; loop guard on uplinks.

**Verify with:**
- `show spanning-tree mst`
- `show spanning-tree mst configuration`
- `show etherchannel load-balance`

**Break/fix:** Mismatch the MST region name on one switch and explain the resulting topology.

> Save the topology and configs in your lab repo (`labs/<group>/`). Bring your configs and `show` outputs for review; I'll question your reasoning before confirming.

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **Static and dynamic 802.1Q trunking** — I can explain it from first principles and apply it.
- [ ] **EtherChannels** — I can explain it from first principles and apply it.
- [ ] **Spanning Tree** — I can explain it from first principles and apply it.
