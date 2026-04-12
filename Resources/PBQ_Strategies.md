# PBQ Strategies for CompTIA Network+ N10-009

> Performance-Based Questions (PBQs) are interactive, scenario-driven questions. They account for a significant portion of exam points and require specific test-taking strategies.

---

## What Are PBQs?

PBQs are not multiple-choice questions. They simulate real-world tasks directly in the exam interface:

- Drag-and-drop diagrams (label a network topology, place devices)
- Fill-in-the-table tasks (complete a subnetting table, fill in a routing table)
- Drop-down selection (choose the correct configuration from a menu)
- Terminal/CLI interfaces (type commands to diagnose or fix a network)
- Firewall rule analysis (identify which rule blocks/allows traffic)
- WAP/router configuration screens (set an SSID, encryption type, channel)

PBQs appear at the **very beginning of the exam** and are often complex.

---

## The Critical Strategy: Skip and Save

### Why You Should Skip PBQs at the Start

PBQs are time traps. One PBQ can take 10–20 minutes if you are unsure.  
You have **90 minutes** for **90 questions** — that's 1 minute per question.

**Recommended approach:**

```
1.  Start exam
2.  When you encounter the first PBQ → click FLAG and move on
3.  Work through ALL multiple-choice questions first
4.  Return to PBQs with remaining time (target: 30–40 minutes remaining)
5.  With no time pressure, work through each PBQ calmly
```

### Why This Works

- Multiple-choice answers will sometimes give you context clues that remind you of PBQ content
- MC questions typically take 30–60 seconds; you'll finish ~75 of them before time is an issue
- Reduced anxiety leads to better performance on the harder interactive elements
- You are guaranteed maximum points on the easy questions first

> **The only exception:** If you are extremely confident you can complete a PBQ in under 2 minutes, go ahead. But don't linger.

---

## CLI Interface PBQs — Specific Tips

Some PBQs drop you into a simulated terminal or Cisco IOS interface.

### Type `?` or `help` First

On most interfaces, typing `?` will show available commands. The exam creators know you won't memorize every command perfectly.

```
Switch> ?           ← Show all available commands in this mode
Switch> show ?      ← Show all options for the 'show' command
```

### Common CLI PBQ Tasks

| Task                 | Commands to Use                                                                 |
| -------------------- | ------------------------------------------------------------------------------- |
| Identify IP config   | `ipconfig /all` (Windows), `ip addr` (Linux), `show ip interface brief` (Cisco) |
| Check routing table  | `route print` (Windows), `ip route` (Linux), `show ip route` (Cisco)            |
| Test connectivity    | `ping 192.168.1.1`                                                              |
| Find default gateway | `ipconfig` (Windows), `ip route show default` (Linux)                           |
| Check ARP cache      | `arp -a`                                                                        |
| VLAN configuration   | `show vlan brief` (Cisco), `show interfaces trunk`                              |
| Check DNS            | `nslookup hostname`, `dig hostname`                                             |

---

## Common PBQ Archetypes

The same categories of PBQs appear repeatedly across exam sessions.

### 1. Network Diagram / Topology Labeling

**What you see:** A partially filled-in network diagram. You drag device labels, VLAN numbers, or connection types to the correct locations.

**What to know:**

- OSI Layer → Device mapping (hub = L1, switch = L2, router = L3)
- Physical topology shapes (star, bus, ring, mesh)
- VLAN boundaries and trunk/access port placement
- DMZ placement (between two firewalls, or between firewall and router)

### 2. Subnetting Table Completion

**What you see:** A table with an IP address/prefix — you must fill in subnet address, broadcast address, first/last usable host, or CIDR mask.

**What to do:**

- Apply the Magic Number method from [Subnetting Reference](../Cheat_Sheets/Subnetting_Reference.md)
- Practice until you can complete any /25 through /30 in under 90 seconds

**Example:**

```
Given: 192.168.10.64/27
↓
Magic Number: 256 - 224 = 32
Block boundaries: 0, 32, 64, 96 ...
Network: 192.168.10.64
Broadcast: 192.168.10.95
First Host: 192.168.10.65
Last Host: 192.168.10.94
```

### 3. Firewall Rule Analysis

**What you see:** A table of ACL/firewall rules with source/destination IP, port, and action (allow/deny).

**What to know:**

- Rules are evaluated **top-down, first match wins**
- All ACLs end with an **implicit deny**
- Identify which rule would affect specific traffic (trace the packet through rules)
- Understand that `any` matches all, and more-specific rules should come before general ones

**Example question:** "Which rule blocks telnet traffic from 10.0.0.0/8 to the server at 172.16.1.10?"  
→ Look for a rule with port 23, source 10.0.0.0/8, destination 172.16.1.10, action DENY

### 4. WAP / Router Configuration Screen

**What you see:** A GUI or form resembling a wireless router admin page.

**What to configure:**

- SSID (network name)
- Security mode: Select **WPA3-Personal** (or WPA2 if WPA3 not available)
- Encryption: **AES/CCMP** (not TKIP)
- Channel: pick non-overlapping (1, 6, or 11 for 2.4 GHz)
- Disable WPS (vulnerability)

### 5. Cable and Connector Identification

**What you see:** Images or descriptions of cables, connectors, or port types. You match them to the correct category.

**What to know:**  
Review [Cabling Reference](../Cheat_Sheets/Cabling_Reference.md) cold:

- RJ-45 = Ethernet copper; RJ-11 = telephone
- LC = small SFP fiber; SC = square; ST = bayonet twist
- APC = green connector; UPC = blue
- Cat6a = 10 GbE up to 100m; Cat5e = 1 GbE up to 100m

### 6. Protocol / Service Matching

**What you see:** A scenario where you must choose which protocol, port, or service applies.

**What to know:**  
See [Ports and Protocols Cheat Sheet](../Cheat_Sheets/Ports_and_Protocols.md) — especially:

- DNS: UDP 53 / TCP 53
- DHCP: UDP 67/68
- SNMP: UDP 161/162
- Syslog: UDP 514
- LDAPS: TCP 636 (not 389)
- SSH: TCP 22; Telnet: TCP 23

---

## Diagnostic Elimination for PBQs

When you are unsure during a PBQ, work backwards:

1. **Identify what's broken** — read the scenario symptoms
2. **Map to the OSI layer** — what layer is the issue in?
3. **Eliminate obviously wrong choices**
4. **Apply the troubleshooting methodology** — identify, establish theory, test, ...
5. **Choose the action that solves at the right layer**

---

## Practice Recommendations

| Activity                        | Frequency                        |
| ------------------------------- | -------------------------------- |
| Cisco Packet Tracer labs        | 2–3 sessions/week during Phase 4 |
| Jason Dion's PBQ practice tests | Days 56–59 of study plan         |
| Manual subnetting drills        | Daily from Day 7 onward          |
| Cable and port photo quizzes    | 1–2 sessions/week during Phase 2 |

---

## Day-of Tips

- **Flag PBQs immediately** — do not spend more than 3–4 minutes on any one PBQ before moving on
- **Use process of elimination** on command-line PBQs — try `show ip route` if you're unsure; worst case it tells you it's incorrect
- **Read every scenario twice** — many PBQs contain the answer embedded in the setup
- **Time check at the 45-minute mark** — if more than 45 questions remain, increase pace on MC

---

Previous: [60-Day Study Plan](60_Day_Study_Plan.md) | Next: [Flashcards Guide](Flashcards/README.md)
