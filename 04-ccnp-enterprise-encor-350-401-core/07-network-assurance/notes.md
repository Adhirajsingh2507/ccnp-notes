# 04.07 — Network Assurance

> **Domain:** [04 — CCNP Enterprise — ENCOR 350-401 Core](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.

## Learning objectives
- Observe and diagnose a network using built-in tooling and telemetry.

## Topic map

| Topic | What you must understand |
|---|---|
| **Diagnose problems** | `debug`, conditional debugs, extended traceroute and ping, SNMP, syslog. |
| **Flexible NetFlow** | Records, exporters, monitors; exporting flows to a collector. |
| **SPAN/RSPAN/ERSPAN** | Local, remote (VLAN), and encapsulated (GRE) traffic mirroring. |
| **IP SLA** | Probes (ICMP echo, UDP jitter, HTTP) and object tracking. |
| **Catalyst Center workflows** | Device management, compliance, health monitoring, assurance (formerly DNA Center). |
| **NETCONF and RESTCONF** | Configuring and verifying device access via model-driven APIs. |

## Lab

**Topology:** Branch router with two uplinks; Linux host running a NetFlow collector (e.g. `nfcapd`/nfdump) and a packet sniffer.

**Tasks** (configure without looking up a finished config, then verify):
1. Configure an IP SLA ICMP probe to an ISP address, track it, and remove a static default route via tracking when the probe fails.
2. Export Flexible NetFlow to the Linux collector and find the top talkers.
3. Mirror a LAN port to the Linux host with ERSPAN and decode it in Wireshark.

**Verify with:**
- `show ip sla statistics`
- `show track`
- `show flow monitor <name> cache`
- `show monitor session all`

> Save the topology and configs in your lab repo (`labs/<group>/`). Bring your configs and `show` outputs for review; I'll question your reasoning before confirming.

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **Diagnose problems** — I can explain it from first principles and apply it.
- [ ] **Flexible NetFlow** — I can explain it from first principles and apply it.
- [ ] **SPAN/RSPAN/ERSPAN** — I can explain it from first principles and apply it.
- [ ] **IP SLA** — I can explain it from first principles and apply it.
- [ ] **Catalyst Center workflows** — I can explain it from first principles and apply it.
- [ ] **NETCONF and RESTCONF** — I can explain it from first principles and apply it.
