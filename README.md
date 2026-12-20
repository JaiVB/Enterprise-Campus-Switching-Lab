# Multi-Tier Enterprise Campus Switching Architecture

> [!NOTE]
> **Status:** build and validation are complete except the whole-switch failover drill (SW-DIST-01 power loss), which is still to be run and recorded. See [Test Results](#-test-results).

[![Project Status: In Progress](https://img.shields.io/badge/Status-Final%20Testing-yellow?style=for-the-badge&logo=git)](https://github.com/)
[![Network Simulator: Cisco Packet Tracer](https://img.shields.io/badge/Simulator-Packet%20Tracer-blue?style=for-the-badge&logo=cisco)](https://www.netacad.com/courses/packet-tracer)
[![Design Tier: Core-Dist-Access](https://img.shields.io/badge/Architecture-3--Tier%20Hierarchical-darkgreen?style=for-the-badge)](https://en.wikipedia.org/wiki/Hierarchical_internetworking_model)

---

## 📌 Project Overview
This repository contains the architecture, running configurations, and verification artifacts for a resilient, three-tier enterprise campus LAN modeled in Cisco Packet Tracer.

The design combines deterministic Rapid-PVST+ root placement, LACP EtherChannels, per-VLAN load balancing across redundant uplinks, HSRP first-hop redundancy with DHCP, and hardened switch access controls (SSHv2, port security, BPDU Guard).

```
    +--------------+    Po1 (LACP)    +--------------+
    |  SW-CORE-01  |<================>|  SW-CORE-02  |        CORE
    +--------------+                  +--------------+
        |      \                          /      |
        |       \________      ___________/       |      (each DIST switch
        |        ________\____/___________        |       uplinks to BOTH cores)
        |       /         \  /            \       |
    +--------------+    Po2 (LACP)    +--------------+
    |  SW-DIST-01  |<================>|  SW-DIST-02  |        DISTRIBUTION
    +--------------+                  +--------------+        (HSRP, DHCP, SVIs)
        |      \                          /      |
        |       \________      ___________/       |      (each ACC switch is
        |        ________\____/___________        |       dual-homed to BOTH DIST)
        |       /         \  /            \       |
    +--------------+                  +--------------+
    |  SW-ACC-01   |                  |  SW-ACC-02   |        ACCESS
    +--------------+                  +--------------+
      [PC-ENG, ...]                     [PC-CORP, ...]
```

---

## 🎯 Implementation Goals & Progress Tracker

- [x] Hierarchical 3-tier physical cabling and port map (core, distribution and access complete)
- [x] 802.1Q trunking with custom native VLAN isolation (VLAN 999) and DTP disabled (`switchport nonegotiate`)
- [x] LACP link aggregation on inter-switch links (`Po1` core, `Po2` distribution)
- [x] Rapid-PVST+ on all six switches with deterministic roots on the distribution tier (per-VLAN split)
- [x] Inter-VLAN routing on the distribution tier with HSRP gateway redundancy (VLANs 20 and 30)
- [x] DHCP for VLANs 20 and 30 with split pools on both distribution switches
- [x] Port security (`sticky` MACs, max 2, violation shutdown), PortFast and BPDU Guard on access edge ports
- [x] Switch hardening (SSHv2, local AAA, parking-lot VLAN 666 for unused ports, no insecure services)
- [/] **In progress:** Failover testing (access uplink loss and Po2 member loss complete; whole distribution switch failure pending)

---

## 📐 Network Architecture & Protocol Design

### 1. Spanning Tree (Rapid-PVST+) and Load Balancing
Root bridges sit on the distribution tier, next to the HSRP gateways, so the Layer 2 forwarding path and the Layer 3 gateway path agree. The cores are given explicitly worse priorities so they can never win root by default.

| VLAN | Primary root | Secondary root |
|:---|:---|:---|
| 10 (Management) | SW-DIST-01 (`4096`) | SW-DIST-02 (`8192`) |
| 20 (Engineering) | SW-DIST-01 (`4096`) | SW-DIST-02 (`8192`) |
| 30 (Corporate) | SW-DIST-02 (`4096`) | SW-DIST-01 (`8192`) |
| 999 (Native_Null) | SW-DIST-01 (`4096`) | SW-DIST-02 (`8192`) |
| All (cores) | SW-CORE-01 `24576`, SW-CORE-02 `28672` | |

Because the access switches are dual-homed, each uplink carries traffic for a different VLAN set: VLAN 20 forwards on Gi0/1 (to SW-DIST-01) and VLAN 30 forwards on Gi0/2 (to SW-DIST-02). The other uplink is the blocked alternate for that VLAN, ready to take over.

Edge ports use `spanning-tree portfast` and `spanning-tree bpduguard enable`. The distribution tier enables PortFast and BPDU Guard globally, so every trunk port there carries `spanning-tree portfast disable` (see [Troubleshooting](#-troubleshooting-notes)).

### 2. Link Aggregation (IEEE 802.3ad LACP)
* `Po1` joins the two core switches and `Po2` joins the two distribution switches, both with `channel-group <id> mode active`.
* Loss of one member keeps the bundle up on the remaining link with no STP reconvergence.
* `Po2` also uses `switchport nonegotiate`.

### 3. VLAN Schema & Segmentation
Native VLAN 1 is removed from service on every trunk to mitigate VLAN-hopping and double-tagging.

| VLAN ID | Name | Subnet | Gateway | Purpose |
|:---|:---|:---|:---|:---|
| **10** | Management | `10.10.10.0/24` | `10.10.10.1` (SW-CORE-01 SVI) | Switch in-band management / SSH |
| **20** | Engineering | `10.10.20.0/24` | `10.10.20.1` (HSRP virtual IP) | Engineering endpoints |
| **30** | Corporate | `10.10.30.0/24` | `10.10.30.1` (HSRP virtual IP) | General staff and workstations |
| **666** | Parking_Lot | Unrouted | None | Disabled / unused port quarantine |
| **999** | Native_Null | Unrouted | None | 802.1Q native VLAN on all trunks |

**Management Addressing (VLAN 10)**

| Device | Model | Management IP |
|:---|:---|:---|
| SW-CORE-01 | Catalyst 3650-24PS | `10.10.10.1/24` |
| SW-CORE-02 | Catalyst 3650-24PS | `10.10.10.2/24` |
| SW-DIST-01 | Catalyst 3650-24PS | `10.10.10.11/24` |
| SW-DIST-02 | Catalyst 3650-24PS | `10.10.10.12/24` |
| SW-ACC-01 | Catalyst 2960-24TT | `10.10.10.21/24` (gateway `10.10.10.1`) |
| SW-ACC-02 | Catalyst 2960-24TT | `10.10.10.22/24` (gateway `10.10.10.1`) |

### 4. Inter-VLAN Routing, HSRP and DHCP
Routing runs on the distribution switches (`ip routing`). HSRP version 2 provides the virtual gateway, and the active router for each VLAN matches its STP root.

| | VLAN 20 | VLAN 30 |
|:---|:---|:---|
| Virtual IP | `10.10.20.1` | `10.10.30.1` |
| SW-DIST-01 SVI / role | `10.10.20.2`, Active (priority 110) | `10.10.30.2`, Standby (100) |
| SW-DIST-02 SVI / role | `10.10.20.3`, Standby (100) | `10.10.30.3`, Active (priority 110) |

Both routers use `preempt`, so the higher-priority router reclaims Active after recovery.

* **VLAN 10 is deliberately not on HSRP.** `10.10.10.1` is SW-CORE-01's own management address, and a management VLAN does not need first-hop redundancy in this design.
* **DHCP** runs on both distribution switches with non-overlapping ranges, so clients still get leases if one switch fails. Pools hand out the HSRP virtual IP as the default router.

| Switch | Range served (each of VLAN 20 and 30) |
|:---|:---|
| SW-DIST-01 | `.100` to `.149` |
| SW-DIST-02 | `.150` to `.199` |

### 5. Switch Hardening & Access Control
* **Port security** on host-facing ports (the violation action is the default, `shutdown`):
  ```ios
  switchport mode access
  switchport nonegotiate
  switchport port-security
  switchport port-security maximum 2
  switchport port-security mac-address sticky
  spanning-tree portfast
  spanning-tree bpduguard enable
  ```
* **Attack surface reduction:** all unused access ports are mapped to VLAN 666 and shut down (`Fa0/21-24` on each access switch).
* **Administrative security:**
  * Console and VTY lines authenticate against the local user database (`login local`); VTY is SSH-only (`transport input ssh`) with `exec-timeout 15 0`.
  * SSHv2 with a 2048-bit RSA key; `no ip domain-lookup`; MOTD banner.
  * `enable secret` and local-user secrets stored as hashes (redacted in this repo).
  * No console line password is configured, since `login local` makes it unused and type 7 passwords are reversible.

### 6. Cabling Map

| From | To |
|:---|:---|
| SW-CORE-01 Gi1/0/1-2 | SW-CORE-02 Gi1/0/1-2 (`Po1`) |
| SW-DIST-01 Gi1/0/1-2 | SW-DIST-02 Gi1/0/1-2 (`Po2`) |
| SW-DIST-01 / SW-DIST-02 Gi1/0/3 | SW-CORE-01 |
| SW-DIST-01 / SW-DIST-02 Gi1/0/4 | SW-CORE-02 |
| SW-ACC-01 Gi0/1, Gi0/2 | SW-DIST-01 Gi1/0/5, SW-DIST-02 Gi1/0/5 |
| SW-ACC-02 Gi0/1, Gi0/2 | SW-DIST-01 Gi1/0/6, SW-DIST-02 Gi1/0/6 |

---

## ✅ Test Results

Run in Packet Tracer with PC-ENG (VLAN 20) on SW-ACC-01 and PC-CORP (VLAN 30) on SW-ACC-02.

| Test | Expected | Result |
|:---|:---|:---|
| SSHv2 and STP mode on all six switches | `SSH Enabled - version 2.0`, `rapid-pvst` | Pass (after fixing SW-CORE-02 RSA keys and converting both cores from PVST) |
| STP roots after the priority split | DIST-01 root for VLAN 20, DIST-02 root for VLAN 30 | Pass |
| Access uplink forwarding per VLAN | VLAN 20 on Gi0/1, VLAN 30 on Gi0/2 (both ACCs) | Pass |
| HSRP state | DIST-01 Active for 20 / Standby for 30, DIST-02 the reverse | Pass |
| DHCP on VLAN 20 and 30 | Leases in the correct subnet with the virtual IP as gateway | Pass (VLAN 20: `.150` and `.151`; VLAN 30: `.150`) |
| Gateway reachability | Reply from `10.10.20.1` and `10.10.30.1` | Pass |
| Inter-VLAN routing (PC-ENG to PC-CORP) | Reply at TTL 127 (one routed hop) | Pass |
| Failover 1: shut SW-DIST-01 `Gi1/0/5` (ACC-01 primary uplink) | VLAN 20 moves to Gi0/2; traffic keeps flowing | Pass: root port moved Gi0/1 to Gi0/2 (cost 4 to 7, via `Po2`); 0% loss at 1 packet per second |
| Failover 2: shut SW-DIST-01 `Gi1/0/1` (`Po2` member) | `Po2` stays up on one member | Pass: `Po2(SU)` with `Gi1/0/2(P)`; both members `(P)` after restore |
| Failover 3: power off SW-DIST-01 | HSRP VLAN 20 moves to SW-DIST-02; short outage while HSRP times out | **Pending** |

> Packet Tracer sends about one ping per second, so sub-second gaps can fall between packets. Results are recorded as "no loss observed at 1 packet per second", not "zero downtime".

---

## 🛠️ Verification & Runbook

```bash
# Spanning tree: roots and per-VLAN port roles
show spanning-tree summary
show spanning-tree vlan 20
show spanning-tree vlan 30

# LACP bundle state
show etherchannel summary
show etherchannel detail

# Trunks: encapsulation, allowed VLANs, native VLAN
show interfaces trunk

# First-hop redundancy and addressing
show standby brief
show ip interface brief
show ip dhcp binding
show ip dhcp pool

# Port security
show port-security
show port-security address
```

---

## 🧯 Troubleshooting Notes

* **`Po2` flapping or stuck with both members stand-alone (`I`).** Rebuild the bundle: shut the member ports, `no channel-group` on each, `no interface port-channel 2`, re-create it, re-add the members, then `no shutdown`. If it still will not form, run `write memory` on every switch and reopen the `.pkt` file.
* **Trunk port err-disables on the distribution tier.** The global `spanning-tree portfast default` / `spanning-tree portfast bpduguard default` settings can trip BPDU Guard when a switch connects. Fix with `spanning-tree portfast disable` (and `spanning-tree bpduguard disable`) on the trunk ports, and set explicit trunking (`switchport mode trunk`, `switchport nonegotiate`).
* **Native VLAN mismatch.** Both ends of every trunk must use native VLAN 999. Symptoms are `%CDP-4-NATIVE_VLAN_MISMATCH` logs and STP inconsistencies. Verify with `show interfaces trunk`.
* **Duplicate IPs.** A conflict between a static address and a DHCP lease shows up as intermittent pings. Keep the DHCP `excluded-address` ranges covering every static address; the split pools keep the two DHCP servers apart.
* **Mixed PVST and Rapid-PVST.** Switches fall back to 802.1D timers toward any `pvst` neighbor. Confirm every switch reports `Switch is in rapid-pvst mode`.
* **Packet Tracer quirks.**
  * `show running-config interface X` is rejected; use `show running-config | begin <InterfaceName>`.
  * `show lacp neighbor` is unsupported; use `show etherchannel summary` or `show etherchannel detail`.
  * `terminal length 0` is unsupported.
  * `show ip dhcp pool` reports a low excluded-address count and both distribution switches list the same bindings, which looks like a simulator display limitation. No duplicate leases were observed. On real IOS the split ranges behave as designed.

---

## 📂 Repository Structure

```text
├── .gitignore
├── README.md
├── topologies/
│   └── Enterprise-Campus-Switching-Lab.pkt  <-- Packet Tracer lab file
├── configs/
│   ├── core/
│   │   ├── SW-CORE-01.cfg
│   │   └── SW-CORE-02.cfg
│   ├── distribution/
│   │   ├── SW-DIST-01.cfg
│   │   └── SW-DIST-02.cfg
│   └── access/
│       ├── SW-ACC-01.cfg
│       └── SW-ACC-02.cfg
└── scripts/
    └── Core-Switch-Configs.txt              <-- Reusable hardening baseline template
```

> **Note:** Credentials in committed configs are replaced with `<REDACTED>` or `{INPUT_*}` placeholders. Learned sticky MAC addresses are removed from the exports. Never commit real secrets or hashes.
