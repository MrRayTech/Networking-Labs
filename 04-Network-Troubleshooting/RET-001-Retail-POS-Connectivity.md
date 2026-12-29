# Retail IT Help Desk: POS Connectivity Incident (RET-001)

**Project type:** Guided, hands-on retail help desk training lab  
**Environment:** Cisco Packet Tracer; simulated support call  
**Status:** Resolved and documented, December 2026

## Objective

Practice diagnosing a retail register that cannot communicate with a corporate support network. The lab uses ordinary Packet Tracer PCs to represent point-of-sale (POS) endpoints; it does not run a real payment application or connect to a live retailer.

## Network topology

```mermaid
flowchart TD
  HD["HELP-DESK PC<br/>192.168.10.10/24"] ---|"Corporate LAN · G0/0"| R["R1 (Cisco 2911)<br/>G0/0: 192.168.10.1/24<br/>G0/1: 192.168.20.1/24"]
  R ---|"Retail LAN · G0/1"| S["Cisco 2960 switch"]
  S --- P1["POS-01<br/>192.168.20.10"]
  S --- P2["POS-02<br/>192.168.20.20"]
  S --- M["STORE-MANAGER<br/>192.168.20.30"]
```

All addresses shown are fictional lab addresses.

| Endpoint | IPv4 address | Subnet mask | Approved default gateway |
| --- | --- | --- | --- |
| HELP-DESK | 192.168.10.10 | 255.255.255.0 | 192.168.10.1 |
| POS-01 | 192.168.20.10 | 255.255.255.0 | 192.168.20.1 |
| POS-02 | 192.168.20.20 | 255.255.255.0 | 192.168.20.1 |
| STORE-MANAGER | 192.168.20.30 | 255.255.255.0 | 192.168.20.1 |

## Incident record

| Field | Documentation |
| --- | --- |
| Ticket | RET-001 |
| Affected endpoint | POS-02 |
| Reported issue | Register cannot connect to corporate services; customers are waiting. |
| Root cause | Incorrect IPv4 default gateway: 192.168.20.254. |
| Corrective action | Corrected the simulated POS-02 default gateway to 192.168.20.1. |
| Status | Closed — network connectivity restored. |

### Troubleshooting approach

1. Asked the simulated store user whether they had already restarted the register.
2. Confirmed the reported Ethernet connection and link light.
3. Requested the device's IPv4 address, subnet mask and default gateway.
4. Compared the reported settings against approved lab addressing documentation.
5. Tested local and corporate connectivity from POS-02 before changing any settings.
6. Considered who was authorized to correct the configuration, then applied the approved gateway in the lab.
7. Repeated connectivity tests and documented the resolution.

### Verification results

| Destination from POS-02 | Before correction | After correction |
| --- | --- | --- |
| POS-01 — 192.168.20.10 | Success | Success (reported) |
| Incorrect gateway — 192.168.20.254 | Timed out | Not applicable |
| Correct gateway — 192.168.20.1 | Success | Success (reported) |
| HELP-DESK — 192.168.10.10 | Timed out | Success (reported) |

The successful ping to the correct gateway **before** changing the configuration confirmed local connectivity. The failed corporate ping showed that off-subnet communication was not functioning. Restoring the approved default gateway and repeating the corporate ping demonstrated network-level recovery.

In a live support environment, I would also request confirmation that the register application works and follow the organization's incident priority and escalation procedures. Application-level recovery was not tested in this simulated lab.

## Skills demonstrated

- IPv4 addressing, routing and default gateway troubleshooting
- Structured problem isolation and support-call information gathering
- Configuration comparison, authorization awareness and corrective action
- Cisco IOS interface descriptions and configuration verification (`show running-config`)
- Before-and-after ping testing and ticket documentation

## Evidence and scope

The topology and results are documented from the completed guided exercise and learner-reported Packet Tracer tests. Original .pkt files and screenshots have not yet been attached. No real customer, retailer, payment-system or production network data is included. This is training experience, not professional POS support employment.
