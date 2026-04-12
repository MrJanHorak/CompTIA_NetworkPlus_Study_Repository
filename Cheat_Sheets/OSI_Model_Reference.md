# Cheat Sheet: OSI Model Reference

> Quick reference for all 7 OSI layers. Brain-dump this at the start of your exam.

---

## The Complete OSI Model Table

| Layer        | #   | PDU                            | Devices                       | Key Protocols                                        | Memory Anchor               |
| ------------ | --- | ------------------------------ | ----------------------------- | ---------------------------------------------------- | --------------------------- |
| Application  | 7   | Data                           | —                             | HTTP, HTTPS, FTP, SFTP, SMTP, DNS, SNMP, Telnet, SSH | "Apps live here"            |
| Presentation | 6   | Data                           | —                             | SSL/TLS, JPEG, ASCII, MPEG, encryption formats       | "Makes data pretty"         |
| Session      | 5   | Data                           | —                             | NetBIOS, RPC, SQL, NFS                               | "Opens/closes connections"  |
| Transport    | 4   | Segment (TCP) / Datagram (UDP) | —                             | TCP, UDP                                             | "Reliable or fast delivery" |
| Network      | 3   | Packet                         | Routers, Layer 3 switches     | IP, ICMP, OSPF, BGP, ARP\*                           | "Routing and addresses"     |
| Data Link    | 2   | Frame                          | Switches, Bridges, WAPs       | Ethernet, Wi-Fi (802.11), PPP                        | "MAC addresses, frames"     |
| Physical     | 1   | Bit                            | Hubs, Repeaters, Cables, NICs | Cables, connectors, signals                          | "Raw bits on the wire"      |

---

## Mnemonics

**Top to Bottom (7 → 1):**

> **A**ll **P**eople **S**eem **T**o **N**eed **D**ata **P**rocessing

**Bottom to Top (1 → 7):**

> **P**lease **D**o **N**ot **T**hrow **S**ausage **P**izza **A**way

---

## Encapsulation Direction

```
Sending (encapsulation — headers ADDED going DOWN):
  Application Data
      ↓  + TCP Header       = Segment
      ↓  + IP Header        = Packet
      ↓  + Frame Header/FCS = Frame
      ↓  Bits transmitted   = Bits

Receiving (de-encapsulation — headers STRIPPED going UP):
  Bits → Frame → Packet → Segment → Data
```

---

## Device ↔ OSI Layer Quick Reference

| Device                       | Layer | Why                                         |
| ---------------------------- | ----- | ------------------------------------------- |
| Hub                          | 1     | Broadcasts all bits; no addressing          |
| Switch (L2)                  | 2     | Forwards based on MAC address               |
| Switch (L3)                  | 3     | Can route based on IP + switch based on MAC |
| Wireless AP                  | 2     | Bridges wireless to wired; reads MAC        |
| Router                       | 3     | Routes based on IP address                  |
| Packet filter / stateless FW | 3–4   | Checks IP + Port                            |
| Stateful firewall            | 3–4   | Tracks sessions                             |
| NGFW / Application FW        | 3–7   | Inspects up to application layer            |
| Proxy server                 | 7     | Fully processes application requests        |
| IDS / IPS                    | 3–7   | Inspects traffic for anomalies              |

---

## Protocol ↔ OSI Layer Quick Reference

| Protocol                          | OSI Layer        |
| --------------------------------- | ---------------- |
| HTTP / HTTPS / FTP / SSH / Telnet | 7 (Application)  |
| SSL / TLS (negotiation)           | 6 (Presentation) |
| NetBIOS / RPC                     | 5 (Session)      |
| TCP / UDP                         | 4 (Transport)    |
| IP / ICMP / OSPF / ARP            | 3 (Network)      |
| Ethernet / 802.11 / PPP           | 2 (Data Link)    |
| RJ-45 / Fiber / Coax              | 1 (Physical)     |

---

## TCP/IP Model Mapping

| TCP/IP Layer          | OSI Equivalent |
| --------------------- | -------------- |
| Application           | Layers 5, 6, 7 |
| Transport             | Layer 4        |
| Internet              | Layer 3        |
| Network Access / Link | Layers 1, 2    |

---

_See [Domain 1.1 — OSI and TCP/IP Models](../Domain_1_Networking_Fundamentals/1.1_OSI_and_TCPIP_Models.md) for full reference notes._
