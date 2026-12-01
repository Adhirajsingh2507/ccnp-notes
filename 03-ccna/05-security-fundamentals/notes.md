# 03.05 — Security Fundamentals

> **Domain:** [03 — CCNA](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.

## Learning objectives
- Secure devices, access ports, and wireless.

## Topic map

| Topic | What you must understand |
|---|---|
| **Security concepts** | Threats, vulnerabilities, exploits, mitigation. |
| **Security programme elements** | User awareness, training, physical access control. |
| **Device access control** | Local passwords, enable secret, password policy (complexity, MFA, certificates, biometrics). |
| **IPsec VPNs** | Site-to-site and remote access (concepts). |
| **ACLs** | Standard and extended IPv4 ACLs; placement. |
| **Layer 2 security** | DHCP snooping, Dynamic ARP Inspection, port security. |
| **AAA** | Authentication, authorisation, accounting concepts. |
| **Wireless security** | WPA, WPA2, WPA3; WPA2-PSK configuration in the WLC GUI. |

## Lab

**Topology:** SW1 with two PCs and a rogue DHCP server; R1 as the legitimate DHCP server.

**Tasks** (configure without looking up a finished config, then verify):
1. Enable DHCP snooping (trust only the uplink) and prove the rogue server is blocked.
2. Enable DAI and show an ARP-spoofing attempt (e.g. from a Linux node with `arpspoof`) being dropped.
3. Write an extended ACL allowing only SSH from a management subnet to the routers' VTY lines.

**Verify with:**
- `show ip dhcp snooping binding`
- `show ip arp inspection statistics`
- `show access-lists`

> Save the topology and configs in your lab repo (`labs/<group>/`). Bring your configs and `show` outputs for review; I'll question your reasoning before confirming.

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **Security concepts** — I can explain it from first principles and apply it.
- [ ] **Security programme elements** — I can explain it from first principles and apply it.
- [ ] **Device access control** — I can explain it from first principles and apply it.
- [ ] **IPsec VPNs** — I can explain it from first principles and apply it.
- [ ] **ACLs** — I can explain it from first principles and apply it.
- [ ] **Layer 2 security** — I can explain it from first principles and apply it.
- [ ] **AAA** — I can explain it from first principles and apply it.
- [ ] **Wireless security** — I can explain it from first principles and apply it.
