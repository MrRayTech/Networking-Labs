# PT02 — IPv4 Subnetting and Routed Connectivity

**Project type:** Guided CCST Networking practice  
**Environment:** Cisco Packet Tracer / Cisco IOS  
**Status:** Cross-subnet connectivity restored, December 2026

## Objective

Compare local network communication with routed communication, configure router interfaces and verify connectivity between two /25 networks.

## Routed lab design

```mermaid
flowchart TD
  A["PC1 · 192.168.1.10"] --- S1["SW1"]
  B["PC2 · 192.168.1.20"] --- S1
  S1 ---|"G0/0 · 192.168.1.1/25"| R["Cisco router"]
  R ---|"G0/1 · 192.168.1.129/25"| S2["SW2"]
  S2 --- C["PC3 · 192.168.1.130"]
```

The table reflects the assigned final design; original running configurations are not attached.

| Network | Usable hosts | Broadcast | Router gateway |
| --- | --- | --- | --- |
| 192.168.1.0/25 | .1–.126 | 192.168.1.127 | 192.168.1.1 |
| 192.168.1.128/25 | .129–.254 | 192.168.1.255 | 192.168.1.129 |

Both networks use subnet mask 255.255.255.128.

## Work performed

- Compared /24 and /25 masks and calculated subnet boundaries.
- Tested communication between endpoints in the same and different subnets.
- Compared endpoint ARP entries and the switch MAC table.
- Configured router interface addressing and enabled interfaces.
- Checked cabling, interface state and routing when communication failed.
- Repeated connectivity tests after completing the routed setup.

## Verification

| Test | Before routed setup | Later reported result |
| --- | --- | --- |
| PC1 to PC2 | Success | Success |
| PC1 to PC3 | Failed | Success |
| PC3 to PC1 | Failed | Reachable following gateway correction (INC-001) |
| PC1 to local gateway | Initially failed during configuration | Success |

During the setup, I observed both a ping timeout and a destination-unreachable response. Interface and cabling checks helped narrow the failure before restoring communication.

## Commands practiced

| Platform | Command | Purpose |
| --- | --- | --- |
| Packet Tracer PC | `ping` | Test connectivity |
| Packet Tracer PC | `arp -a` | Inspect cached address mappings |
| Cisco IOS | `show ip interface brief` | Check interface IP addresses and status |
| Cisco IOS | `show ip route` | Inspect routing information |
| Cisco IOS | `show mac address-table` | Check learned switch MAC addresses |

The related [INC-001 incident report](../04-Network-Troubleshooting/INC-001-Default-Gateway.md) documents the deliberate endpoint gateway fault separately.

## Skills demonstrated

CIDR, /25 subnetting, IPv4 configuration, routing, gateway verification, interface troubleshooting and before-and-after tests.

## Evidence and scope

Guided training; not professional IT employment. This is a written record of reported practice, not a replacement for original lab files or screenshots. No original evidence files are attached.
