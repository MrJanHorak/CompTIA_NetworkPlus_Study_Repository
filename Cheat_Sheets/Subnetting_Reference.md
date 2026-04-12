# Cheat Sheet: Subnetting Reference

> The complete subnetting brain-dump for the N10-009 exam. Write this table at the start of the exam.

---

## CIDR Quick Reference Table

| CIDR | Subnet Mask     | Magic # | Total IPs | Usable Hosts | Subnets from /24 |
| ---- | --------------- | ------- | --------- | ------------ | ---------------- |
| /24  | 255.255.255.0   | 256     | 256       | 254          | 1                |
| /25  | 255.255.255.128 | 128     | 128       | 126          | 2                |
| /26  | 255.255.255.192 | 64      | 64        | 62           | 4                |
| /27  | 255.255.255.224 | 32      | 32        | 30           | 8                |
| /28  | 255.255.255.240 | 16      | 16        | 14           | 16               |
| /29  | 255.255.255.248 | 8       | 8         | 6            | 32               |
| /30  | 255.255.255.252 | 4       | 4         | 2            | 64               |
| /31  | 255.255.255.254 | 2       | 2         | 0 (P-t-P)    | 128              |
| /32  | 255.255.255.255 | 1       | 1         | 1 (host)     | 256              |

**Formulas:**

- Usable hosts = `2^(32 − CIDR) − 2`
- Magic Number = `256 − (subnet mask interesting octet)`

---

## The Magic Number Method (Step-by-Step)

**Given:** IP `172.16.50.200 /26` → Find network address, broadcast, first/last usable host.

### Step 1 — Find the subnet mask value

`/26` = `11111111.11111111.11111111.11000000` → Third octet: 255, Fourth octet: **192**

### Step 2 — Find the Magic Number

`256 − 192 = 64`  
Subnets increment by 64: **0, 64, 128, 192**

### Step 3 — Find the subnet block for the host

Host is `.200` → falls between **192** and 256

| Address             | Value           |
| ------------------- | --------------- |
| **Network address** | `172.16.50.192` |
| First usable        | `172.16.50.193` |
| Last usable         | `172.16.50.254` |
| **Broadcast**       | `172.16.50.255` |

---

## Binary Octet Reference

| Bit 7 | Bit 6 | Bit 5 | Bit 4 | Bit 3 | Bit 2 | Bit 1 | Bit 0 |
| ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- |
| 128   | 64    | 32    | 16    | 8     | 4     | 2     | 1     |

Quick conversions:

- `192` = 128 + 64 = `/26`
- `224` = 128 + 64 + 32 = `/27`
- `240` = 128 + 64 + 32 + 16 = `/28`
- `248` = 128 + 64 + 32 + 16 + 8 = `/29`
- `252` = 128 + 64 + 32 + 16 + 8 + 4 = `/30`

---

## Private IPv4 Ranges (RFC 1918)

| Class | Range                         | CIDR | Host Guidance                                                     |
| ----- | ----------------------------- | ---- | ----------------------------------------------------------------- |
| A     | 10.0.0.0 – 10.255.255.255     | /8   | 16,777,214 usable in the full /8 block                            |
| B     | 172.16.0.0 – 172.31.255.255   | /12  | 1,048,574 usable in the full /12 block                            |
| C     | 192.168.0.0 – 192.168.255.255 | /16  | Usually subnetted as many /24 networks (254 usable hosts per /24) |

---

## Special IPv4 Addresses

| Address           | Purpose              |
| ----------------- | -------------------- |
| `127.0.0.1`       | Loopback (localhost) |
| `169.254.0.0/16`  | APIPA — DHCP failure |
| `0.0.0.0`         | Default/any address  |
| `255.255.255.255` | Limited broadcast    |

---

## IPv6 Quick Reference

| Type           | Prefix      | Notes                                |
| -------------- | ----------- | ------------------------------------ |
| Global Unicast | `2000::/3`  | Publicly routable (like public IPv4) |
| Link-Local     | `fe80::/10` | Auto-assigned; not routable          |
| Unique Local   | `fc00::/7`  | Private (like RFC 1918)              |
| Loopback       | `::1/128`   | Same as `127.0.0.1`                  |
| Multicast      | `ff00::/8`  | Replaces broadcast                   |

**Compression rules:**

1. Remove leading zeros: `0db8` → `db8`
2. Replace one block of consecutive all-zero groups with `::` (once only)

---

## Practice Problems

1. Host `10.10.10.200 /27` → Network address? Broadcast? Usable range?
2. How many hosts fit in a `/29` subnet?
3. What CIDR provides exactly 14 usable host addresses?
4. Subnet `192.168.5.0/24` into the smallest possible subnets that each support 30 hosts.

_Answers:_

1. _Network: 10.10.10.192, Broadcast: 10.10.10.223, Usable: .193–.222_
2. _6_
3. _/28 (14 usable)_
4. _/27 (30 usable) — creates 8 subnets_

---

_See [Domain 1.3 — IP Addressing](../Domain_1_Networking_Fundamentals/1.3_IP_Addressing_IPv4_IPv6.md) for full subnetting notes._
