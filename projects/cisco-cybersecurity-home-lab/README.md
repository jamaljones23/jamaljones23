# 🔐 Cybersecurity Home Lab — 15-Day Build

**Status:** ✅ Days 1–5 complete · ⬜ Day 6 next  
**Focus:** Networking fundamentals → SIEM log monitoring → Windows Server & Active Directory

I'm documenting the process of building a small, isolated cybersecurity home lab using real Cisco hardware. The goal is to learn how devices communicate, collect and investigate security logs, and practice basic identity and access management.

> **Scope:** This is a learning environment, not a production network. The Cisco 1921 and Catalyst 3750G are legacy, out-of-support devices and will be kept behind the existing home network perimeter.

## ✅ Day 5 — VLAN 20 and access-port setup

I created `SECURITY_LAB` on the Catalyst 3750G and assigned the unused `Gi2/0/3` port to VLAN 20. I checked the VLAN table and the port’s switchport settings. Both showed VLAN 20. The router and Windows PC ports stayed on VLAN 1. Testing traffic between VLANs requires a live endpoint on the new port.

[Read the Day 5 journal and switch output](journal/day-05.md)

## ✅ Day 4 — Cisco log investigation and Windows connectivity

I used the console connection to inspect the Catalyst 3750G's logging status and event history. The logs showed repeated link-state changes on `Gi2/0/2` and timestamps from 1993. `show clock detail` confirmed that the switch had no synchronized time source.

I used the MacBook's current UTC time to set the switch clock manually, then verified the correction and found the resulting `%SYS-6-CLOCKUPDATE` event in the Cisco log buffer.

| Investigation | Result |
|---|---|
| Local logging | Enabled |
| Link events | Repeated `%LINK-3-UPDOWN` and `%LINEPROTO-5-UPDOWN` on `Gi2/0/2` |
| Original clock | March 1993; no time source |
| Corrected clock | November 10, 2026; user configured |
| Verification | `%SYS-6-CLOCKUPDATE` recorded |
| November 30 Windows follow-up | Windows reached the router and switch. The switch reached the router and Windows. All four ping tests returned 100% replies. |
| Switch configuration | The save command returned `[OK]` and reported `0 bytes copied`. Reload persistence is unverified. |

**Key lesson:** Reliable timestamps are essential for correlating events across network devices and a SIEM. Manual clock setting helps, but NTP is needed for ongoing synchronization.

[Read the complete Day 4 journal and view the evidence](journal/day-04.md)

## Lab journal

- [Day 1 — Console access and baseline checks](journal/day-01.md)
- [Day 2 — Switch stack, port, and VLAN inspection](journal/day-02.md)
- [Day 3 — Router-to-switch connectivity and interface diagnostics](journal/day-03.md)
- [Day 4 — Cisco log timestamps and Windows ping tests](journal/day-04.md)
- [Day 5 — VLAN 20 and access-port setup](journal/day-05.md)

## 🗓️ The next milestones

| Day | Mission | Status |
|---|---|---|
| 1 | Connect to both Cisco devices and record the baseline | ✅ Completed |
| 2 | Inspect the Catalyst switch stack, port status, and VLANs | ✅ Completed |
| 3 | Verify the router-to-switch link with CDP and interface diagnostics | ✅ Completed |
| 4 | Correct switch timestamps and verify isolated LAN connectivity with Windows | ✅ Completed |
| 5 | Create VLAN 20 and verify the access-port assignment | ✅ Completed |
| 6 | Test isolated IP connectivity | Windows checks completed in the Day 4 follow-up. MacBook Ethernet test pending. |
| 7–11 | Compare router and switch logging, plan NTP, and build a syslog collector and SIEM to investigate test events | ⬜ Planned |
| 12–14 | Build Windows Server/Active Directory and inspect security events | ⬜ Planned |
| 15 | Publish a documented incident investigation and lab walkthrough | ⬜ Planned |

## 🧭 Planned learning path

```mermaid
flowchart LR
    A["Cisco router + switch<br/>network basics"] --> B["Linux syslog<br/>collector"]
    B --> C["SIEM<br/>alerts + investigation"]
    C --> D["Windows Server<br/>Active Directory"]
    D --> E["Security events<br/>user changes + logins"]
```

This is the **planned** workflow, not a claim that the SIEM or AD lab already exists.

## 🔒 Safety and privacy

- Public evidence uses cropped or redacted images.
- No passwords, full configurations, device serial numbers, usernames, public IP addresses, or MAC addresses are intentionally published.
- Legacy Cisco management interfaces will not be exposed directly to the Internet.

*Learning portfolio: general educational use only.*