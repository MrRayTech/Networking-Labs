# PT03 — DHCP Configuration, Lease Renewal and Routed Connectivity

**Project type:** Guided CCST Networking practice  
**Environment:** Cisco Packet Tracer / Cisco IOS  
**Status:** Phases 1–4 completed and saved, December 27, 2026

## Objective

Transition a working two-subnet network from static addressing to DHCP, configure separate address pools, verify assigned leases, and test the effect of releasing and renewing a client address.

## Network topology

```mermaid
flowchart TD
  F1["Finance PC1 · DHCP .40"] --- FS["Finance LAN"]
  F2["Finance PC2 · DHCP .41"] --- FS
  FS ---|"G0/0 · 192.168.20.33/27"| R["R1 · DHCP server"]
  R ---|"G0/1 · 192.168.20.97/27"| LS["Logistics LAN"]
  LS --- L1["Logistics PC3 · DHCP .104"]
  LS --- L2["Logistics PC4 · DHCP .105"]
```

| Setting | FINANCE pool | LOGISTICS pool |
| --- | --- | --- |
| Network | 192.168.20.32/27 | 192.168.20.96/27 |
| Mask | 255.255.255.224 | 255.255.255.224 |
| Default gateway | 192.168.20.33 | 192.168.20.97 |
| Excluded addresses | .33–.39 | .97–.103 |
| Available DHCP addresses | .40–.62 | .104–.126 |
| Actual reported leases | PC1 .40; PC2 .41 | PC3 .104; PC4 .105 |

## Work performed

1. Created a static-addressing baseline with routed connectivity between Finance and Logistics.
2. Configured excluded addresses and a DHCP pool for Finance, then configured both Finance PCs for automatic addressing.
3. Configured a separate Logistics pool and converted both Logistics PCs to DHCP.
4. Verified the configured pools, client bindings, and local and remote connectivity.
5. Released PC1's DHCP lease, observed its address change to 0.0.0.0, renewed the lease and verified that 192.168.20.40 and connectivity were restored.

## Verification results

| Test | Reported result |
| --- | --- |
| Finance client addresses | PC1 .40, PC2 .41 |
| Logistics client addresses | PC3 .104, PC4 .105 |
| DHCP pool inspection | Two pools verified |
| DHCP binding inspection | Four bindings verified |
| Local and cross-subnet pings | Success |
| PC1 after lease release | 0.0.0.0 |
| PC1 after lease renewal | 192.168.20.40 restored; connectivity restored |

## Skills demonstrated

IPv4 subnetting, DHCP pools and address exclusions, default gateway assignment, lease inspection, automatic client configuration, release/renew troubleshooting and verification.

## Evidence and scope

The completion and results come from the learner's reported phase checkpoints; this is not professional IT employment. The recorded static-baseline checkpoint is `CCST_PT03_Phase01_Static_Baseline.pkt`. Original project files and screenshots are not attached. No exact terminal output is fabricated. This guided DHCP lab is separate from the [independent Finance and Logistics static routing practical](../03-Independent-Portfolio-Projects/Finance-Logistics-Routed-Network.md).
