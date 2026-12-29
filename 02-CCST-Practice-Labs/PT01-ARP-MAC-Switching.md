# PT01 — ARP and MAC Address Learning

**Project type:** Guided CCST Networking practice  
**Environment:** Cisco Packet Tracer / Cisco IOS  
**Status:** Practical observations completed, December 2026

## Objective

Observe how a host learns IP-to-MAC mappings and how a switch learns source MAC addresses when devices communicate on a LAN.

## Lab topology (assigned design)

```mermaid
flowchart TD
  A["PC1 · host .10"] --- S["Cisco 2960 switch"]
  B["PC2 · host .20"] --- S
  C["PC3 · host .30"] --- S
```

The assigned exercise used three /24 endpoints on one switch. The full saved IP configuration and MAC addresses are not available in this record.

## Work performed

1. Generated traffic using local ping tests.
2. Viewed the endpoint ARP cache with `arp -a`.
3. Viewed learned switch addresses with `show mac address-table`.
4. Examined the VLAN, MAC address, entry type and port fields.
5. Observed that dynamic entries can age out.

## Recorded observations

| Test / command | Observed result |
| --- | --- |
| `arp -a` after ping | Learned IP-to-MAC entries appeared. |
| `show mac address-table` | Learned entries showed their associated VLAN, MAC address, type and port. |
| Entry aging | Dynamic mappings did not remain indefinitely. |

Actual MAC values and terminal output were not retained.

## Skills demonstrated

ARP caching, Layer 2 switching, MAC address learning, interpreting Cisco IOS output and using ICMP to generate test traffic.

## Evidence and scope

Guided training; not professional IT employment. This is a written record of reported practice, not a replacement for original lab files or screenshots. No original evidence files are attached.
