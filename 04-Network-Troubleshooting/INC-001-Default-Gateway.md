# INC-001 — Incorrect Default Gateway

**Project type:** Guided network troubleshooting incident  
**Environment:** Cisco Packet Tracer  
**Status:** Resolved, December 23, 2026

## Objective

Identify why a host on a separate subnet cannot reach a remote host and restore the approved endpoint configuration.

## Network context

```mermaid
flowchart LR
  C["PC3 · 192.168.1.128/25 subnet"] --- S["Local switch"]
  S ---|"Correct gateway .129"| R["Router"]
  R --- L["Other subnet"]
  L --- P["PC1"]
```

## Incident record

| Field | Documentation |
| --- | --- |
| Ticket | INC-001 |
| Affected endpoint | PC3 |
| Reported issue | PC3 cannot reach PC1 across the router. |
| Root cause | PC3 uses 192.168.1.140 instead of the approved default gateway. |
| Corrective action | Changed PC3's gateway to 192.168.1.129. |
| Status | Resolved — PC3 reached PC1. |

## Troubleshooting approach

1. Inspected endpoint IPv4 configuration with `ipconfig /all`.
2. Compared the configured gateway against the correct router interface address.
3. Isolated the discrepancy in the endpoint's gateway configuration.
4. Corrected the gateway and repeated the remote ping.

## Verification results

| Check | Before | After |
| --- | --- | --- |
| PC3 default gateway | 192.168.1.140 | 192.168.1.129 |
| PC3 to PC1 | Failed | Success |

The original fault was a gateway configuration discrepancy, not a need to replace the router.

## Skills demonstrated

IPv4 configuration review, gateway fault isolation, configuration correction, connectivity verification and incident documentation.

**Recorded checkpoint filename:** `CCST_PT02_Phase05_Troubleshooting_Complete.pkt`.

## Evidence and scope

Guided training; not professional IT employment. This is a written record of reported practice, not a replacement for original lab files or screenshots. No original evidence files are attached.
