# Cheat Sheet: CLI Commands Reference

> All diagnostic and configuration commands tested on the N10-009 exam.

---

## Windows CLI Commands

| Command                | Syntax                                | What It Shows / Does                        |
| ---------------------- | ------------------------------------- | ------------------------------------------- |
| `ipconfig`             | `ipconfig`                            | Basic IP, mask, gateway                     |
| `ipconfig /all`        | `ipconfig /all`                       | Full details: DNS, DHCP server, MAC, lease  |
| `ipconfig /release`    | `ipconfig /release`                   | Releases DHCP lease                         |
| `ipconfig /renew`      | `ipconfig /renew`                     | Requests new DHCP lease                     |
| `ipconfig /flushdns`   | `ipconfig /flushdns`                  | Clears DNS cache                            |
| `ipconfig /displaydns` | `ipconfig /displaydns`                | Shows DNS cache contents                    |
| `ping`                 | `ping [host/IP]`                      | ICMP reachability (Layer 3)                 |
| `ping -t`              | `ping -t [IP]`                        | Continuous ping; Ctrl+C to stop             |
| `ping -n`              | `ping -n 10 [IP]`                     | Fixed number of pings                       |
| `tracert`              | `tracert [host/IP]`                   | Hop-by-hop path trace                       |
| `pathping`             | `pathping [host/IP]`                  | Path trace with per-hop loss statistics     |
| `netstat`              | `netstat -an`                         | All connections + listening ports (numeric) |
| `netstat -b`           | `netstat -b`                          | Shows executables using connections         |
| `netstat -r`           | `netstat -r`                          | Routing table                               |
| `netstat -s`           | `netstat -s`                          | Protocol statistics                         |
| `arp -a`               | `arp -a`                              | ARP cache (IP-to-MAC mappings)              |
| `arp -d`               | `arp -d [IP]`                         | Delete ARP cache entry                      |
| `nslookup`             | `nslookup [hostname]`                 | DNS resolution                              |
| `nslookup -type=`      | `nslookup -type=MX example.com`       | Specific DNS record type                    |
| `route print`          | `route print`                         | Display routing table                       |
| `route add`            | `route add 0.0.0.0 mask 0.0.0.0 [gw]` | Add a route                                 |
| `hostname`             | `hostname`                            | Show computer name                          |

---

## Linux CLI Commands

| Command        | Syntax                  | Purpose                                        |
| -------------- | ----------------------- | ---------------------------------------------- |
| `ip addr show` | `ip addr show`          | Interface IP configuration (modern)            |
| `ifconfig`     | `ifconfig`              | Interface IP configuration (legacy)            |
| `ip route`     | `ip route show`         | Routing table                                  |
| `ping`         | `ping [host/IP]`        | ICMP reachability                              |
| `traceroute`   | `traceroute [host/IP]`  | Hop-by-hop path trace                          |
| `mtr`          | `mtr [host/IP]`         | Dynamic combination of ping + traceroute       |
| `dig`          | `dig [hostname]`        | Advanced DNS lookup                            |
| `nslookup`     | `nslookup [hostname]`   | DNS lookup (available on Linux too)            |
| `ss`           | `ss -tlnp`              | Socket statistics (modern netstat replacement) |
| `netstat`      | `netstat -an`           | Connections and listening ports                |
| `arp`          | `arp -a`                | ARP cache                                      |
| `ip neigh`     | `ip neigh show`         | ARP/neighbor cache (modern)                    |
| `tcpdump`      | `tcpdump -i eth0`       | CLI packet capture                             |
| `nmap`         | `nmap -sV [target]`     | Port scanning and service detection            |
| `curl`         | `curl -I http://[host]` | Test HTTP connectivity up to Layer 7           |

---

## Cisco IOS Show Commands

| Command                   | What It Shows                           |
| ------------------------- | --------------------------------------- |
| `show running-config`     | Active configuration in RAM             |
| `show startup-config`     | Saved configuration in NVRAM            |
| `show version`            | IOS version, uptime, hardware           |
| `show interfaces`         | Full stats on all interfaces            |
| `show ip interface brief` | Summary: interface, IP, status/protocol |
| `show ip route`           | Routing table                           |
| `show arp`                | ARP table                               |
| `show mac address-table`  | MAC address learning table (switches)   |
| `show vlan brief`         | VLAN names and port assignments         |
| `show interface trunk`    | Trunk port status and VLANs allowed     |
| `show spanning-tree`      | STP topology and port states            |
| `show ip ospf neighbor`   | OSPF neighbor relationships             |
| `show ip dhcp pool`       | DHCP pool configuration                 |
| `show ip dhcp binding`    | Current DHCP lease assignments          |
| `show access-lists`       | Configured ACLs                         |

---

## Cisco IOS Configuration Quick Reference

### Basic Interface Config

```
Router# configure terminal
Router(config)# interface GigabitEthernet0/0
Router(config-if)# ip address 192.168.1.1 255.255.255.0
Router(config-if)# no shutdown
Router(config-if)# end
Router# write memory
```

### VLAN Configuration (Switch)

```
Switch(config)# vlan 10
Switch(config-vlan)# name Engineering
Switch(config)# interface fa0/1
Switch(config-if)# switchport mode access
Switch(config-if)# switchport access vlan 10

Switch(config)# interface fa0/24
Switch(config-if)# switchport mode trunk
```

### Static Route

```
Router(config)# ip route 10.20.0.0 255.255.255.0 192.168.1.2
Router(config)# ip route 0.0.0.0 0.0.0.0 203.0.113.1   ! default route
```

---

## Troubleshooting Command Sequence

### "No internet" quick workflow

```
1. ipconfig /all            → Check IP, mask, gateway, DNS
2. ping 127.0.0.1           → Local stack OK?
3. ping [own IP]            → NIC OK?
4. ping [default gateway]   → Local network OK?
5. ping 8.8.8.8             → Routing OK?
6. ping www.google.com      → DNS OK?
```

### DNS troubleshooting

```
nslookup hostname           → Which DNS server answers? What IP returned?
nslookup hostname 8.8.8.8   → Test against public DNS for comparison
ipconfig /flushdns          → Clear stale cache entries
ipconfig /displaydns        → View current cache
```

### Port connectivity test

```
# Windows (deprecated but sometimes available)
telnet [host] [port]

# Linux
nc -zv [host] [port]
curl -v telnet://[host]:[port]
nmap -p [port] [host]
```

---

## Syslog and SNMP Quick Memory Aids

- Syslog uses UDP 514 by default
- SNMP polling uses UDP 161 and traps use UDP 162

Syslog severity levels (0 to 7):

```text
0 Emergency
1 Alert
2 Critical
3 Error
4 Warning
5 Notice
6 Informational
7 Debug
```

Mnemonic: Every Awful Comedian Eats Weird Nasty Inedible Donuts

---

_See [Domain 5.2 — CLI Diagnostic Tools](../Domain_5_Network_Troubleshooting/5.2_CLI_Diagnostic_Tools.md) for full command reference with output interpretation._
