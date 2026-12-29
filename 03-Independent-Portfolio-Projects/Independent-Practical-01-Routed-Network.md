# Independent Practical 01 — Two Routed Subnets

**Project type:** Independent networking practical  
**Environment:** Cisco Packet Tracer  
**Status:** Completed; cross-subnet connectivity verified, December 2026

## Objective

Independently configure routing between two initially isolated groups of endpoints and verify communication.

## Topology

```mermaid
flowchart TD
  A["PC1"] --- S1["Local network A"]
  B["PC2"] --- S1
  S1 ---|"G0/0 · 192.168.50.1"| R["Cisco router"]
  R ---|"G0/1 · 192.168.50.65"| S2["Local network B"]
  S2 --- C["PC3"]
  S2 --- D["PC4"]
```

## Work performed

- Established the two endpoint groups and tested their initial connectivity.
- Configured router G0/0 with 192.168.50.1 and G0/1 with 192.168.50.65.
- Completed the routed configuration and verified traffic across the router.

Full endpoint addressing and subnet masks were not retained in the available record.

## Verification results

| Test | Initial result | Final result |
| --- | --- | --- |
| PC1 to PC2 | Success | Local network already working |
| PC3 to PC4 | Success | Local network already working |
| PC1 to PC3 | Failed | Cross-subnet connectivity reported successful |
| PC1 to PC4 | Failed | Cross-subnet connectivity reported successful |

## Skills demonstrated

Independent network design, router interface addressing, subnet isolation, routed connectivity, connectivity testing and verification.

## Evidence and scope

Independent practice exercise in a simulated network, not professional IT employment. Results are based on my reported connectivity tests; original Packet Tracer files and screenshots are not attached.
