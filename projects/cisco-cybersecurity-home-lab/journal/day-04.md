# Day 4 — Cisco Log Timestamps and Windows Connectivity ✅

**Project:** Cybersecurity Home Lab (15-day journal)  
**Focus:** Cisco syslog, clock correction, and IP connectivity  
**Status:** Console investigation and Windows connectivity follow-up completed

## Mission objective

Inspect the Catalyst 3750G's logging status and buffered events, investigate unreliable timestamps, correct the switch clock through the console, and verify that Cisco IOS recorded the change.

## November 10 — Console investigation

I had a Cisco USB console cable and deferred the MacBook Ethernet test while waiting for an adapter. I used the console to investigate the switch logs. On November 30, I tested Ethernet connectivity using a Windows PC.

## Commands used

```text
show logging
show clock detail
clock set HH:MM:SS DD Mon YYYY
show logging | include CLOCKUPDATE
```

On the MacBook, I used `date -u` to obtain the current UTC time before setting the switch clock.

## Results

| Check | Observation | Interpretation |
|---|---|---|
| Syslog status | Logging enabled | The switch records local events |
| Buffered events | 47 messages shown in the captured status | Local event history was available for review |
| Trap logging | Informational level; 51 message lines logged | This alone does not prove delivery to an external server |
| Interface events | Repeated `%LINK-3-UPDOWN` and `%LINEPROTO-5-UPDOWN` for `Gi2/0/2` | The port repeatedly disconnected and reconnected |
| Original clock | `Sun Mar 7 1993`; `No time source` | Existing timestamps were unreliable |
| Corrected clock | `Tue Nov 10 2026`; user configuration | Future events use a more useful manually set time |
| Verification event | `%SYS-6-CLOCKUPDATE` | Cisco IOS recorded the clock change |

## Investigation notes

The repeated `Gi2/0/2` down/up events could have been caused by cable reconnection, a connected device restarting, or an intermittent physical connection. They are **not evidence of a cyberattack by themselves**. A security analyst needs more context before classifying the cause.

The `6` in `%SYS-6-CLOCKUPDATE` identifies an informational event. The leading `*` on timestamps indicated the switch did not consider its time synchronized to a trusted source.

## What I learned

1. **Detection:** I noticed log timestamps reporting 1993.
2. **Investigation:** I checked the clock and found `No time source`.
3. **Correction:** I manually set the switch to the current UTC date and time.
4. **Verification:** I found the `%SYS-6-CLOCKUPDATE` event in the log buffer.
5. **Analysis:** I treated repeated link-state changes as evidence to investigate, not automatic proof of an attack.

Manual clock setting improves future timestamps, but it is not a replacement for NTP. The clock can drift or reset, and old log timestamps are not repaired automatically.

## Photo evidence

Public copies hide the Mac username and serial-device path while preserving the command results.

![Cisco logging status](../evidence/day4-01-logging-enabled.jpg)

![Repeated link-state events on Gi2/0/2](../evidence/day4-02-link-events.jpg)

![Unsynchronized 1993 switch clock](../evidence/day4-03-unsynchronized-clock.jpg)

![MacBook UTC time used as the manual source](../evidence/day4-04-mac-utc-source.jpg)

![Clock correction and verification](../evidence/day4-05-clock-correction.jpg)

![Recorded CLOCKUPDATE event](../evidence/day4-06-clockupdate-event.jpg)

## November 30 — Windows connectivity follow-up

Windows initially assigned itself a link-local address when it received no DHCP lease. I set a static address for the lab Ethernet adapter and configured the switch’s VLAN 1 management interface. `show ip interface brief` showed `Vlan1` with both status and protocol `up`. To test traffic back to the PC, I enabled an inbound Windows Firewall rule for ICMP echo requests.

| Ping source | Destination | Result |
| --- | --- | --- |
| Windows PC | Cisco router | 4 of 4 replies |
| Windows PC | Catalyst switch | 4 of 4 replies |
| Catalyst switch | Cisco router | 100% replies |
| Catalyst switch | Windows PC | 5 of 5 replies (1 ms minimum, 4 ms average, 9 ms maximum) |

Day 3 showed that the router and switch could discover each other. These pings added a separate check. Each listed destination received an IP packet and sent a reply. Starting a ping from the switch also tested whether Windows would answer an incoming request.

I ran `copy running-config startup-config`. IOS displayed `[OK]` and reported `0 bytes copied`. Whether the configuration survives a reboot remains unverified.

## Next — Day 5

Inspect logging settings on the router, compare both Cisco devices, and plan reliable NTP plus centralized log collection before sending events to a SIEM.