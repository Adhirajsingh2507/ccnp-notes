# 04.01 — Architecture

> **Domain:** [04 — CCNP Enterprise — ENCOR 350-401 Core](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.

## Learning objectives
- Compare enterprise design models and explain how traffic is forwarded in hardware.

## Topic map

| Topic | What you must understand |
|---|---|
| **Enterprise network design** | Two-tier, three-tier, fabric, and cloud designs; HA techniques (redundancy, FHRP, SSO). |
| **WLAN deployment models** | Centralised, distributed, controller-less, controller-based, cloud, remote branch. |
| **SD-WAN** | Control and data planes (vManage/SD-WAN Manager, vSmart/Controller, vBond/Validator, WAN Edge); benefits and limitations. |
| **SD-Access** | Control plane (LISP), data plane (VXLAN), policy plane (TrustSec/SGT); traditional campus interoperability. |
| **QoS components** | Marking (DSCP, CoS), classification, policing, shaping, queuing; the DiffServ model. |
| **Hardware and software switching** | Process switching, CEF (FIB + adjacency table), CAM and TCAM, RIB vs FIB. |

## Lab

**Topology:** R1–R2 with a traffic generator (Linux node + iperf3).

**Tasks** (configure without looking up a finished config, then verify):
1. Mark VoIP-like traffic (UDP port range) as EF on ingress with MQC; give it a priority queue on the egress WAN link; shape the WAN link to 10 Mbps.
2. Saturate the link with iperf3 and show that EF traffic keeps low latency.

**Verify with:**
- `show policy-map interface`
- `show ip cef`
- `show adjacency detail`

> Save the topology and configs in your lab repo (`labs/<group>/`). Bring your configs and `show` outputs for review; I'll question your reasoning before confirming.

## Quiz — answer *before* studying, then again after (no answers here: bring them to a session)
1. What's the difference between the RIB and the FIB?
2. Policing vs shaping: which one buffers and which one drops?
3. Which SD-Access plane does LISP implement?

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **Enterprise network design** — I can explain it from first principles and apply it.
- [ ] **WLAN deployment models** — I can explain it from first principles and apply it.
- [ ] **SD-WAN** — I can explain it from first principles and apply it.
- [ ] **SD-Access** — I can explain it from first principles and apply it.
- [ ] **QoS components** — I can explain it from first principles and apply it.
- [ ] **Hardware and software switching** — I can explain it from first principles and apply it.
