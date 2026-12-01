# 04.04 — Infrastructure — Layer 3

> **Domain:** [04 — CCNP Enterprise — ENCOR 350-401 Core](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.

## Learning objectives
- Design and troubleshoot EIGRP, OSPF, and eBGP.

## Topic map

| Topic | What you must understand |
|---|---|
| **EIGRP vs OSPF** | Algorithms (DUAL vs SPF), metrics, convergence, scalability, load balancing, path selection. |
| **OSPFv2 and OSPFv3** | Multi-area, adjacencies, network types, LSA types, area types, summarisation, filtering, route-map control. |
| **eBGP** | Neighbours between directly connected ASes; best-path selection; attributes (weight, local preference, AS path, MED); basic filtering with prefix lists and route maps. |

## Lab

**Topology:** Area 0 backbone (R1–R2–R3), area 1 (R4, stub), area 2 (R5, NSSA with an external route); R1 eBGP-peered to two ISPs.

**Tasks** (configure without looking up a finished config, then verify):
1. Build multi-area OSPF with summarisation at the ABRs.
2. Make area 1 totally stubby and area 2 an NSSA; inject an external route in area 2 and trace its LSA type changes.
3. Peer R1 with ISP-A and ISP-B via eBGP; prefer ISP-A for outbound traffic with local preference; influence inbound with AS-path prepending.

**Verify with:**
- `show ip ospf database`
- `show ip ospf border-routers`
- `show ip bgp summary`
- `show ip bgp`
- `show ip route ospf`

**Break/fix:** Set a duplicate OSPF router ID on two routers and diagnose the symptoms.

> Save the topology and configs in your lab repo (`labs/<group>/`). Bring your configs and `show` outputs for review; I'll question your reasoning before confirming.

## Quiz — answer *before* studying, then again after (no answers here: bring them to a session)
1. Which LSA type does an ABR generate for inter-area routes?
2. List the first five BGP best-path selection steps in order.
3. Why is an EIGRP feasible successor guaranteed to be loop-free?

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **EIGRP vs OSPF** — I can explain it from first principles and apply it.
- [ ] **OSPFv2 and OSPFv3** — I can explain it from first principles and apply it.
- [ ] **eBGP** — I can explain it from first principles and apply it.
