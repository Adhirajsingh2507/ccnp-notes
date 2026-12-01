# 05.04 — Infrastructure Services

> **Domain:** [05 — CCNP Enterprise — ENARSI 300-410 Concentration](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.

## Learning objectives
- Manage and monitor routers securely and reliably.

## Topic map

| Topic | What you must understand |
|---|---|
| **Device management** | Console and VTY, Telnet vs SSH, HTTP/HTTPS, SCP, (T)FTP. |
| **SNMP** | v2c vs v3 (authPriv); views, groups, users; traps vs informs. |
| **Logging** | Local, syslog, debugs, conditional debugs, timestamps. |
| **DHCP for IPv4 and IPv6** | Client, relay, server; options; stateless vs stateful DHCPv6. |
| **IP SLA** | Probe types; tracking objects; failover integration. |
| **NetFlow and Flexible NetFlow** | Configuration and verification; exporters. |
| **Catalyst Center assurance** | Network health dashboards, client health, path trace. |

## Lab

**Topology:** R1–R2 with a Linux NMS (snmpd/snmpwalk, rsyslog, nfdump).

**Tasks** (configure without looking up a finished config, then verify):
1. Configure SNMPv3 authPriv with a restricted view; walk the interface table from Linux.
2. Send timestamped syslog at severity ≤ 5 to Linux; use a conditional debug limited to one interface.
3. Configure a DHCPv6 relay for a remote stateful DHCPv6 server.

**Verify with:**
- `show snmp user`
- `show logging`
- `show debugging`
- `show ipv6 dhcp interface`

> Save the topology and configs in your lab repo (`labs/<group>/`). Bring your configs and `show` outputs for review; I'll question your reasoning before confirming.

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **Device management** — I can explain it from first principles and apply it.
- [ ] **SNMP** — I can explain it from first principles and apply it.
- [ ] **Logging** — I can explain it from first principles and apply it.
- [ ] **DHCP for IPv4 and IPv6** — I can explain it from first principles and apply it.
- [ ] **IP SLA** — I can explain it from first principles and apply it.
- [ ] **NetFlow and Flexible NetFlow** — I can explain it from first principles and apply it.
- [ ] **Catalyst Center assurance** — I can explain it from first principles and apply it.
