# Lab 07 — SNMP Monitoring and Network Visibility

> **Domain Alignment:** Domain 3.1 — Network Monitoring and Documentation  
> **Estimated Time:** 45–60 minutes  
> **Tools Required:** Cisco Packet Tracer or GNS3, any OS terminal

---

## Objectives

By the end of this lab you will be able to:

1. Explain the roles of SNMP manager, agent, and MIB
2. Configure SNMPv2c and SNMPv3 on a Cisco device
3. Send a test SNMP query and interpret the response
4. Configure SNMP traps so a device proactively notifies the manager
5. Describe the security differences between SNMPv1/v2c and SNMPv3

---

## Background

**SNMP (Simple Network Management Protocol)** is the standard protocol for monitoring and managing network devices. It is testable in N10-009 Domain 3.1 (Network Monitoring and Documentation).

### SNMP Architecture

```
┌───────────────────┐          ┌──────────────────────────┐
│   SNMP Manager    │          │      Managed Device       │
│  (NMS / server)   │◄────────►│   Router / Switch / AP    │
│                   │  UDP 161 │   Running SNMP Agent      │
│  Polls devices    │          │   Holds MIB data          │
│  Receives traps   │◄─────────│   Sends traps (UDP 162)   │
└───────────────────┘          └──────────────────────────┘
```

| Component        | Role                                                                 |
| ---------------- | -------------------------------------------------------------------- |
| **SNMP Manager** | Centralized NMS (e.g., PRTG, SolarWinds, Zabbix); queries devices   |
| **SNMP Agent**   | Software running on the managed device; responds to queries          |
| **MIB**          | Management Information Base — a structured database of OIDs the agent exposes |
| **OID**          | Object Identifier — a unique numeric path to a specific data point (e.g., CPU load, interface status) |
| **Community string** | SNMPv1/v2c shared "password" — sent in plaintext; `public` (read-only) and `private` (read-write) are defaults |

### SNMP Versions

| Version  | Auth        | Encryption | Notes                                           |
| -------- | ----------- | ---------- | ----------------------------------------------- |
| SNMPv1   | Community string | None  | Legacy; no security                             |
| SNMPv2c  | Community string | None  | Adds bulk operations; still plaintext           |
| SNMPv3   | Username + auth password | AES/DES | Recommended; authentication and encryption |

> **Exam Tip:** SNMPv3 uses **username-based authentication** and **packet encryption** — it is the only version considered secure. If a question asks which SNMP version should be deployed in a secure environment, the answer is always **SNMPv3**.

### SNMP Operations

| Operation      | Direction          | Description                                         |
| -------------- | ------------------ | --------------------------------------------------- |
| **GET**        | Manager → Agent    | Request a single OID value                          |
| **GET-NEXT**   | Manager → Agent    | Walk to the next OID in the MIB tree                |
| **GET-BULK**   | Manager → Agent    | Retrieve multiple OIDs in one request (v2c/v3 only) |
| **SET**        | Manager → Agent    | Write a value to the device (requires read-write access) |
| **TRAP**       | Agent → Manager    | Unsolicited alert from device (UDP 162); not acknowledged |
| **INFORM**     | Agent → Manager    | Like TRAP but the manager sends an acknowledgment   |

---

## Lab Topology

```
[SNMP Manager PC]──────[Switch-SW1]──────[Router-R1]
   192.168.1.100            │
                    [Router-R2]
                     192.168.1.2
```

Build this in Cisco Packet Tracer:
- **PC0** — SNMP Manager (IP: 192.168.1.100/24)
- **SW1** — Catalyst switch (Layer 2)
- **R1** — Router (IP: 192.168.1.1/24, Gi0/0)
- **R2** — Router (IP: 192.168.1.2/24, Gi0/0) — optional second device

---

## Part 1 — Configure SNMPv2c on R1

### Step 1 — Access R1 CLI

```
Router> enable
Router# configure terminal
Router(config)# hostname R1
```

### Step 2 — Configure read-only community string

```
R1(config)# snmp-server community LABREAD ro
```

> `LABREAD` is your community string. Replace `public` (the insecure default) with something non-obvious in any real environment.

### Step 3 — Configure read-write community string (optional)

