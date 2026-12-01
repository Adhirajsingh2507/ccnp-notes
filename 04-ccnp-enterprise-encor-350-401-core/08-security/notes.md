# 04.08 — Security

> **Domain:** [04 — CCNP Enterprise — ENCOR 350-401 Core](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.

## Learning objectives
- Secure device access, the control plane, and the network edge.

## Topic map

| Topic | What you must understand |
|---|---|
| **Device access control** | Lines and local user authentication; AAA with RADIUS/TACACS+. |
| **Infrastructure security** | ACLs, Control Plane Policing (CoPP). |
| **REST API security** | Authentication, tokens, HTTPS. |
| **Wireless security features** | WebAuth, EAP, PSK. |
| **Network security design components** | Threat defence, endpoint security, NGFW, TrustSec/MACsec, network access control with 802.1X, MAB, and WebAuth. |

## Lab

**Topology:** R1 with a TACACS+ server (e.g. tac_plus on Linux) and a RADIUS server (FreeRADIUS).

**Tasks** (configure without looking up a finished config, then verify):
1. Configure AAA: TACACS+ for VTY logins with per-command authorisation and accounting; local fallback only if the server is unreachable.
2. Apply CoPP to rate-limit ICMP and SSH to the control plane; prove it with a ping flood from Linux.
3. Configure 802.1X on a switch port with MAB fallback against FreeRADIUS.

**Verify with:**
- `show aaa servers`
- `show policy-map control-plane`
- `show access-session interface <int> details`

> Save the topology and configs in your lab repo (`labs/<group>/`). Bring your configs and `show` outputs for review; I'll question your reasoning before confirming.

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **Device access control** — I can explain it from first principles and apply it.
- [ ] **Infrastructure security** — I can explain it from first principles and apply it.
- [ ] **REST API security** — I can explain it from first principles and apply it.
- [ ] **Wireless security features** — I can explain it from first principles and apply it.
- [ ] **Network security design components** — I can explain it from first principles and apply it.
