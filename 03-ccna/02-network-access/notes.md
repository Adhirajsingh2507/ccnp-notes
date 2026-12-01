# 03.02 — Network Access

> **Domain:** [03 — CCNA](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.

## Learning objectives
- Build a multi-VLAN, loop-free, wireless-capable access layer.

## Topic map

| Topic | What you must understand |
|---|---|
| **VLANs** | Access ports, default VLAN, voice VLAN, inter-VLAN connectivity. |
| **Trunking** | 802.1Q, native VLAN, allowed VLANs; DTP risks. |
| **Discovery protocols** | CDP and LLDP. |
| **EtherChannel** | LACP L2/L3 configuration and verification. |
| **Rapid PVST+** | Root bridge, root/designated/blocked ports, PortFast, BPDU Guard. |
| **Wireless architectures and AP modes** | Autonomous, lightweight, cloud-based; local, FlexConnect, monitor, sniffer, bridge. |
| **WLAN physical infrastructure** | AP/WLC connections, LAG, management access (Telnet, SSH, HTTP/S, console, TACACS+/RADIUS). |
| **WLAN configuration** | Using the WLC GUI to create a WLAN with WPA2-PSK, QoS profiles, advanced settings. |

## Lab

**Topology:** SW1, SW2, SW3 in a triangle; VLANs 10/20/30; R1 router-on-a-stick.

**Tasks** (configure without looking up a finished config, then verify):
1. Create VLANs, access ports, and 802.1Q trunks with a non-default native VLAN and pruned allowed lists.
2. Make SW1 the root for all VLANs; enable PortFast + BPDU Guard on access ports.
3. Bundle SW1–SW2 into an LACP EtherChannel.
4. Configure router-on-a-stick inter-VLAN routing on R1.

**Verify with:**
- `show vlan brief`
- `show interfaces trunk`
- `show spanning-tree`
- `show etherchannel summary`

**Break/fix:** Plug an unauthorised switch into an access port and watch BPDU Guard err-disable it; recover the port.

> Save the topology and configs in your lab repo (`labs/<group>/`). Bring your configs and `show` outputs for review; I'll question your reasoning before confirming.

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **VLANs** — I can explain it from first principles and apply it.
- [ ] **Trunking** — I can explain it from first principles and apply it.
- [ ] **Discovery protocols** — I can explain it from first principles and apply it.
- [ ] **EtherChannel** — I can explain it from first principles and apply it.
- [ ] **Rapid PVST+** — I can explain it from first principles and apply it.
- [ ] **Wireless architectures and AP modes** — I can explain it from first principles and apply it.
- [ ] **WLAN physical infrastructure** — I can explain it from first principles and apply it.
- [ ] **WLAN configuration** — I can explain it from first principles and apply it.