```
R1(config)# snmp-server community LABWRITE rw
```

### Step 4 — Set device identity information

```
R1(config)# snmp-server location "Lab Room 1"
R1(config)# snmp-server contact "admin@lab.local"
```

### Step 5 — Restrict SNMP access to the manager only (security best practice)

```
R1(config)# access-list 10 permit 192.168.1.100
R1(config)# snmp-server community LABREAD ro 10
```

### Step 6 — Verify SNMP configuration

```
R1# show snmp
R1# show snmp community
```

**Expected output:** Lists community strings, ACL associations, and packet counters.

---

## Part 2 — Configure SNMP Traps

Traps allow R1 to proactively notify the manager when events occur (link down, authentication failure, etc.).

```
R1(config)# snmp-server host 192.168.1.100 version 2c LABREAD
R1(config)# snmp-server enable traps snmp linkdown linkup
R1(config)# snmp-server enable traps config
```

### Test trap generation

Shut down an interface on R1 to trigger a `linkDown` trap:

```
R1(config)# interface GigabitEthernet0/1
R1(config-if)# shutdown
```

The SNMP manager at 192.168.1.100 should receive a `linkDown` trap (visible in Packet Tracer's simulation panel or a real NMS).

Bring the interface back up:

```
R1(config-if)# no shutdown
```

---

## Part 3 — Configure SNMPv3 (Secure)

SNMPv3 replaces community strings with user-based security (USM).

### Step 1 — Create an SNMPv3 group with authentication and privacy

```
R1(config)# snmp-server group LABGROUP v3 priv
```

### Step 2 — Create an SNMPv3 user

```
R1(config)# snmp-server user labuser LABGROUP v3 auth sha LabAuth1! priv aes 128 LabPriv1!
```

| Parameter  | Value        | Meaning                                |
| ---------- | ------------ | -------------------------------------- |
| `auth sha` | SHA          | Authentication hashing algorithm       |
| `LabAuth1!`| passphrase   | Authentication password (min 8 chars)  |
| `priv aes 128` | AES-128  | Encryption algorithm                   |
| `LabPriv1!`| passphrase   | Encryption password                    |

### Step 3 — Verify

```
R1# show snmp user
R1# show snmp group
```

---

## Part 4 — SNMP MIB Walk (Conceptual)

In a real environment you would use an SNMP tool (e.g., `snmpwalk`) to query the device:

```bash
# Query R1 interface table via SNMPv2c (Linux/macOS with net-snmp installed)
snmpwalk -v2c -c LABREAD 192.168.1.1 ifTable

# Query CPU utilization OID
snmpget -v2c -c LABREAD 192.168.1.1 1.3.6.1.4.1.9.2.1.57.0
```

In Packet Tracer: use the **MIB Browser** (available in some PT versions) or observe SNMP traffic in simulation mode.

---

## Verification Checklist

| Task                                                     | Complete? |
| -------------------------------------------------------- | --------- |
| SNMPv2c community string configured and access-list applied | ☐ |
| `show snmp` output shows packets sent/received           | ☐ |
| Interface shutdown triggers a linkDown trap              | ☐ |
| SNMPv3 user created with auth + priv                     | ☐ |
| `show snmp user` confirms user and security level        | ☐ |

---

## Challenge Tasks

1. Configure R2 with SNMPv2c and verify that R1's manager (PC0) can query both routers
2. Configure an SNMP trap for authentication failures (`snmp-server enable traps snmp authentication`) and trigger one by querying with a wrong community string
3. Research: What is the difference between a TRAP and an INFORM? When would you use each?

---

## Key Takeaways

- SNMP uses **UDP 161** for queries (manager → agent) and **UDP 162** for traps (agent → manager)
- SNMPv1/v2c use community strings sent in **plaintext** — never use on untrusted networks
- **SNMPv3** is the only secure version — use `auth priv` mode (authentication + encryption)
- **Traps** are fire-and-forget alerts; **Informs** add acknowledgment at the cost of more overhead
- Always restrict SNMP access with an ACL to limit which hosts can query your devices

---

Previous: [Lab 06 — Security ACL and Segmentation](Lab_06_Security_ACL_and_Segmentation.md)
