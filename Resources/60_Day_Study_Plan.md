# 60-Day Study Plan for CompTIA Network+ N10-009

> Structured for students studying 1–2 hours per day. Adjust the pace based on your experience level.

---

## Before You Begin

1. Download the official **N10-009 Exam Objectives PDF** from comptia.org
2. Download the official **N10-009 Acronym List PDF** from comptia.org
3. Install **Cisco Packet Tracer** (free from netacad.com)
4. Set up **Anki** (free from ankiweb.net) for flashcards
5. Read [Study Strategies](Study_Strategies.md) first

---

## Phase 1: Networking Fundamentals (Days 1–15)

**Goal:** Master the foundational models, addressing, and protocols.

| Days  | Topics                                  | Activities                                                                                                                         |
| ----- | --------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| 1–2   | OSI Model (Layers 1–7)                  | Read [1.1 OSI/TCP-IP Models](../Domain_1_Networking_Fundamentals/1.1_OSI_and_TCPIP_Models.md); create flashcards for each layer    |
| 3–4   | TCP/IP Model + Encapsulation            | Complete Active Recall Questions from 1.1; watch Professor Messer on OSI                                                           |
| 5–6   | Network Topologies, SDN, Cloud          | Read [1.2 Topologies](../Domain_1_Networking_Fundamentals/1.2_Network_Topologies_and_Types.md); flashcards for SDN, IaaS/PaaS/SaaS |
| 7–9   | IPv4 Addressing + Subnetting            | Read [1.3 IP Addressing](../Domain_1_Networking_Fundamentals/1.3_IP_Addressing_IPv4_IPv6.md); practice Magic Number method daily   |
| 10    | IPv6 Addressing                         | Review IPv6 section of 1.3; write CIDR table from memory                                                                           |
| 11–12 | TCP, UDP, Ports + Protocols             | Read [1.4 Protocols and Ports](../Domain_1_Networking_Fundamentals/1.4_Protocols_and_Port_Numbers.md); create port flashcards      |
| 13–14 | Network Services (DNS, DHCP, NTP, SNMP) | Read [1.5 Network Services](../Domain_1_Networking_Fundamentals/1.5_Network_Services.md); practice DORA and DHCP troubleshooting   |
| 15    | Domain 1 Review                         | Write CIDR table + port list from memory; take 20-question Domain 1 quiz                                                           |

**Subnetting daily drill (Days 7–15):**  
Every day, solve 3–5 subnetting problems without the cheat sheet.  
Target: Solve any /25 through /30 problem in under 2 minutes by Day 15.

---

## Phase 2: Network Implementations (Days 16–30)

**Goal:** Understand routing, switching, wireless, and cabling.

| Days  | Topics                                       | Activities                                                                                                                        |
| ----- | -------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| 16–17 | Routing fundamentals, static routes          | Read [2.1 Routing](../Domain_2_Network_Implementations/2.1_Routing_Technologies.md); flashcards for OSPF, BGP, RIP AD values      |
| 18–19 | Dynamic routing protocols (OSPF, EIGRP, BGP) | Complete Active Recall Questions; watch Professor Messer routing video                                                            |
| 20–21 | VLANs + Trunking                             | Read [2.2 Switching](../Domain_2_Network_Implementations/2.2_Switching_Technologies.md); draw VLAN diagram                        |
| 22–23 | STP, Port Security, PoE                      | Flashcards for STP port states; violation modes                                                                                   |
| 24–25 | Wireless Standards (802.11)                  | Read [2.3 Wireless](../Domain_2_Network_Implementations/2.3_Wireless_Technologies.md); memorize standards table cold              |
| 26–27 | Wireless security + AP configuration         | Practice describing WPA2 vs WPA3 differences out loud (Feynman)                                                                   |
| 28–29 | Physical cabling + connectors                | Read [2.4 Physical Connectivity](../Domain_2_Network_Implementations/2.4_Physical_Connectivity.md); draw T568B pinout from memory |
| 30    | Domain 2 Review + Lab 02                     | Complete [Lab 02: VLAN and Trunking](../Labs/Lab_02_VLAN_and_Trunking.md); take 20-question Domain 2 quiz                         |

---

## Phase 3: Operations & Security (Days 31–45)

**Goal:** Learn network operations, BC/DR, remote access, and security concepts.

