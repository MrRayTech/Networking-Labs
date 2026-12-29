# GNS3 and Wireshark — Network Lab Environment Setup

**Project type:** Guided CCST Networking environment setup  
**Environment:** GNS3, GNS3 VM, VMware Workstation and Wireshark  
**Status:** Environment setup verified, December 2026

## Objective

Establish a working network emulation environment with a VM and packet-capture tooling for future networking labs.

## Environment

```mermaid
flowchart LR
  G["GNS3 client"] --- V["GNS3 VM · VMware Workstation"]
  G --- W["Wireshark · capture interface"]
```

## Troubleshooting and setup

1. Reinstalled the GNS3 VM and selected VMware Workstation as the virtualization platform.
2. Resolved an old VM configuration conflict.
3. Verified that GNS3 and its VM showed green connection status.
4. Installed Wireshark and resolved application-path and capture-interface selection issues.
5. Verified the environment was ready for packet capture.

## Verification

| Item | Recorded result |
| --- | --- |
| GNS3 client/service | Green status |
| GNS3 VM | Green status |
| Wireshark application and interface selection | Configuration issue resolved |
| Practice capture analysis | Not documented in this case study |

The training record identifies project `CCST_GNS3_Setup_01` and capture filename `CCST_GNS3_Setup_01_Verified.pcapng`. The files have not been inspected or attached, so this record does not claim that specific packet contents were analyzed.

## Skills demonstrated

Virtual machine setup, GNS3 integration, application-path troubleshooting, capture-interface selection and environment validation.

## Evidence and scope

Guided training; not professional IT employment. This is a written record of reported practice, not a replacement for original lab files or screenshots. No original evidence files are attached.
