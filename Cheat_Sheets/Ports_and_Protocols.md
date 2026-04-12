# Cheat Sheet: Ports and Protocols

> All ports required for the N10-009 exam. Grouped by function for better recall.

---

## Master Port Table

| Port | Protocol        | Transport | Category                      |
| ---- | --------------- | --------- | ----------------------------- |
| 20   | FTP-DATA        | TCP       | File Transfer                 |
| 21   | FTP             | TCP       | File Transfer                 |
| 22   | SSH / SFTP      | TCP       | Remote Access / File Transfer |
| 23   | Telnet          | TCP       | Remote Access (Legacy)        |
| 25   | SMTP            | TCP       | Email                         |
| 49   | TACACS+         | TCP       | Authentication (AAA)          |
| 53   | DNS             | UDP/TCP   | Network Services              |
| 67   | DHCP (Server)   | UDP       | Network Services              |
| 68   | DHCP (Client)   | UDP       | Network Services              |
| 69   | TFTP            | UDP       | File Transfer                 |
| 80   | HTTP            | TCP       | Web                           |
| 110  | POP3            | TCP       | Email                         |
| 119  | NNTP            | TCP       | Legacy News                   |
| 123  | NTP             | UDP       | Network Services              |
| 137  | NetBIOS-NS      | UDP       | Windows File Sharing          |
| 138  | NetBIOS-DGM     | UDP       | Windows File Sharing          |
| 139  | NetBIOS-SSN     | TCP       | Windows File Sharing          |
| 143  | IMAP            | TCP       | Email                         |
| 161  | SNMP            | UDP       | Network Mgmt                  |
| 162  | SNMP Trap       | UDP       | Network Mgmt                  |
| 389  | LDAP            | TCP       | Directory Services            |
| 443  | HTTPS           | TCP       | Web (Secure)                  |
| 445  | SMB/CIFS        | TCP       | File Sharing                  |
| 465  | SMTPS           | TCP       | Email (Secure)                |
| 500  | IKE/ISAKMP      | UDP       | VPN                           |
| 514  | Syslog          | UDP       | Logging                       |
| 587  | SMTP Submission | TCP       | Email (Secure)                |
| 636  | LDAPS           | TCP       | Directory Services (Secure)   |
| 993  | IMAPS           | TCP       | Email (Secure)                |
| 995  | POP3S           | TCP       | Email (Secure)                |
| 1433 | MS SQL          | TCP       | Database                      |
| 1701 | L2TP            | UDP       | VPN                           |
| 1723 | PPTP            | TCP       | VPN (Legacy)                  |
| 3389 | RDP             | TCP       | Remote Access                 |
| 8080 | HTTP-Alt        | TCP       | Web (Alternate)               |

---

## Grouped by Function

### Remote Access

| Port | Protocol | Secure?         |
| ---- | -------- | --------------- |
| 22   | SSH      | Yes             |
| 23   | Telnet   | **No** — Legacy |
| 3389 | RDP      | Yes (TLS)       |

### File Transfer

| Port  | Protocol | Secure?            |
| ----- | -------- | ------------------ |
| 20/21 | FTP      | **No**             |
| 22    | SFTP     | Yes (over SSH)     |
| 69    | TFTP     | **No** — No auth   |
| 445   | SMB      | Optional (v3 only) |

### Web

| Port | Protocol | Secure?  |
| ---- | -------- | -------- |
| 80   | HTTP     | **No**   |
| 443  | HTTPS    | Yes      |
| 8080 | HTTP-Alt | Optional |

### Email

| Port | Protocol        | Direction                   |
| ---- | --------------- | --------------------------- |
| 25   | SMTP            | Server-to-server            |
| 110  | POP3            | Server → Client (downloads) |
| 143  | IMAP            | Server → Client (syncs)     |
| 465  | SMTPS           | Client → Server (old SSL)   |
| 587  | SMTP Submission | Client → Server (STARTTLS)  |
| 993  | IMAPS           | Server → Client (SSL)       |
| 995  | POP3S           | Server → Client (SSL)       |

### Network Services

| Port    | Protocol | Transport                   |
| ------- | -------- | --------------------------- |
| 53      | DNS      | UDP (queries) / TCP (zones) |
| 67/68   | DHCP     | UDP                         |
| 123     | NTP      | UDP                         |
| 161/162 | SNMP     | UDP                         |
| 389     | LDAP     | TCP                         |
| 636     | LDAPS    | TCP                         |
| 514     | Syslog   | UDP                         |

### VPN

| Port | Protocol      | Transport |
| ---- | ------------- | --------- |
| 500  | IKE/IPSec     | UDP       |
| 1701 | L2TP          | UDP       |
| 1723 | PPTP (Legacy) | TCP       |

---

## TCP vs UDP At a Glance

| TCP                                | UDP                                     |
| ---------------------------------- | --------------------------------------- |
| FTP (20/21), SSH (22), Telnet (23) | DNS (53), DHCP (67/68), TFTP (69)       |
| SMTP (25), HTTP (80), HTTPS (443)  | NTP (123), SNMP (161/162), Syslog (514) |
| POP3 (110), IMAP (143), RDP (3389) | IKE (500), L2TP (1701)                  |
| LDAP (389), SMB (445)              |                                         |

---

## Memory Aids

| Port        | Image                                      |
| ----------- | ------------------------------------------ |
| 21 (FTP)    | 21 Jump Street → jumping to transfer files |
| 22 (SSH)    | 2 padlocks → double-secure shell           |
| 23 (Telnet) | 23 → "too three" = insecure trio of risks  |
| 25 (SMTP)   | 25¢ stamp → you're sending a letter        |
| 53 (DNS)    | 53 → the DNS phone book                    |
| 80 (HTTP)   | 80 mph → wide-open no-seatbelt highway     |
| 110 (POP3)  | Pop "110" items off the server             |
| 123 (NTP)   | Clock goes 1, 2, 3... tick-tock            |
| 143 (IMAP)  | "I map my mail" on 143                     |
| 443 (HTTPS) | Three combo locks on a safe                |
| 3389 (RDP)  | Remote "3389" door to the desktop          |

---

_See [Domain 1.4 — Protocols and Port Numbers](../Domain_1_Networking_Fundamentals/1.4_Protocols_and_Port_Numbers.md) for full reference notes._
