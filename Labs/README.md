# Labs — Hands-On Practice for Network+ N10-009

> Hands-on practice is the single most effective way to move concepts from short-term memory to long-term retention. These labs are designed to reinforce the most heavily tested N10-009 objectives.

---

## Before You Start

### Required Software

| Tool                | Purpose                                     | Download                                                       |
| ------------------- | ------------------------------------------- | -------------------------------------------------------------- |
| Cisco Packet Tracer | Network simulation (routers, switches, APs) | [netacad.com](https://www.netacad.com) — free account required |
| Oracle VirtualBox   | VM hypervisor for OS-level labs             | [virtualbox.org](https://www.virtualbox.org)                   |
| Wireshark           | Packet capture for protocol analysis        | [wireshark.org](https://www.wireshark.org)                     |

### Optional (Advanced)

| Tool               | Purpose                              |
| ------------------ | ------------------------------------ |
| GNS3               | Advanced multi-vendor emulation      |
| EVE-NG             | Professional-grade network emulation |
| Windows Server ISO | DHCP/DNS server labs                 |
| Ubuntu Server ISO  | Linux-based server labs              |

---

## Lab List

| Lab                                               | Title                           | Domain Alignment            | Estimated Time |
| ------------------------------------------------- | ------------------------------- | --------------------------- | -------------- |
| [Lab 01](Lab_01_Home_Lab_Setup.md)                | Home Lab Setup                  | All domains                 | 30–60 min      |
| [Lab 02](Lab_02_VLAN_and_Trunking.md)             | VLAN and Trunking Configuration | Domain 2 — Switching        | 45–60 min      |
| [Lab 03](Lab_03_DHCP_and_DNS_Configuration.md)    | DHCP and DNS Configuration      | Domain 1 — Network Services | 45–60 min      |
| [Lab 04](Lab_04_CLI_Diagnostic_Drills.md)         | CLI Diagnostic Drills           | Domain 5 — Troubleshooting  | 60–90 min      |
| [Lab 05](Lab_05_Wireless_AP_Configuration.md)     | Wireless AP Configuration       | Domain 2 — Wireless         | 45–60 min      |
| [Lab 06](Lab_06_Security_ACL_and_Segmentation.md) | Security ACL and Segmentation   | Domain 4 — Security         | 60–90 min      |
| [Lab 07](Lab_07_SNMP_Monitoring.md)               | SNMP Monitoring                 | Domain 3 — Operations       | 45–60 min      |

---

## Lab Objectives Alignment

| N10-009 Objective                    | Covered In                      |
| ------------------------------------ | ------------------------------- |
| 1.4 — Protocols and Port Numbers     | Lab 04 (port scanning, netstat) |
| 1.5 — Network Services (DHCP, DNS)   | Lab 03                          |
| 2.2 — Switching Technologies (VLANs) | Lab 02                          |
| 2.3 — Wireless Standards             | Lab 05                          |
| 3.1 — Network Monitoring (SNMP)      | Lab 07                          |
| 4.2 — Threat Mitigation              | Lab 06                          |
| 4.3 — Secure Network Architectures   | Lab 06                          |
| 5.1 — Troubleshooting Methodology    | Lab 04                          |
| 5.2 — Diagnostic CLI Tools           | Lab 04                          |

---

## How to Approach Labs

1. **Read the objective section** before touching any device or simulator
2. **Attempt without hints** — actively struggle before looking at solutions
3. **Verify your work** before moving to the next step
4. **Break things intentionally** — misconfigure something, then fix it
5. **Document** what you did and what output you observed

---

## Recommended Order

Work through labs aligned to your current study phase, as suggested in the [60-Day Study Plan](../Resources/60_Day_Study_Plan.md):

- **Day 1 (always):** Lab 01 — Get your environment set up
- **Phase 2 completion (Day 30):** Lab 02 — VLANs
- **Phase 3 completion (Day 45):** Lab 03 — DHCP/DNS
- **Phase 4 (Days 53–55):** Lab 04, Lab 05, and Lab 06
- **Phase 5 (Days 56–60):** Final review and exam simulation

---

Next: [Lab 01 — Home Lab Setup](Lab_01_Home_Lab_Setup.md)
