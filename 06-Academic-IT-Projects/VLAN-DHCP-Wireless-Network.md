# CYB 210 — VLAN, DHCP and Wireless Network

**Project type:** Academic cybersecurity networking project  
**Environment:** Cisco Packet Tracer  
**Status:** Configuration work completed as coursework

## Objective

Configure segmented data, guest and video networks and provide wireless guest access with dynamic IPv4 addressing.

## Logical design

```mermaid
flowchart TD
  S["Managed switch"] --- D["VLAN 50 · Data"]
  S --- V["VLAN 80 · Video"]
  S --- G["VLAN 70 · Guest"]
  G --- R["Guest router · 192.168.70.1/24"]
  R -. "GuestNet · DHCP" .- W["Wireless guest clients"]
```

## Configuration record

| Component | Documented configuration |
| --- | --- |
| Data VLAN | 50 |
| Guest VLAN | 70 |
| Video VLAN | 80 |
| Guest router | 192.168.70.1/24 |
| DHCP starting address | 192.168.70.10 |
| Maximum guest DHCP users | 70 |
| Guest SSID | GuestNet |
| Guest switch port | Fa0/7 |
| Video switch ports | Fa0/8, Fa0/15, Fa0/16 |
| Student DNS | 192.168.9.100 |

The guest SSID was open as specified in the simulated coursework; an open wireless network is not a recommendation for production use.

## Work performed

- Configured VLAN segmentation and documented access-port assignments.
- Configured guest router addressing and its DHCP settings.
- Configured the guest wireless network and documented DNS addressing.

## Verification and limitations

The project records identify the configuration values above. Individual ping outputs, DHCP leases and final verification screenshots are not available here; successful tests are not claimed where they were not recorded.

## Skills demonstrated

VLAN segmentation, switch access ports, IPv4 addressing, DHCP, wireless configuration and network documentation.

## Evidence and scope

Academic cybersecurity coursework, not professional IT employment. The configuration and outcome are documented from prior project records; the original files and sanitized screenshots are not attached.
