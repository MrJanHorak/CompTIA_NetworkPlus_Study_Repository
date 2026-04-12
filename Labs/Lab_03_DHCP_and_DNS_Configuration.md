# Lab 03: DHCP and DNS Configuration

**Exam Domains:** Domain 1 — Networking Fundamentals (Objective 1.5)  
**Tool Required:** Cisco Packet Tracer  
**Estimated Time:** 45–60 minutes  
**Difficulty:** Intermediate

---

## Objectives

By the end of this lab you will be able to:

- Configure a DHCP server on a Cisco router
- Exclude host IP addresses from the DHCP pool
- Observe the DORA process (Discover, Offer, Request, Acknowledge)
- Configure DNS server settings and verify name resolution
- Troubleshoot DHCP failures using `ipconfig` output analysis

---

## Background

**DHCP** automatically assigns IP configuration (address, subnet mask, default gateway, DNS server) to clients via the DORA process.

**DNS** translates hostnames (e.g., `server.local`) to IP addresses via queries to a DNS server.

**Review before starting:**

- [1.5 Network Services](../Domain_1_Networking_Fundamentals/1.5_Network_Services.md) — DHCP DORA, DNS record types
- [Ports and Protocols](../Cheat_Sheets/Ports_and_Protocols.md) — DHCP ports 67/68, DNS port 53

---

## Lab Topology

```
[PC1]          [PC2]          [PC3]
  |              |              |
  +---------[Switch]------------+
                 |
           [Router/DHCP Server]
           Gi0/0: 192.168.1.1/24
                 |
           [DNS Server]
           Static IP: 192.168.1.200
```

### Address Plan

| Device          | IP Address                 | Assignment                |
| --------------- | -------------------------- | ------------------------- |
| Router Gi0/0    | 192.168.1.1                | Static                    |
| DNS Server      | 192.168.1.200              | Static                    |
| PC1, PC2, PC3   | 192.168.1.10–100           | Dynamic (DHCP)            |
| DHCP Pool Range | 192.168.1.10–192.168.1.100 | Configured pool           |
| Excluded Range  | 192.168.1.1–192.168.1.9    | Router, gateway, reserved |

---

## Part 1: Build the Topology

1. In Packet Tracer, drag:
   - One **Router-PT** labeled `Router-DHCP`
   - One **2960 Switch**
   - Three **PC-PT** labeled `PC1`, `PC2`, `PC3`
   - One **Server-PT** labeled `DNS-Server`

2. Connect with **Copper Straight-Through**:
   - PC1 → Switch Fa0/1
   - PC2 → Switch Fa0/2
   - PC3 → Switch Fa0/3
   - DNS-Server → Switch Fa0/4
   - Switch Fa0/24 → Router Gi0/0

3. Configure DNS Server static IP:
   - Click DNS-Server → Desktop → IP Configuration
   - IP: `192.168.1.200`, Mask: `255.255.255.0`, Gateway: `192.168.1.1`, DNS: `192.168.1.200`

---

## Part 2: Configure the Router Interface

```
Router> enable
Router# configure terminal

Router(config)# interface GigabitEthernet0/0
Router(config-if)# ip address 192.168.1.1 255.255.255.0
Router(config-if)# no shutdown
Router(config-if)# exit

Router(config)# end
Router# show ip interface brief
```

Expected: `GigabitEthernet0/0    192.168.1.1    YES manual  up    up`

---

## Part 3: Configure DHCP on the Router

```
Router# configure terminal

! Exclude addresses (router, DNS server, reserved static range)
Router(config)# ip dhcp excluded-address 192.168.1.1 192.168.1.9
Router(config)# ip dhcp excluded-address 192.168.1.200

! Create the DHCP pool
Router(config)# ip dhcp pool LAN-POOL
Router(dhcp-config)# network 192.168.1.0 255.255.255.0
Router(dhcp-config)# default-router 192.168.1.1
Router(dhcp-config)# dns-server 192.168.1.200
Router(dhcp-config)# lease 7
Router(dhcp-config)# exit

Router(config)# end
Router# show ip dhcp pool
Router# show ip dhcp binding
```

### Output Explanation

