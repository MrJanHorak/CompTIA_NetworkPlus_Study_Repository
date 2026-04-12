# Lab 04: CLI Diagnostic Drills

**Exam Domains:** Domain 5 — Network Troubleshooting (Objectives 5.1, 5.2)  
**Tool Required:** Windows Command Prompt (real machine), optional: Packet Tracer  
**Estimated Time:** 60–90 minutes  
**Difficulty:** Intermediate

---

## Objectives

By the end of this lab you will be able to:

- Use all major Windows CLI diagnostic tools with confidence
- Interpret `ipconfig /all` output and identify configuration issues
- Read and interpret `tracert` output including asterisks (`*`)
- Use `netstat`, `arp`, `nslookup`, and `route` for real diagnostics
- Apply the CompTIA 7-step troubleshooting methodology during drills

---

## Background

**Review before starting:**

- [5.2 CLI Diagnostic Tools](../Domain_5_Network_Troubleshooting/5.2_CLI_Diagnostic_Tools.md)
- [CLI Commands Cheat Sheet](../Cheat_Sheets/CLI_Commands.md)
- [5.1 Troubleshooting Methodology](../Domain_5_Network_Troubleshooting/5.1_Troubleshooting_Methodology.md)

All drills in this lab use **your real Windows machine** (no Packet Tracer needed). Open a Command Prompt window to complete each drill.

> **Open a Command Prompt:** Press `Win+R`, type `cmd`, press Enter.  
> Run as administrator for tools that require elevated privileges.

---

## Drill 1: ipconfig — Know Your Machine

### Step 1A — Basic ipconfig

```cmd
ipconfig
```

Record the following from your output:

| Field                                | Your Value |
| ------------------------------------ | ---------- |
| Adapter name (e.g., Ethernet, Wi-Fi) |            |
| IPv4 Address                         |            |
| Subnet Mask                          |            |
| Default Gateway                      |            |

### Step 1B — Full Detail

```cmd
ipconfig /all
```

Record the additional fields:

| Field                  | Your Value |
| ---------------------- | ---------- |
| Physical Address (MAC) |            |
| DHCP Enabled (Yes/No)  |            |
| DHCP Server            |            |
| DNS Servers            |            |
| Lease Obtained         |            |
| Lease Expires          |            |

**Analysis Questions:**

1. Is DHCP enabled? What would you see if it were static?
2. Does your DNS server match your gateway? (common in home networks — the router is both)
3. What would a `169.254.x.x` address in the IPv4 Address field indicate?

---

## Drill 2: ping — Layer by Layer

Run each ping in order. Each step tests a different layer:

```cmd
ping 127.0.0.1
```

**Purpose:** Tests the loopback interface (TCP/IP stack installed and functional)  
**Expected:** 4 replies from 127.0.0.1

```cmd
ping [your own IPv4 address]
```

**Purpose:** Tests your local NIC configuration  
**Expected:** 4 replies

```cmd
ping [your default gateway]
```

**Purpose:** Tests Layer 2 connectivity and local network routing  
**Expected:** 4 replies

```cmd
ping 8.8.8.8
```

**Purpose:** Tests external internet connectivity (IP level — bypasses DNS)  
**Expected:** 4 replies from 8.8.8.8

```cmd
ping google.com
```

**Purpose:** Tests DNS resolution + internet connectivity  
**Expected:** 4 replies + DNS resolution shows an IP address

### Layered Ping Failure Interpretation

| First Ping That Fails  | Most Likely Cause                                     |
| ---------------------- | ----------------------------------------------------- |
| `ping 127.0.0.1`       | TCP/IP stack failure or adapter disabled              |
| `ping [own IP]`        | NIC or physical cable issue                           |
| `ping [gateway]`       | Switch, VLAN, or ARP issue                            |
| `ping 8.8.8.8`         | Internet circuit, ISP, or router WAN issue            |
| `ping google.com` only | DNS failure (IP routing works, name resolution fails) |

---

## Drill 3: tracert — Trace the Path

```cmd
tracert 8.8.8.8
```

Identify each hop in the output:

| Hop # | IP Address | RTT | What it is                    |
| ----- | ---------- | --- | ----------------------------- |
| 1     |            |     | Default gateway (your router) |
| 2     |            |     | Next upstream device (ISP)    |
| ...   |            |     | Additional hops               |
| Last  | 8.8.8.8    |     | Google's DNS server           |

**What `*` (asterisk) means:**

- A timeout — that router did not respond within the timeout period
- Does NOT always mean a failure — many routers block ICMP by policy
- If `*` appears repeatedly at a specific hop AND all subsequent hops also show `*`, that hop is the point of failure
- If `*` appears at one hop but later hops respond, it is ICMP rate-limiting, not a failure

