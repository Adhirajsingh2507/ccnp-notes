# 01.02 — Ethernet and Switching Basics

> **Domain:** [01 — Networking Fundamentals](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.

## Learning objectives
- Explain how a switch learns, forwards, floods, and filters frames.

## Topic map

| Topic | What you must understand |
|---|---|
| **Ethernet frame** | Preamble, destination/source MAC, EtherType/802.1Q tag, payload, FCS. |
| **MAC addressing** | OUI, unicast/multicast/broadcast, the burned-in address. |
| **Switch forwarding** | MAC learning from source addresses; forwarding by destination; flooding unknowns; aging. |
| **Collision and broadcast domains** | Switches split collision domains; VLANs/routers split broadcast domains. |
| **Duplex and speed** | Autonegotiation; duplex mismatch symptoms (late collisions, slow throughput). |
| **Cabling and transceivers** | Copper (Cat5e/6/6A), fibre (single-mode vs multimode), SFP/SFP+/QSFP. |

## Quiz — answer *before* studying, then again after (no answers here: bring them to a session)
1. What does a switch do with a frame whose destination MAC isn't in its table?
2. What symptom suggests a duplex mismatch?

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **Ethernet frame** — I can explain it from first principles and apply it.
- [ ] **MAC addressing** — I can explain it from first principles and apply it.
- [ ] **Switch forwarding** — I can explain it from first principles and apply it.
- [ ] **Collision and broadcast domains** — I can explain it from first principles and apply it.
- [ ] **Duplex and speed** — I can explain it from first principles and apply it.
- [ ] **Cabling and transceivers** — I can explain it from first principles and apply it.
