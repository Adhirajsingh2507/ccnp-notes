# CCNP Enterprise Networking — Full Certification Ladder

```
  Networking Fundamentals      01  ── concepts every rung assumes
          │
      Network+                 02  ── vendor-neutral breadth (optional if 01 is solid)
          │
        CCNA                   03  ── build & troubleshoot small/medium Cisco networks
          │
   CCNP Enterprise             04  ENCOR 350-401 (core)  +  05  ENARSI 300-410 (concentration)
          │
   CCIE Enterprise             06  ── ENCOR qualifies you → 8-hour practical lab
```

Start with **[00 — Lab Setup](./00-lab-setup/README.md)**. Every group in this track has a hands-on lab written for **Cisco Modeling Labs (CML)** or **GNS3/EVE-NG** with IOS/IOS-XE images.

> ⚠️ **Exam blueprints change.** The groups follow the published domains at the time of writing: Network+ N10-009, CCNA 200-301 v1.1, ENCOR 350-401 v1.1, ENARSI 300-410, and CCIE EI v1.1. Before you book an exam, download the current blueprint (Cisco Learning Network, CompTIA) and compare it with the group list.

---

## Rungs

| # | Rung | Groups | Labs | What "done" looks like |
|---|---|---|---|---|
| 00 | [Lab Setup](./00-lab-setup/README.md) | 1 | 1 | Lab running, packet capture working, configs in Git |
| 01 | [Networking Fundamentals](./01-networking-fundamentals/README.md) | 7 | 5 | Subnet in under 30 s; trace any packet hop by hop |
| 02 | [CompTIA Network+](./02-comptia-network-plus/README.md) | 5 | — | Pass N10-0xx (optional) |
| 03 | [CCNA](./03-ccna/README.md) | 6 | 5 | Build VLANs + STP + OSPF + NAT + L2 security from a blank lab without notes |
| 04 | [CCNP ENCOR 350-401](./04-ccnp-enterprise-encor-350-401-core/README.md) | 9 | 9 | Multi-area OSPF, eBGP, VRF + GRE/IPsec, MST, HSRP, multicast, NETCONF automation |
| 05 | [CCNP ENARSI 300-410](./05-ccnp-enterprise-enarsi-300-410-concentration/README.md) | 4 | 4 | Fix redistribution loops; build MPLS L3VPN and DMVPN phase 3 |
| 06 | [CCIE Enterprise Infrastructure](./06-ccie-enterprise-infrastructure/README.md) | 6 | roadmap | 20+ node topology built from scratch in < 3 h; timed mock labs |

## Suggested timeline (adjust to your pace)

| Phase | Duration (≈ 1–2 h/day) | Focus |
|---|---|---|
| Lab + Fundamentals | 3–4 weeks | Subnetting fluency, packet captures, Linux networking |
| Network+ (optional) | 4–6 weeks | Breadth; skip if fundamentals are strong |
| CCNA | 3–4 months | Every lab twice: once guided, once from a blank topology |
| ENCOR | 4–6 months | Architecture + automation are new territory; labs for every L2/L3/IP-service topic |
| ENARSI | 3–4 months | Troubleshooting speed; redistribution, MPLS, DMVPN |
| CCIE | 12–18 months after CCNP | Full-scale topologies, workbooks, timed mocks |

## How it connects to your software-engineering track

You're a software engineer learning networking, which is a real advantage in automation:

- [software dev › 06 — Computer Networking](../software%20dev/06-computer-networking/README.md) and [07 — Enterprise Networking](../software%20dev/07-enterprise-networking/README.md) cover the same ground from the software side and link back here.
- The automation groups (CCNA Automation, ENCOR Automation, CCIE Programmability) apply Python, REST, YANG/NETCONF, Ansible, and CI/CD. That ties into [software dev › 16 — DevOps](../software%20dev/16-devops-and-ci-cd-engineering/README.md).
- [software dev › 05 › Virtualization](../software%20dev/05-operating-systems-and-system-programming/04-virtualization/notes.md) explains how the lab itself works (bridges, TAP, veth).

## How to use each group

Groups are **📝 outlines**, like the software tree. Each has objectives, a topic map, a lab (topology → tasks → verification commands → break/fix), a quiz, and a mastery checklist.

1. Do the quiz cold.
2. Tell me, for example, "start CCNA Network Access". I'll write the full mentor lesson for that group and teach it Socratically.
3. Do the lab **without copying a finished config**. The labs list tasks and `show` commands, not solutions.
4. Do the break/fix. Troubleshooting is most of the CCNP and CCIE exams.
5. Bring your configs and `show` output for review.