### Extended tracert drill:

```cmd
tracert -h 5 8.8.8.8
```

This limits the trace to 5 hops, useful for checking just your local path.

---

## Drill 4: netstat — Active Connections

```cmd
netstat -an
```

Identify in the output:

1. At least one connection in **ESTABLISHED** state — note local and remote port
2. Any entries in **LISTENING** state — these are services awaiting connections
3. Any connections to external IPs (non-RFC1918 addresses) — what are they?

Key output columns:

| Column          | Meaning                                          |
| --------------- | ------------------------------------------------ |
| Proto           | TCP or UDP                                       |
| Local Address   | Your IP and port                                 |
| Foreign Address | Remote IP and port                               |
| State           | LISTENING / ESTABLISHED / TIME_WAIT / CLOSE_WAIT |

**Find which process owns a port:**

```cmd
netstat -anb
```

(Requires administrator privileges — run `cmd` as administrator)

This adds the executable name in brackets under each connection.

---

## Drill 5: arp — Address Resolution

```cmd
arp -a
```

You should see your gateway's MAC address in the table.

**Force an ARP resolution:**

```cmd
ping [gateway IP]
arp -a
```

The gateway entry should now show a MAC address instead of being unknown.

**Delete an ARP entry** (requires admin privileges):

```cmd
arp -d [IP address]
arp -a
```

Ping the IP again to force a new ARP resolution and verify it re-populates.

---

## Drill 6: nslookup — DNS Resolution

```cmd
nslookup google.com
```

Output includes:

- **Server:** The DNS server you queried
- **Address:** The DNS server's IP
- **Name:** The hostname resolved
- **Addresses:** The IP address(es) returned

**Query a specific DNS server:**

```cmd
nslookup google.com 8.8.8.8
```

This bypasses your configured DNS and queries Google's public DNS directly. Useful when troubleshooting "Is this a local DNS problem or an external problem?"

**Query for a specific record type:**

```cmd
nslookup -type=MX gmail.com
nslookup -type=NS google.com
nslookup -type=TXT google.com
```

---

## Drill 7: route — Routing Table

```cmd
route print
```

Identify in the output:

| Entry                       | Description                                                      |
| --------------------------- | ---------------------------------------------------------------- |
| `0.0.0.0 0.0.0.0 [gateway]` | Default route — matching all traffic with no more-specific entry |
| `127.0.0.0`                 | Loopback                                                         |
| `169.254.0.0`               | APIPA range entry                                                |
| Your own subnet             | Local delivery route                                             |

**Add a static route (admin required — optional drill):**

```cmd
route add 10.0.0.0 mask 255.0.0.0 [gateway]
route print
route delete 10.0.0.0
```

---

## Drill 8: Full Scenario — "No internet" Diagnostic Walk-through

Apply the 7-step CompTIA methodology to simulate a real troubleshooting call:

**Scenario:** A user says "I can't surf the web."

Work through this sequence in your terminal:

```
Step 1 — Identify the problem
  > ipconfig
  (Is there a valid IP? Is gateway present? Any 169.254?)

Step 2 — Establish a theory of probable cause
  > ping 127.0.0.1         ← TCP/IP stack OK?
  > ping [own IP]          ← NIC OK?
  > ping [gateway]         ← Local network OK?
  > ping 8.8.8.8           ← Internet connectivity OK?
  > ping google.com        ← DNS OK?

Step 3 — Test the theory
  > nslookup google.com    ← Confirm DNS resolution separately

Step 4 — Establish action plan
  (Based on findings: if DNS fails, flush cache or change DNS server)
  > ipconfig /flushdns     ← Flush DNS cache
  > ipconfig /release      ← Release DHCP lease
  > ipconfig /renew        ← Renew DHCP lease

Step 5 — Implement the solution
  (Perform the fix based on theory)

Step 6 — Verify functionality
  > ping google.com        ← Confirm resolution
  > tracert 8.8.8.8        ← Confirm path

Step 7 — Document
  (Record what was broken and what fixed it)
```

---

## Active Recall Check

1. What does `ipconfig /release` followed by `/renew` accomplish?
2. A user's `ipconfig /all` shows `DHCP Enabled: Yes` but the IP is `169.254.10.5`. What does this indicate?
3. In a `tracert` output, hop 3 shows `* * *` but hop 4 responds normally. Is there a problem at hop 3?
4. What `netstat` flag shows active connections with their associated process/application?
5. How would you use `nslookup` to check if a DNS problem is local or external?

---

Previous: [Lab 03 — DHCP and DNS](Lab_03_DHCP_and_DNS_Configuration.md) | Next: [Lab 05 — Wireless AP Configuration](Lab_05_Wireless_AP_Configuration.md)
