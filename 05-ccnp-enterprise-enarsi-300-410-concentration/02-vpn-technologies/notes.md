# 05.02 — VPN Technologies

> **Domain:** [05 — CCNP Enterprise — ENARSI 300-410 Concentration](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.

## Learning objectives
- Build and troubleshoot MPLS L3VPNs and DMVPN.

## Topic map

| Topic | What you must understand |
|---|---|
| **MPLS operations** | LSR roles, LDP, label switching, LSPs, PHP. |
| **MPLS Layer 3 VPN** | PE-CE routing, VRFs, route distinguishers vs route targets, MP-BGP VPNv4. |
| **DMVPN** | mGRE, NHRP, IPsec protection; phases 1/2/3; dynamic spoke-to-spoke tunnels; NHRP redirect/shortcut. |

## Lab

**Topology:** Provider core P1–P2 with PE1/PE2; customer A sites CE-A1/CE-A2 and customer B sites CE-B1/CE-B2 using overlapping 10.0.0.0/8 space. Separate lab: hub H1 + spokes S1–S3 over an 'internet' router.

**Tasks** (configure without looking up a finished config, then verify):
1. Run OSPF + LDP in the core; MP-BGP VPNv4 between PEs; VRFs per customer with unique RDs and correct RT import/export; prove that overlapping customer prefixes coexist.
2. Build DMVPN phase 3 with IPsec; run EIGRP or BGP over it; show spoke-to-spoke traffic bypassing the hub after NHRP shortcut.

**Verify with:**
- `show mpls ldp neighbor`
- `show mpls forwarding-table`
- `show bgp vpnv4 unicast all`
- `show ip route vrf CUST-A`
- `show dmvpn`
- `show ip nhrp`

**Break/fix:** Mismatch a route-target import on one PE and diagnose why one site loses reachability.

> Save the topology and configs in your lab repo (`labs/<group>/`). Bring your configs and `show` outputs for review; I'll question your reasoning before confirming.

## Quiz — answer *before* studying, then again after (no answers here: bring them to a session)
1. What's the difference between an RD and an RT?
2. What does NHRP do in DMVPN phase 3?

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **MPLS operations** — I can explain it from first principles and apply it.
- [ ] **MPLS Layer 3 VPN** — I can explain it from first principles and apply it.
- [ ] **DMVPN** — I can explain it from first principles and apply it.