| Days  | Topics                                   | Activities                                                                                                                              |
| ----- | ---------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| 31–32 | Network monitoring + documentation       | Read [3.1 Monitoring](../Domain_3_Network_Operations/3.1_Network_Monitoring_and_Documentation.md); SNMP vs NetFlow vs Syslog            |
| 33–34 | Business Continuity + DR (RTO/RPO)       | Read [3.2 BC/DR](../Domain_3_Network_Operations/3.2_Business_Continuity_and_DR.md); define RTO and RPO in your own words                |
| 35    | Backup types + site redundancy           | Flashcards: full/incremental/differential; hot/warm/cold site                                                                           |
| 36–37 | VPN technologies + protocols             | Read [3.3 Remote Access](../Domain_3_Network_Operations/3.3_Remote_Access_and_Management.md); compare IPSec vs SSL VPN                  |
| 38    | RADIUS vs TACACS+ + MFA                  | Complete Active Recall Questions for 3.3; draw IPSec DORA process                                                                       |
| 39–40 | Security concepts — CIA, AAA, encryption | Read [4.1 Security Concepts](../Domain_4_Network_Security/4.1_Security_Concepts.md); flashcards for crypto algorithms                   |
| 41–42 | Threat types + attack methods            | Read [4.2 Threat Mitigation](../Domain_4_Network_Security/4.2_Threat_Mitigation.md); social engineering types                           |
| 43–44 | Secure architectures — ZTA, SASE, DMZ    | Read [4.3 Secure Architectures](../Domain_4_Network_Security/4.3_Secure_Network_Architectures.md); compare ZTA vs traditional perimeter |
| 45    | Domain 3 & 4 Review + Lab 03             | Complete [Lab 03: DHCP/DNS](../Labs/Lab_03_DHCP_and_DNS_Configuration.md); 20-question quiz on Domains 3 & 4                            |

---

## Phase 4: Troubleshooting + Labs (Days 46–55)

**Goal:** Master diagnostic tools, apply the methodology to complex scenarios, and complete hands-on labs.

| Days  | Topics                         | Activities                                                                                                                                                             |
| ----- | ------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 46–47 | Troubleshooting Methodology    | Read [5.1 Methodology](../Domain_5_Network_Troubleshooting/5.1_Troubleshooting_Methodology.md); recite all 7 steps                                                     |
| 48–49 | CLI Diagnostic Tools (Windows) | Read [5.2 CLI Tools](../Domain_5_Network_Troubleshooting/5.2_CLI_Diagnostic_Tools.md); run every command in a real terminal                                            |
| 50    | CLI Tools (Linux + Cisco IOS)  | Practice `traceroute`, `dig`, `ip addr` on Linux; Cisco `show` commands                                                                                                |
| 51–52 | Troubleshooting Scenarios      | Read [5.3 Scenarios](../Domain_5_Network_Troubleshooting/5.3_Troubleshooting_Scenarios.md); work through all practice drills                                           |
| 53    | Lab 04                         | Complete [Lab 04: CLI Diagnostic Drills](../Labs/Lab_04_CLI_Diagnostic_Drills.md)                                                                                      |
| 54    | Lab 05                         | Complete [Lab 05: Wireless AP Configuration](../Labs/Lab_05_Wireless_AP_Configuration.md)                                                                              |
| 55    | Lab 06 + Full Domain 5 Review  | Complete [Lab 06: Security ACL and Segmentation](../Labs/Lab_06_Security_ACL_and_Segmentation.md), then take a timed 30-question troubleshooting/security-focused quiz |

---

## Phase 5: Final Review + Exam Simulation (Days 56–60)

**Goal:** Validate readiness. Target 85%+ on every practice test.

| Day | Activity                                                                                     |
| --- | -------------------------------------------------------------------------------------------- |
| 56  | Full 90-question timed practice test (Dion or Professor Messer bank) — simulate real exam    |
| 57  | Review ALL incorrect answers from Day 56; revisit weak domain notes                          |
| 58  | Second full-length timed practice test — different question bank                             |
| 59  | PBQ simulation practice ([PBQ Strategies](PBQ_Strategies.md)); review acronym list           |
| 60  | Final light review: cheat sheets, mnemonics, OSI layers, ports, subnetting table from memory |

---

## Ongoing Daily Habits

Throughout all 60 days, every day:

- **Anki review:** 10–15 minutes before your main study session
- **Subnetting drill:** Solve 3 random subnet problems (until automatic)
- **Port recall:** Pick 5 random ports from the cheat sheet and verify you know them

---

## Adjusting the Timeline

| Experience               | Adjustment                                        |
| ------------------------ | ------------------------------------------------- |
| No networking background | Add 2 extra days per Phase; extend to 90 days     |
| A+ certified             | Skip Phase 1 review; 45-day plan possible         |
| Working network admin    | Focus heavily on Phases 4–5; 30-day plan feasible |
| Failed exam before       | Diagnose weak domains; focus 60–70% of time there |

---

Previous: [Recommended Resources](Recommended_Resources.md) | Next: [PBQ Strategies](PBQ_Strategies.md)
