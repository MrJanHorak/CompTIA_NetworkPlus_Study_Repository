# CompTIA Network+ Study Repository

![Exam Code](https://img.shields.io/badge/Exam%20Code-N10--009-blue)
![Version](<https://img.shields.io/badge/Version-N10--009%20(2024)-green>)
![Status](https://img.shields.io/badge/Status-Active-brightgreen)

> A structured, evidence-based study framework for the CompTIA Network+ N10-009 certification exam.

---

## Purpose

This repository provides a complete, community-maintained study resource for students preparing for the **CompTIA Network+ N10-009** certification. It integrates technical reference material with proven cognitive science learning strategies — spaced repetition, active recall, and the Feynman Technique — to move students beyond rote memorization toward genuine, exam-ready mastery.

Whether you are a first-time IT student, a help desk professional moving into network administration, or an experienced technician validating your skills, this resource is designed to serve as your primary study hub.

> **Exam Version Note:** This repository is aligned with the **N10-009** objectives (launched June 2024). The N10-008 version retired on December 20, 2024. All content here reflects the updated N10-009 curriculum.

---

## Who This Is For

- Students pursuing their first networking certification
- A+ certified professionals expanding into networking
- Self-taught technicians who need a structured study path
- Network administrators validating foundational skills
- Instructors looking for a classroom-ready framework

---

## Exam Overview

| Property               | Detail                                                             |
| ---------------------- | ------------------------------------------------------------------ |
| Exam Code              | N10-009                                                            |
| Number of Questions    | Maximum 90                                                         |
| Question Types         | Multiple choice, drag-and-drop, Performance-Based Questions (PBQs) |
| Time Limit             | 90 minutes                                                         |
| Passing Score          | 720 (on a scale of 100–900)                                        |
| Recommended Experience | 9–12 months of networking experience                               |

### Domain Weighting

| Domain | Title                   | Weight |
| ------ | ----------------------- | ------ |
| 1.0    | Networking Fundamentals | 23%    |
| 2.0    | Network Implementations | 20%    |
| 3.0    | Network Operations      | 19%    |
| 4.0    | Network Security        | 14%    |
| 5.0    | Network Troubleshooting | 24%    |

> **Key Insight for N10-009:** Troubleshooting (Domain 5.0) carries the highest weight at 24%. Unlike previous versions, troubleshooting concepts are also woven throughout all other domains — reflecting the real-world reality that diagnostics and remediation are inseparable from implementation and operations.

---

## Table of Contents

- [How to Use This Repository](#how-to-use-this-repository)
- [Repository Structure](#repository-structure)
- [Domain 1: Networking Fundamentals](#domain-10--networking-fundamentals-23)
- [Domain 2: Network Implementations](#domain-20--network-implementations-20)
- [Domain 3: Network Operations](#domain-30--network-operations-19)
- [Domain 4: Network Security](#domain-40--network-security-14)
- [Domain 5: Network Troubleshooting](#domain-50--network-troubleshooting-24)
- [Cheat Sheets](#cheat-sheets)
- [Resources](#resources)
- [Labs](#labs)
- [Recommended Study Schedule](#recommended-study-schedule)
- [Contributing](#contributing)

---

## How to Use This Repository

### Recommended Path for New Students

1. **Start with the Study Strategies guide → [Resources/Study_Strategies.md](Resources/Study_Strategies.md)**  
   Understand _how_ to learn before diving into _what_ to learn.

2. **Work through each domain in order**  
   Each domain folder contains objective-aligned notes. Read one domain section per study session.

3. **After each section, drill the Cheat Sheets**  
   The `Cheat_Sheets/` folder contains condensed tables for fast review.

4. **Set up your flashcard system**  
   Use the guidance in [Resources/Flashcards/README.md](Resources/Flashcards/README.md) to build or import Anki/Quizlet decks.

5. **Follow the 60-Day Study Plan**  
   See [Resources/60_Day_Study_Plan.md](Resources/60_Day_Study_Plan.md) for a structured day-by-day roadmap.

6. **Run practice exams** (see [Resources/Recommended_Resources.md](Resources/Recommended_Resources.md)) until you score **85%+ consistently**.

7. **Do at least three labs** from the `Labs/` directory to convert knowledge into hands-on skill.

8. **Study PBQ strategies** in [Resources/PBQ_Strategies.md](Resources/PBQ_Strategies.md) before the exam.

---

## Repository Structure

```
Network+ Resources/
├── README.md                                    ← You are here
├── CONTRIBUTING.md                              ← How to contribute
├── LICENSE
│
├── Domain_1_Networking_Fundamentals/            ← 23% of exam
│   ├── README.md
│   ├── 1.1_OSI_and_TCPIP_Models.md
│   ├── 1.2_Network_Topologies_and_Types.md
│   ├── 1.3_IP_Addressing_IPv4_IPv6.md
│   ├── 1.4_Protocols_and_Port_Numbers.md
│   └── 1.5_Network_Services.md
│
├── Domain_2_Network_Implementations/           ← 20% of exam
│   ├── README.md
│   ├── 2.1_Routing_Technologies.md
│   ├── 2.2_Switching_Technologies.md
│   ├── 2.3_Wireless_Technologies.md
│   └── 2.4_Physical_Connectivity.md
│
├── Domain_3_Network_Operations/                ← 19% of exam
│   ├── README.md
│   ├── 3.1_Network_Monitoring_and_Documentation.md
│   ├── 3.2_Business_Continuity_and_DR.md
│   └── 3.3_Remote_Access_and_Management.md
│
├── Domain_4_Network_Security/                  ← 14% of exam
│   ├── README.md
│   ├── 4.1_Security_Concepts.md
│   ├── 4.2_Threat_Mitigation.md
│   └── 4.3_Secure_Network_Architectures.md
│
├── Domain_5_Network_Troubleshooting/           ← 24% of exam
│   ├── README.md
│   ├── 5.1_Troubleshooting_Methodology.md
│   ├── 5.2_CLI_Diagnostic_Tools.md
│   └── 5.3_Troubleshooting_Scenarios.md
│
├── Cheat_Sheets/                               ← Quick-reference tables and mnemonics
│   ├── OSI_Model_Reference.md
│   ├── Ports_and_Protocols.md
│   ├── Subnetting_Reference.md
│   ├── Wireless_Standards.md
│   ├── Cabling_Reference.md
│   ├── CLI_Commands.md
│   ├── Routing_and_Switching_Reference.md
│   └── Troubleshooting_Flow_Reference.md
│
├── Resources/                                  ← Learning tools and external links
│   ├── README.md
│   ├── Study_Strategies.md
│   ├── Recommended_Resources.md
│   ├── 60_Day_Study_Plan.md
│   ├── PBQ_Strategies.md
│   ├── I_Passed/
│   │   └── README.md
│   └── Flashcards/
│       └── README.md
│
└── Labs/                                       ← Hands-on exercises
    ├── README.md
    ├── Lab_01_Home_Lab_Setup.md
    ├── Lab_02_VLAN_and_Trunking.md
    ├── Lab_03_DHCP_and_DNS_Configuration.md
    ├── Lab_04_CLI_Diagnostic_Drills.md
   ├── Lab_05_Wireless_AP_Configuration.md
   ├── Lab_06_Security_ACL_and_Segmentation.md
   └── Lab_07_SNMP_Monitoring.md
```

---

## Domain 1.0 — Networking Fundamentals (23%)

| Objective | Topic                                                           |
| --------- | --------------------------------------------------------------- |
| 1.1       | Compare and contrast the OSI and TCP/IP models                  |
| 1.2       | Explain common network topologies and types                     |
| 1.3       | Summarize IPv4 and IPv6 addressing and subnetting               |
| 1.4       | Explain common protocols and their port numbers                 |
| 1.5       | Explain the function of network services (DNS, DHCP, NTP, etc.) |

→ [Open Domain 1 Folder](Domain_1_Networking_Fundamentals/)

---

## Domain 2.0 — Network Implementations (20%)

| Objective | Topic                                                     |
| --------- | --------------------------------------------------------- |
| 2.1       | Routing technologies and static/dynamic routing protocols |
| 2.2       | Switching technologies, VLANs, and STP                    |
| 2.3       | Wireless technologies, standards, and configuration       |
| 2.4       | Physical connectivity — cabling, connectors, and media    |

→ [Open Domain 2 Folder](Domain_2_Network_Implementations/)

---

## Domain 3.0 — Network Operations (19%)

| Objective | Topic                                              |
| --------- | -------------------------------------------------- |
| 3.1       | Network monitoring, documentation, and policies    |
| 3.2       | Business continuity and disaster recovery concepts |
| 3.3       | Remote access technologies and management          |

→ [Open Domain 3 Folder](Domain_3_Network_Operations/)

---

## Domain 4.0 — Network Security (14%)

| Objective | Topic                                                   |
| --------- | ------------------------------------------------------- |
| 4.1       | Common security concepts, frameworks, and terminology   |
| 4.2       | Threat types, attack vectors, and mitigation strategies |
| 4.3       | Secure network architectures (ZTA, SASE, DMZ, etc.)     |

→ [Open Domain 4 Folder](Domain_4_Network_Security/)

---

## Domain 5.0 — Network Troubleshooting (24%)

| Objective | Topic                                                |
| --------- | ---------------------------------------------------- |
| 5.1       | CompTIA troubleshooting methodology                  |
| 5.2       | Command-line diagnostic tools and their usage        |
| 5.3       | Complex connectivity and performance troubleshooting |

→ [Open Domain 5 Folder](Domain_5_Network_Troubleshooting/)

---

## Cheat Sheets

Quick-reference documents designed for rapid review sessions and last-minute cramming.

| Document                                                                           | Contents                                                         |
| ---------------------------------------------------------------------------------- | ---------------------------------------------------------------- |
| [OSI Model Reference](Cheat_Sheets/OSI_Model_Reference.md)                         | All 7 layers with PDUs, devices, and protocols; mnemonics        |
| [Ports & Protocols](Cheat_Sheets/Ports_and_Protocols.md)                           | All required port numbers grouped by function with memory aids   |
| [Subnetting Reference](Cheat_Sheets/Subnetting_Reference.md)                       | Magic Number method, CIDR table, practice problems               |
| [Wireless Standards](Cheat_Sheets/Wireless_Standards.md)                           | 802.11 standards, frequency bands, channels, security protocols  |
| [Cabling Reference](Cheat_Sheets/Cabling_Reference.md)                             | T568A/B pinouts, cable categories, fiber types, connectors       |
| [CLI Commands](Cheat_Sheets/CLI_Commands.md)                                       | All testable commands with syntax and diagnostic use cases       |
| [Routing and Switching Reference](Cheat_Sheets/Routing_and_Switching_Reference.md) | Domain 2 quick compare: routing protocols, VLAN/trunk/STP, VXLAN |
| [Troubleshooting Flow Reference](Cheat_Sheets/Troubleshooting_Flow_Reference.md)   | Domain 5 symptom-first triage flow and fix mapping               |

---

## Resources

| Document                                                    | Contents                                                       |
| ----------------------------------------------------------- | -------------------------------------------------------------- |
| [Study Strategies](Resources/Study_Strategies.md)           | Spaced repetition, active recall, Feynman Technique, Pomodoro  |
| [Recommended Resources](Resources/Recommended_Resources.md) | Vetted courses, textbooks, practice exam banks, and free tools |
| [60-Day Study Plan](Resources/60_Day_Study_Plan.md)         | Day-by-day structured roadmap for exam preparation             |
| [PBQ Strategies](Resources/PBQ_Strategies.md)               | Tactics for Performance-Based Questions; common PBQ archetypes |
| [Flashcard Guide](Resources/Flashcards/README.md)           | How to build and use Anki/Quizlet decks for Network+           |
| [I Passed Submissions](Resources/I_Passed/README.md)        | Community pass reports with practical exam-day lessons         |

---

## Labs

| Lab                                                                                 | Skills Practiced                                                 | Tools Required                  |
| ----------------------------------------------------------------------------------- | ---------------------------------------------------------------- | ------------------------------- |
| [Lab 01: Home Lab Setup](Labs/Lab_01_Home_Lab_Setup.md)                             | VirtualBox setup, VM creation, Packet Tracer install             | VirtualBox, Cisco Packet Tracer |
| [Lab 02: VLAN & Trunking](Labs/Lab_02_VLAN_and_Trunking.md)                         | VLAN creation, trunk ports, inter-VLAN routing                   | Cisco Packet Tracer             |
| [Lab 03: DHCP & DNS](Labs/Lab_03_DHCP_and_DNS_Configuration.md)                     | DHCP pools, DNS records (A, AAAA, MX, CNAME), nslookup           | VirtualBox or Packet Tracer     |
| [Lab 04: CLI Diagnostics](Labs/Lab_04_CLI_Diagnostic_Drills.md)                     | ping, tracert, netstat, arp, ipconfig, nslookup                  | Any OS terminal                 |
| [Lab 05: Wireless AP Config](Labs/Lab_05_Wireless_AP_Configuration.md)              | SSID, WPA3, channel selection, AP hardening                      | Cisco Packet Tracer             |
| [Lab 06: Security ACL & Segmentation](Labs/Lab_06_Security_ACL_and_Segmentation.md) | Standard/extended ACLs, segmentation validation, least privilege | Cisco Packet Tracer             |
| [Lab 07: SNMP Monitoring](Labs/Lab_07_SNMP_Monitoring.md)                           | SNMPv2c/v3 config, traps, MIB walk, NMS concepts                 | Cisco Packet Tracer             |

---

## Recommended Study Schedule

This schedule uses spaced repetition intervals proven by cognitive science research to maximize long-term retention.

| Review        | Timing                      | Activity                                        |
| ------------- | --------------------------- | ----------------------------------------------- |
| First Review  | Within 24 hours of learning | Summarize key points; create initial flashcards |
| Second Review | 3 days later                | Active recall — test without notes              |
| Third Review  | 7 days later                | Practice questions or "blurting" exercise       |
| Fourth Review | 14 days later               | Integrate into a full domain review session     |
| Fifth Review  | 30 days later               | Timed mock exam validation                      |

**60-Day Timeline for students studying 1–2 hours per day:**

- **Days 1–15:** Domain 1 (Networking Fundamentals) + daily flashcard drills
- **Days 16–30:** Domain 2 (Network Implementations) + basic Packet Tracer labs
- **Days 31–45:** Domains 3 & 4 (Operations & Security) + CLI practice
- **Days 46–55:** Full Domain 5 (Troubleshooting) + advanced lab scenarios
- **Days 56–60:** Full mock exams; PBQ simulation sessions; final review

→ See the full [60-Day Study Plan](Resources/60_Day_Study_Plan.md) for a day-by-day breakdown.

---

## Contributing

Contributions are welcome and encouraged. See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on submitting corrections, adding new content, or sharing flashcard decks.

**This repository is not affiliated with or endorsed by CompTIA. All exam objectives referenced are the property of CompTIA.**
