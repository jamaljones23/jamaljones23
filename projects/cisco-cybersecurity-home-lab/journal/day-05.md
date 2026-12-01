# Day 5 — Cisco VLAN 20: Security Lab Segmentation

**Lab date:** December 1, 2026  
**Project:** 15-Day Cybersecurity Home Lab  
**Equipment:** Cisco Catalyst 3750G switch, Cisco 1921 router, Windows lab PC, MacBook with Cisco console cable  
**Result:** VLAN creation and access-port configuration **verified**; live inter-VLAN isolation test **not yet performed**.

## Goal

Introduce Layer 2 network segmentation safely by creating a dedicated `SECURITY_LAB` VLAN without disrupting the working Cisco router ↔ switch ↔ Windows PC network.

## Topology

```mermaid
flowchart TD
    R["Cisco 1921 Router"] <-->|"Gi0/1 ↔ Gi2/0/1"| S["Cisco Catalyst 3750G"]
    S <-->|"Gi2/0/2 • VLAN 1"| W["Windows Lab PC"]
    S -.->|"Gi2/0/3 • VLAN 20"| L["Future security lab endpoint"]
```

The connection to VLAN 20 is **planned**. Port `Gi2/0/3` had no active connected endpoint during inspection. The established router and Windows PC remain assigned to VLAN 1.

## Read-only checks performed

| Command | Evidence / finding |
|---|---|
| `show vtp status` | VTP version 1 running, **Server** mode, blank domain name shown |
| `show interfaces trunk` | No operational trunk ports listed at the time of testing |
| `show vlan brief` | Initially only VLAN 1 plus legacy default VLANs were listed |
| `show vlan brief` (after) | VLAN **20** named **SECURITY_LAB** appeared as `active` |
| `show interfaces gigabitEthernet2/0/3 switchport` | `Switchport: Enabled`; `Administrative Mode: static access`; access VLAN **20**; trunk negotiation **Off**; operational mode **down** (no active link) |

## Configuration performed

On the Cisco 3750G using local console access:

```text
enable
configure terminal
vlan 20
 name SECURITY_LAB
end

configure terminal
interface gigabitEthernet2/0/3
 switchport mode access
 switchport access vlan 20
end
```

This changed only the dedicated unused lab port. The active connections on `Gi2/0/1` (router) and `Gi2/0/2` (Windows PC) were left on VLAN 1.

## Save operation

```text
copy running-config startup-config
```

**Observed output:** `Building configuration... [OK]` followed by `0 bytes copied`. The CLI reported success; **persistence after reboot was not tested**, and saved startup configuration contents were not yet independently rechecked. On this Catalyst platform the normal-range VLAN database may also be stored separately as `vlan.dat`.

## Verification from the switch console

After the port assignment, `show vlan brief` listed `Gi2/0/3` under `20 SECURITY_LAB`. The router and Windows PC ports still appeared under VLAN 1. I then checked the individual port with `show interfaces gigabitEthernet2/0/3 switchport`.

```text
Name: Gi2/0/3
Switchport: Enabled
Administrative Mode: static access
Operational Mode: down
Negotiation of Trunking: Off
Access Mode VLAN: 20 (SECURITY_LAB)
```

The VLAN was active in the switch database. The port was down because it had no live endpoint. A traffic test between VLANs is still pending.

## What I learned

- **VLAN membership** groups switchports into separate Layer 2 broadcast domains.
- **VTP Server Mode** deserves care because VLAN information may be advertised to other Cisco switches when appropriate trunks and VTP peers exist.
- Setting a port to **static access** is different from proving an endpoint is connected; the port correctly showed operational mode `down` while unused.
- **Segmentation is not the same as a full security policy.** Routing, access control, firewall rules and real traffic tests matter when separate VLANs need to be protected.

## Still to test

- [ ] Re-open `show startup-config` and confirm the `Gi2/0/3` settings are present.
- [ ] Confirm the stored VLAN database and VLAN 20 after a later maintenance reboot (not necessary right now).
- [ ] Attach a dedicated lab endpoint to VLAN 20 and conduct an isolated connectivity test, without disturbing the Windows PC or home network.
- [ ] Continue toward **network logging and SIEM collection**, including interface and configuration-change events.

