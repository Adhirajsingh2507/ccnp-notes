# 04.02 — Virtualization

> **Domain:** [04 — CCNP Enterprise — ENCOR 350-401 Core](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.

## Learning objectives
- Configure and explain path isolation and overlay technologies.

## Topic map

| Topic | What you must understand |
|---|---|
| **Device virtualisation** | Hypervisors (type 1/2), VMs, virtual switching. |
| **VRF** | Data path virtualisation with VRF-lite; separate routing tables. |
| **GRE and IPsec tunnels** | Configure and verify; GRE over IPsec; tunnel recursion problems. |
| **LISP** | Locator/ID separation; map server/resolver; ITR/ETR. |
| **VXLAN** | MAC-in-UDP encapsulation, VNIs, VTEPs; flood-and-learn vs EVPN control plane. |

## Lab

**Topology:** R1 (HQ) — ISP — R2 (branch), each with two customer LANs in VRFs RED and BLUE.

**Tasks** (configure without looking up a finished config, then verify):
1. Create VRFs RED and BLUE on R1 and R2 and place the LAN interfaces in them (VRF-lite).
2. Build a GRE tunnel between R1 and R2 and protect it with IPsec (IKEv2 profile).
3. Run OSPF over the tunnel and prove RED and BLUE can't reach each other.

**Verify with:**
- `show vrf`
- `show ip route vrf RED`
- `show interface tunnel0`
- `show crypto ikev2 sa`
- `show crypto ipsec sa`

**Break/fix:** Advertise the tunnel destination *through* the tunnel and observe the recursive routing error; explain and fix it.

> Save the topology and configs in your lab repo (`labs/<group>/`). Bring your configs and `show` outputs for review; I'll question your reasoning before confirming.

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **Device virtualisation** — I can explain it from first principles and apply it.
- [ ] **VRF** — I can explain it from first principles and apply it.
- [ ] **GRE and IPsec tunnels** — I can explain it from first principles and apply it.
- [ ] **LISP** — I can explain it from first principles and apply it.
- [ ] **VXLAN** — I can explain it from first principles and apply it.