| Command                 | Shows                                              |
| ----------------------- | -------------------------------------------------- |
| `show ip dhcp pool`     | Pool name, network, excluded addresses, lease time |
| `show ip dhcp binding`  | IP assignments (MAC → IP → lease expiry)           |
| `show ip dhcp conflict` | IP conflicts detected by the DHCP server           |

---

## Part 4: Observe DORA on Clients

For each PC (PC1, PC2, PC3):

1. Click the PC → **Desktop → IP Configuration**
2. Select **DHCP** (radio button)
3. Observe the IP assigned — it should be in the range `192.168.1.10–100`

Verify on the router:

```
Router# show ip dhcp binding
```

You should see entries for all three PCs with MAC address to IP mapping.

### DORA Process Summary

```
PC1 → BROADCAST → "Anyone have an IP for me?" (DISCOVER)
     ↓
Router → PC1 "I can offer 192.168.1.10" (OFFER)
     ↓
PC1 → BROADCAST → "I'd like 192.168.1.10 from Router" (REQUEST)
     ↓
Router → PC1 "Confirmed — 192.168.1.10 is yours for 7 days" (ACKNOWLEDGE)
```

---

## Part 5: Configure DNS Server

1. Click **DNS-Server** → **Services → DNS**
2. Set DNS Service: **ON**
3. Add DNS records:
   - Name: `router.local` → Address: `192.168.1.1`
   - Name: `dns.local` → Address: `192.168.1.200`
   - Name: `testserver.local` → Address: `192.168.1.50` (fictional)
4. Click **Save** after each entry

---

## Part 6: Verify DNS Resolution

From PC1 Desktop → Command Prompt:

```
nslookup router.local
```

Expected output:

```
Server: 192.168.1.200
Address: 192.168.1.200

Name:    router.local
Address: 192.168.1.1
```

If this fails, verify:

1. PC1 received DHCP correctly (`ipconfig` output shows DNS server IP)
2. DNS Server IP is entered correctly in the DHCP pool (`dns-server 192.168.1.200`)
3. DNS Service is set to ON in the DNS Server's Services tab

---

## Part 7: DHCP Troubleshooting Scenarios

### Scenario A — APIPA Address (169.254.x.x)

**Symptom:** A PC shows an IP of `169.254.x.x`

**Diagnosis:**

- DHCP server is unreachable (DISCOVER was not answered)
- Check: Is the router interface up? (`show ip interface brief`)
- Check: Was the DHCP pool configured? (`show ip dhcp pool`)
- Check: Is the interface connected on the switch side?

### Scenario B — Wrong Subnet Received

**Symptom:** PC receives correct DHCP but cannot reach the router

**Diagnosis:**

- Check default-router setting: `show ip dhcp pool`
- Verify PC's gateway IP matches the router's interface IP
- Check for multiple DHCP pools — is the correct pool serving this subnet?

### Scenario C — Addresses Exhausted

**Symptom:** New PCs cannot get an address

**Diagnosis:**

- Run `show ip dhcp binding` — count active leases
- Run `show ip dhcp pool` — check how many addresses remain
- Clear old bindings if needed: `clear ip dhcp binding *` (use carefully — disconnects clients)

---

## Part 8: Challenge Tasks

1. Add a second DHCP pool for a `192.168.2.0/24` network (simulating a second VLAN)
2. Configure a DHCP reservation for PC1 — it should always receive `192.168.1.50`
   ```
   Router(config)# ip dhcp pool PC1-RESERVED
   Router(dhcp-config)# host 192.168.1.50 255.255.255.0
   Router(dhcp-config)# hardware-address [PC1's MAC address]
   Router(dhcp-config)# default-router 192.168.1.1
   ```
3. Add a PTR (reverse lookup) DNS record for `192.168.1.1` → `router.local`

---

## Active Recall Check

1. What are the four steps of the DHCP DORA process?
2. What IP address range indicates a DHCP failure on Windows?
3. Why must static-use addresses be excluded from the DHCP pool?
4. What DHCP configuration line sets the DNS server for clients?
5. What command on a Cisco router shows current DHCP leases?

---

Previous: [Lab 02 — VLAN and Trunking](Lab_02_VLAN_and_Trunking.md) | Next: [Lab 04 — CLI Diagnostic Drills](Lab_04_CLI_Diagnostic_Drills.md)
