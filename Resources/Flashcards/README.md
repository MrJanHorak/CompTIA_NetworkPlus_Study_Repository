# Flashcards Guide for CompTIA Network+ N10-009

> Flashcards are the most effective tool for memorizing ports, acronyms, and technical definitions. This guide covers setup, card categories, and community resources.

---

## Why Flashcards Work

Flashcards leverage **Active Recall** — you force your brain to retrieve information rather than passively re-read it. Combined with **Spaced Repetition**, they ensure you review cards just before you forget them. This is the scientifically proven most efficient memorization method.

See [Study Strategies](../Study_Strategies.md) for the full science behind these techniques.

---

## Recommended Tool: Anki

**Anki** is free, open-source, and the gold standard for spaced repetition flashcards.

| Platform      | Download                                           |
| ------------- | -------------------------------------------------- |
| Windows / Mac | [ankiweb.net/downloads](https://apps.ankiweb.net/) |
| iPhone        | AnkiMobile (small one-time cost)                   |
| Android       | AnkiDroid (free)                                   |
| Web           | [ankiweb.net](https://ankiweb.net)                 |

### Basic Anki Setup

1. Download and install Anki
2. Create a new deck called `Network+ N10-009`
3. Add sub-decks (optional but recommended):
   - `Network+::Ports and Protocols`
   - `Network+::OSI Model`
   - `Network+::Subnetting`
   - `Network+::Wireless`
   - `Network+::Acronyms`
4. Study daily — target 15–20 minutes per session
5. Never skip a day during your final 2 weeks

---

## Suggested Card Categories and Quantities

### Category 1: Ports and Protocols (~40 cards)

One card per protocol — two formats:

**Format A:** Protocol name → Port number

> Front: `SSH`  
> Back: `TCP 22`

**Format B:** Port number → Protocol name

> Front: `Port 443`  
> Back: `HTTPS (HTTP over TLS/SSL)`

**Priority ports (memorize first):**

| Port    | Protocol             |
| ------- | -------------------- |
| 20/21   | FTP (data/control)   |
| 22      | SSH                  |
| 23      | Telnet               |
| 25      | SMTP                 |
| 53      | DNS (UDP/TCP)        |
| 67/68   | DHCP (server/client) |
| 80      | HTTP                 |
| 110     | POP3                 |
| 143     | IMAP                 |
| 161/162 | SNMP                 |
| 389     | LDAP                 |
| 443     | HTTPS                |
| 514     | Syslog               |
| 636     | LDAPS                |
| 3389    | RDP                  |

See the full list in [Ports and Protocols Cheat Sheet](../../Cheat_Sheets/Ports_and_Protocols.md).

---

### Category 2: OSI Model (~20 cards)

**Format A:** Layer number → Layer name + PDU

> Front: `OSI Layer 4`  
> Back: `Transport — PDU: Segment — TCP/UDP`

**Format B:** Protocol → OSI Layer

> Front: `Which OSI layer does TCP operate at?`  
> Back: `Layer 4 — Transport`

**Format C:** Device → OSI Layer

> Front: `Which OSI layer does a switch operate at?`  
> Back: `Layer 2 — Data Link`

---

### Category 3: Subnetting (~15 cards)

**Format A:** CIDR → Subnet Mask

> Front: `/26`  
> Back: `255.255.255.192` (Magic#: 64, usable: 62)

**Format B:** Subnet Mask → CIDR

> Front: `255.255.255.128`  
> Back: `/25` (Magic#: 128, usable: 126)

**Format C:** Subnetting word problem

> Front: `How many usable hosts in a /28?`  
> Back: `14 (2^4 - 2)`

---

### Category 4: Wireless Standards (~10 cards)

**Format:** Wi-Fi name → Key specs

> Front: `WiFi 6 (802.11ax)`  
> Back: `2.4/5/6 GHz, up to 9.6 Gbps, OFDMA, MU-MIMO, BSS Coloring`

Key standards to card: 802.11a, b, g, n, ac, ax, be  
See [Wireless Standards Cheat Sheet](../../Cheat_Sheets/Wireless_Standards.md).

---

### Category 5: Acronyms (~50 cards)

Download the official N10-009 Acronym List PDF from CompTIA and create one card per acronym.

**Priority acronyms:**

| Acronym | Expansion                                             |
| ------- | ----------------------------------------------------- |
| OSPF    | Open Shortest Path First                              |
| BGP     | Border Gateway Protocol                               |
| EIGRP   | Enhanced Interior Gateway Routing Protocol            |
| VXLAN   | Virtual Extensible LAN                                |
| SASE    | Secure Access Service Edge                            |
| ZTA     | Zero Trust Architecture                               |
| OFDMA   | Orthogonal Frequency Division Multiple Access         |
| MU-MIMO | Multi-User Multiple Input Multiple Output             |
| LACP    | Link Aggregation Control Protocol                     |
| BPDU    | Bridge Protocol Data Unit                             |
| STP     | Spanning Tree Protocol                                |
| RSTP    | Rapid Spanning Tree Protocol                          |
| TACACS+ | Terminal Access Controller Access-Control System Plus |
| RADIUS  | Remote Authentication Dial-In User Service            |
| PKI     | Public Key Infrastructure                             |

---

### Category 6: Protocols and Services (~20 cards)

**Format:** Protocol/service → Purpose + Port

> Front: `What is NTP and what port does it use?`  
> Back: `Network Time Protocol — synchronizes clocks. Port UDP 123`

Cover: DHCP, DNS, NTP, SNMP, Syslog, LDAP, LDAPS, FTP, SFTP, SCP, TFTP, SMTP, POP3, IMAP

---

## Pre-Made Community Decks

Search AnkiWeb for community-built decks:

1. Go to [ankiweb.net](https://ankiweb.net) → Get Shared
2. Search: `CompTIA Network+ N10-009`
3. Also search: `Network+ N10-008` for foundational material

> **Note:** Always verify pre-made decks against the official N10-009 objectives. Some community decks contain errors or outdated information.

---

## Quizlet

Quizlet is a good alternative to Anki, especially for beginners:

- Go to [quizlet.com](https://quizlet.com)
- Search: `CompTIA Network+ N10-009`
- Useful for study games and collaborative decks

---

## Flashcard Study Schedule

| Study Phase                | Anki Focus                                                   |
| -------------------------- | ------------------------------------------------------------ |
| Days 1–15 (Domain 1)       | OSI layers, subnetting, ports, DNS/DHCP                      |
| Days 16–30 (Domain 2)      | Wireless standards, cable categories, STP, routing protocols |
| Days 31–45 (Domains 3 & 4) | Security terms, encryption, VPN protocols, AAA               |
| Days 46–55 (Domain 5)      | CLI commands, troubleshooting steps                          |
| Days 56–60 (Final review)  | Heavy Anki — review every deck for 20 min/day                |

---

## The "Acronym Kill List" — CompTIA's List

CompTIA publishes an official list of every acronym that **could appear on the exam**. Download it:

[https://www.comptia.org/certifications/network](https://www.comptia.org/certifications/network) → Exam Resources → Acronym List

Create a card for every acronym you don't already know. Most candidates need cards for 30–50 of them.

---

Previous: [PBQ Strategies](../PBQ_Strategies.md) | Back to [Resources Overview](../../README.md#resources)
