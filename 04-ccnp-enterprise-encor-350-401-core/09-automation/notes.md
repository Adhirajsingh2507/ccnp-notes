# 04.09 — Automation

> **Domain:** [04 — CCNP Enterprise — ENCOR 350-401 Core](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.
>
> 🔗 Software-side depth: [software dev › 16 — DevOps & CI/CD](../../../software%20dev/16-devops-and-ci-cd-engineering/README.md) (pipelines for network config)

## Learning objectives
- Automate configuration and verification with Python, APIs, and model-driven tooling.

## Topic map

| Topic | What you must understand |
|---|---|
| **Python components and scripts** | Data types, loops, functions; reading and writing simple scripts. |
| **JSON** | Constructing valid JSON-encoded files. |
| **YANG data modelling** | Structure (modules, containers, lists, leafs); OpenConfig vs native models. |
| **REST API response codes** | Interpreting HTTP status codes and payloads from Catalyst Center and RESTCONF. |
| **Embedded Event Manager** | EEM applets triggered by syslog, tracking, or timers. |
| **Orchestration tools** | Agent-based (Puppet, Chef) vs agentless (Ansible, SaltStack SSH) approaches. |

## Lab

**Topology:** Two IOS-XE routers (Catalyst 8000v/CSR1000v for NETCONF/RESTCONF) reachable from your Linux host.

**Tasks** (configure without looking up a finished config, then verify):
1. Enable NETCONF and RESTCONF; fetch interface config via RESTCONF with `curl` and via NETCONF with `ncclient`.
2. Write an Ansible playbook (`cisco.ios`) that pushes NTP, syslog, and banner config idempotently; run it twice and show the second run makes no changes.
3. Write an EEM applet that saves the config and sends a syslog message whenever an interface goes down.

**Verify with:**
- `show netconf-yang status`
- `show platform software yang-management process`
- `show event manager policy registered`

> Save the topology and configs in your lab repo (`labs/<group>/`). Bring your configs and `show` outputs for review; I'll question your reasoning before confirming.

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **Python components and scripts** — I can explain it from first principles and apply it.
- [ ] **JSON** — I can explain it from first principles and apply it.
- [ ] **YANG data modelling** — I can explain it from first principles and apply it.
- [ ] **REST API response codes** — I can explain it from first principles and apply it.
- [ ] **Embedded Event Manager** — I can explain it from first principles and apply it.
- [ ] **Orchestration tools** — I can explain it from first principles and apply it.
