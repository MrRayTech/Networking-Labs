# Independent Routed Network Practical — Finance and Logistics

**Project type:** Independent networking practical  
**Environment:** Cisco Packet Tracer  
**Status:** Completed; cross-subnet connectivity verified in practice, December 2026

## Objective

Design and configure two separate /27 subnets, assign valid host addresses and route traffic between them using a Cisco router. Use the first usable address in each subnet as the default gateway.

## Topology and addressing

```mermaid
flowchart TD
  A["Finance PC1<br/>192.168.20.40"] --- FS["Finance switch"]
  B["Finance PC2<br/>192.168.20.55"] --- FS
  FS ---|"G0/0 · 192.168.20.33/27"| R["Router"]
  R ---|"G0/1 · 192.168.20.97/27"| LS["Logistics switch"]
  LS --- C["Logistics PC3<br/>192.168.20.105"]
  LS --- D["Logistics PC4<br/>192.168.20.120"]
```

| Network | CIDR | Usable range | Broadcast | Default gateway |
| --- | --- | --- | --- | --- |
| Finance | 192.168.20.32/27 | .33–.62 | 192.168.20.63 | 192.168.20.33 |
| Logistics | 192.168.20.96/27 | .97–.126 | 192.168.20.127 | 192.168.20.97 |

All hosts used subnet mask 255.255.255.224. IP addresses are synthetic lab values.

| Host | IPv4 address | Gateway |
| --- | --- | --- |
| Finance PC1 | 192.168.20.40 | 192.168.20.33 |
| Finance PC2 | 192.168.20.55 | 192.168.20.33 |
| Logistics PC3 | 192.168.20.105 | 192.168.20.97 |
| Logistics PC4 | 192.168.20.120 | 192.168.20.97 |

## Work performed

- Calculated valid /27 subnet ranges, broadcast addresses and first usable gateway addresses.
- Selected valid host addresses for both departments.
- Configured the two router interfaces with the matching gateway addresses and subnet masks.
- Verified local connectivity in each department and tested communication across subnets.
- Added the correct gateway settings to the endpoint configurations and verified cross-subnet connectivity.

## Reported verification

| Test | Initial test | Final result |
| --- | --- | --- |
| PC1 to PC2 (within Finance) | Success | Success |
| PC3 to PC4 (within Logistics) | Success | Success |
| PC1 to PC3 (cross-subnet) | Failed | Success |
| PC1 to PC4 (cross-subnet) | Failed | Success |

Local traffic can be delivered within the same subnet. Hosts require a correctly configured gateway and working routing to communicate across these two subnets.

## Skills demonstrated

CIDR and subnet masks, network and broadcast calculation, IPv4 addressing, router interface configuration, gateway selection, routing, connectivity testing and fault isolation.

## Evidence and scope

This is a written record of the independent practice assessment and learner-reported test results. The original Packet Tracer project and screenshots have not yet been attached. It is not professional network administration experience.
