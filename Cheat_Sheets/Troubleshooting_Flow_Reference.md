# Cheat Sheet: Domain 5 Troubleshooting Flow Reference

> Rapid decision tree for high-frequency Network+ troubleshooting scenarios.

---

## CompTIA 7-Step Method (Memory Anchor)

1. Identify the problem
2. Establish a theory of probable cause
3. Test the theory to determine cause
4. Establish a plan of action and identify potential effects
5. Implement the solution or escalate
6. Verify full system functionality and implement preventive measures
7. Document findings, actions, and outcomes

---

## Fast Triage Flow (No Connectivity)

```text
Start
  |
  +-- Is link light up? ------ No --> Check cable, port, speed/duplex, NIC enabled
  |                                  (Layer 1)
  |
  +-- Yes
       |
       +-- Has valid IP? ------ No --> If 169.254.x.x (APIPA): DHCP failure path
       |                                  - Check DHCP server scope/exhaustion
       |                                  - Check VLAN helper / ip helper-address
       |                                  - Renew lease and inspect relay path
       |
       +-- Yes
            |
            +-- Ping default gateway works? -- No --> Local L2/L3 issue
            |                                      - VLAN mismatch
            |                                      - Incorrect mask/gateway
            |                                      - STP blocking or bad trunk
            |
            +-- Yes
                 |
                 +-- Ping public IP (8.8.8.8) works? -- No --> Routing/WAN issue
                 |                                         - Missing default route
                 |                                         - ISP outage / edge ACL
                 |
                 +-- Yes
                      |
                      +-- DNS name resolves? -- No --> DNS issue
                                                  - Wrong DNS server
                                                  - DNS service down
                                                  - Stale resolver cache
```

---

## Symptom-to-Cause Quick Table

| Symptom                             | Likely Cause                         | First Checks                                    | Common Fix                                        |
| ----------------------------------- | ------------------------------------ | ----------------------------------------------- | ------------------------------------------------- |
| `169.254.x.x` address               | DHCP unreachable or scope exhausted  | `ipconfig /all`, DHCP pool, relay settings      | Restore DHCP path, expand scope, renew lease      |
| Can ping gateway but not internet   | Default route/NAT/ISP issue          | Edge route table, NAT translations, WAN status  | Add/fix default route, restore NAT, contact ISP   |
| Can ping public IP but not hostname | DNS failure                          | DNS server in DHCP, `nslookup`, service status  | Correct DNS server, restart DNS, flush cache      |
| One VLAN cannot reach another       | Inter-VLAN routing or ACL block      | SVI status, trunk VLAN allow-list, ACL counters | Fix trunk/SVI, permit required traffic            |
| Intermittent packet loss            | Duplex mismatch, bad cable, RF noise | Interface errors, CRC, channel overlap          | Match speed/duplex, replace cable, adjust channel |
| Slow network at peak hours          | Congestion or QoS mismatch           | Utilization graphs, queue drops, top talkers    | Apply QoS, increase bandwidth, segment traffic    |

---

## Layered Diagnostic Map

| Layer   | Typical Failure                           | Tooling                                                     |
| ------- | ----------------------------------------- | ----------------------------------------------------------- |
| Layer 1 | No link, damaged cable, wrong transceiver | Link LEDs, cable tester, `show interfaces`                  |
| Layer 2 | VLAN mismatch, MAC flapping, STP block    | `show vlan`, `show mac address-table`, `show spanning-tree` |
| Layer 3 | Bad mask/gateway, missing route, ACL deny | `ipconfig`, `route print`, `show ip route`, `tracert`       |
| Layer 4 | Port blocked, stateful inspection drop    | `netstat`, firewall logs, `nmap`                            |
| Layer 7 | DNS/app auth/proxy problems               | `nslookup`, application logs, browser/curl tests            |

---

## High-Value Commands by Scenario

| Scenario           | Commands                                                             |
| ------------------ | -------------------------------------------------------------------- |
| DHCP/APIPA         | `ipconfig /all`, `ipconfig /renew`, `show ip dhcp binding`           |
| DNS failure        | `nslookup`, `ipconfig /flushdns`, `ipconfig /displaydns`             |
| Routing issue      | `tracert`, `pathping`, `route print`, `show ip route`                |
| VLAN/trunk issue   | `show vlan brief`, `show interfaces trunk`, `show mac address-table` |
| ACL/firewall issue | `show access-lists`, firewall rule hit counters, `nmap -p`           |

---

## Exam-Time Mnemonics

- APIPA means DHCP path failed: "Auto Private IP = Ask DHCP Is Path Alive"
- Ping ladder: loopback -> own IP -> gateway -> public IP -> FQDN
- Fix order: local host first, local network second, upstream third

---

See also: [Domain 5.1](../Domain_5_Network_Troubleshooting/5.1_Troubleshooting_Methodology.md), [Domain 5.2](../Domain_5_Network_Troubleshooting/5.2_CLI_Diagnostic_Tools.md), [Domain 5.3](../Domain_5_Network_Troubleshooting/5.3_Troubleshooting_Scenarios.md)
