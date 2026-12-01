# 00.01 — Lab Environment

> **Domain:** [00 — Lab Setup](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.

## Learning objectives
- Run Cisco IOS-XE/IOSv routers and switches in a virtual lab with saved topologies.
- Capture packets on any lab link with Wireshark.
- Keep labs reproducible and version-controlled.

## Topic map

| Topic | What you must understand |
|---|---|
| **Cisco Modeling Labs (CML)** | Cisco's official simulator. It ships licensed reference images (IOSv, IOSvL2, IOL, CSR1000v/Catalyst 8000v, NX-OSv, ASAv, Ubuntu). Personal tiers are paid; check Cisco's site for the current free/personal tier and its node limits. |
| **GNS3** | Free and open source. Runs QEMU VMs and Dynamips/IOL via the GNS3 VM; strong community. You must supply your own legitimately licensed images (e.g. the ones that come with a CML licence). |
| **EVE-NG** | Browser-based multi-vendor emulator (Community edition is free). Good for large topologies; same licensing caveat for images. |
| **Images and licensing** | Use images from CML or a Cisco service contract. Don't download "free" images from random sites: it's a licence violation and a malware risk. |
| **Resource planning** | IOL ≈ 0.5 GB per node, IOSv ≈ 0.5 GB, Catalyst 8000v ≈ 4 GB; prefer IOL for big routing labs. |
| **Packet capture** | Capture on any link from the lab UI into Wireshark — the most important learning tool in this track. |
| **Connectivity to the host** | External connector/bridge/NAT cloud so lab devices can reach your Linux host (for Ansible, Python, NETCONF, syslog, SNMP). |
| **Lab hygiene** | One folder per lab with topology export + startup configs + README of goals; commit to Git. |

## Lab

**Topology:** Two routers (R1, R2) on one link, plus an external connector to your Linux host.

**Tasks** (configure without looking up a finished config, then verify):
1. Install CML (or GNS3 + GNS3 VM) and confirm hardware virtualisation is active (`egrep -c '(vmx|svm)' /proc/cpuinfo` > 0).
2. Configure hostnames, IPs 10.0.12.1/24 and 10.0.12.2/24, and ping between them.
3. Enable SSH with a local user on R1 and log in from your Linux host.
4. Capture the ping and the SSH handshake in Wireshark and identify the ARP, ICMP, and TCP packets.
5. Export the topology and configs into a Git repo `labs/00-lab-setup/`.

**Verify with:**
- `show ip interface brief`
- `show arp`
- `show ip ssh`
- `show running-config | section line vty`

> Save the topology and configs in your lab repo (`labs/<group>/`). Bring your configs and `show` outputs for review; I'll question your reasoning before confirming.

## Resources
- CML docs (developer.cisco.com/modeling-labs); GNS3 docs (docs.gns3.com); EVE-NG docs.

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **Cisco Modeling Labs (CML)** — I can explain it from first principles and apply it.
- [ ] **GNS3** — I can explain it from first principles and apply it.
- [ ] **EVE-NG** — I can explain it from first principles and apply it.
- [ ] **Images and licensing** — I can explain it from first principles and apply it.
- [ ] **Resource planning** — I can explain it from first principles and apply it.
- [ ] **Packet capture** — I can explain it from first principles and apply it.
- [ ] **Connectivity to the host** — I can explain it from first principles and apply it.
- [ ] **Lab hygiene** — I can explain it from first principles and apply it.
