# 04.05 — Infrastructure — Wireless

> **Domain:** [04 — CCNP Enterprise — ENCOR 350-401 Core](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.

## Learning objectives
- Explain enterprise Wi-Fi from RF physics to client authentication.

## Topic map

| Topic | What you must understand |
|---|---|
| **Layer 1 concepts** | RF power, RSSI, SNR, interference, noise, bands and channels, client device capabilities. |
| **AP modes and antenna types** | Local, FlexConnect, monitor, sniffer, SE-Connect, bridge; omni vs directional antennas. |
| **Access point discovery and join** | Discovery methods (DHCP option 43, DNS, broadcast), the CAPWAP join process, WLC selection. |
| **Roaming** | Layer 2 vs Layer 3 roaming, mobility groups and tunnelling. |
| **Location services** | Triangulation, RSSI-based location in a WLAN design. |
| **Wireless client authentication** | Pre-shared key, 802.1X (EAP) with RADIUS, PKI, web auth. |
| **Troubleshooting** | WLAN configuration and wireless client connectivity issues. |

## Lab

**Topology:** Catalyst 9800-CL WLC (virtual, if your CML/EVE images allow) + RADIUS (FreeRADIUS on Linux).

**Tasks** (configure without looking up a finished config, then verify):
1. If you have no virtual WLC, do this as a paper design plus the Cisco 9800 configuration guide walkthrough: create a WLAN with WPA3-Enterprise authenticating against FreeRADIUS, and a guest WLAN with web auth.
2. Document the CAPWAP join sequence for a new AP using DHCP option 43.

**Verify with:**
- `show wireless summary`
- `show wlan summary`
- `show ap summary`

> Save the topology and configs in your lab repo (`labs/<group>/`). Bring your configs and `show` outputs for review; I'll question your reasoning before confirming.

## Quiz — answer *before* studying, then again after (no answers here: bring them to a session)
1. Why does SNR matter more than raw RSSI?
2. What does DHCP option 43 tell an AP?

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **Layer 1 concepts** — I can explain it from first principles and apply it.
- [ ] **AP modes and antenna types** — I can explain it from first principles and apply it.
- [ ] **Access point discovery and join** — I can explain it from first principles and apply it.
- [ ] **Roaming** — I can explain it from first principles and apply it.
- [ ] **Location services** — I can explain it from first principles and apply it.
- [ ] **Wireless client authentication** — I can explain it from first principles and apply it.
- [ ] **Troubleshooting** — I can explain it from first principles and apply it.
