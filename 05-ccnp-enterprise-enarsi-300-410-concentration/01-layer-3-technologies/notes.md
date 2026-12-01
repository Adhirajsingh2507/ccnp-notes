# 05.01 — Layer 3 Technologies

> **Domain:** [05 — CCNP Enterprise — ENARSI 300-410 Concentration](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.

## Learning objectives
- Control and troubleshoot route selection across multiple protocols.

## Topic map

| Topic | What you must understand |
|---|---|
| **Administrative distance** | Influencing protocol preference; troubleshooting AD-related path problems. |
| **Route maps** | Matching (ACLs, prefix lists, tags) and setting attributes; sequence logic and implicit deny. |
| **Loop prevention** | Filtering, tagging, split horizon, route poisoning — especially with mutual redistribution. |
| **Redistribution** | Between EIGRP, OSPF, BGP, static, and connected routes; seed metrics. |
| **Summarisation** | Manual and automatic, per protocol. |
| **Policy-based routing** | Route maps on ingress interfaces; local PBR. |
| **VRF-lite** | Multiple routing tables without MPLS. |
| **BFD** | Bidirectional Forwarding Detection for sub-second failure detection. |
| **EIGRP** | Address families (classic vs named), neighbour relationships, loop-free path selection, stub, load balancing (variance), metrics. |
| **OSPF (v2 and v3)** | Address families, neighbour relationships, network types, area types, path preference, operations, summarisation and filtering. |
| **BGP** | Address families (IPv4/IPv6), neighbour relationships, path preference attributes, route reflectors, policies (prefix lists, AS-path lists, communities). |

## Lab

**Topology:** Domain A running EIGRP (R1–R3), Domain B running OSPF (R4–R6), two-point mutual redistribution at R3 and R4; R6 iBGP-peered via route reflector R5 to R4.

**Tasks** (configure without looking up a finished config, then verify):
1. Redistribute mutually at two points and observe the routing loop/suboptimal paths before fixing them.
2. Fix them with route tags + route maps (deny tagged routes on re-entry) and AD adjustments where justified.
3. Configure R5 as a BGP route reflector; use communities to mark customer vs peer routes and filter on them.
4. Enable BFD on the OSPF and BGP sessions and measure the faster failover.

**Verify with:**
- `show ip route <prefix> (check source and AD)`
- `show ip eigrp topology all-links`
- `show ip ospf database external`
- `show ip bgp neighbors <ip> advertised-routes`
- `show bfd neighbors`

**Break/fix:** Remove one tag-based deny and trace the redistribution loop with `traceroute` and route-table churn.

> Save the topology and configs in your lab repo (`labs/<group>/`). Bring your configs and `show` outputs for review; I'll question your reasoning before confirming.

## Quiz — answer *before* studying, then again after (no answers here: bring them to a session)
1. Why does two-point mutual redistribution cause loops, and why do tags fix it?
2. What problem does a BGP route reflector solve, and what loop-prevention attributes does it add?
3. How does EIGRP variance enable unequal-cost load balancing safely?

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **Administrative distance** — I can explain it from first principles and apply it.
- [ ] **Route maps** — I can explain it from first principles and apply it.
- [ ] **Loop prevention** — I can explain it from first principles and apply it.
- [ ] **Redistribution** — I can explain it from first principles and apply it.
- [ ] **Summarisation** — I can explain it from first principles and apply it.
- [ ] **Policy-based routing** — I can explain it from first principles and apply it.
- [ ] **VRF-lite** — I can explain it from first principles and apply it.
- [ ] **BFD** — I can explain it from first principles and apply it.
- [ ] **EIGRP** — I can explain it from first principles and apply it.
- [ ] **OSPF (v2 and v3)** — I can explain it from first principles and apply it.
- [ ] **BGP** — I can explain it from first principles and apply it.
