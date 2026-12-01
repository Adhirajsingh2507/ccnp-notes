# 01.06 — Core Network Services

> **Domain:** [01 — Networking Fundamentals](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.

## Learning objectives
- Configure and troubleshoot the services every network depends on.

## Topic map

| Topic | What you must understand |
|---|---|
| **DHCP** | DORA, scopes, options (router, DNS), relay (`ip helper-address`). |
| **DNS** | Resolution path, record types, caching and TTL. |
| **NTP** | Strata, why accurate time matters for logs, certificates, and authentication. |
| **NAT/PAT** | Inside/outside local/global; overload. |
| **SNMP and Syslog** | Monitoring and logging basics; severity levels 0–7. |

## Lab

**Topology:** PC — SW — R1 (DHCP relay) — R2 (DHCP server + NAT to the internet cloud).

**Tasks** (configure without looking up a finished config, then verify):
1. Configure R2 as a DHCP server for the PC subnet and R1 as a relay.
2. Configure PAT on R2 so the PC reaches the external connector.
3. Point all devices at an NTP server and send syslog to your Linux host (`rsyslog`).

**Verify with:**
- `show ip dhcp binding`
- `show ip nat translations`
- `show ntp associations`
- `show logging`

> Save the topology and configs in your lab repo (`labs/<group>/`). Bring your configs and `show` outputs for review; I'll question your reasoning before confirming.

## Quiz — answer *before* studying, then again after (no answers here: bring them to a session)
1. Why does DHCP need a relay across routers?
2. List the syslog severity levels from 0 to 7.

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **DHCP** — I can explain it from first principles and apply it.
- [ ] **DNS** — I can explain it from first principles and apply it.
- [ ] **NTP** — I can explain it from first principles and apply it.
- [ ] **NAT/PAT** — I can explain it from first principles and apply it.
- [ ] **SNMP and Syslog** — I can explain it from first principles and apply it.
