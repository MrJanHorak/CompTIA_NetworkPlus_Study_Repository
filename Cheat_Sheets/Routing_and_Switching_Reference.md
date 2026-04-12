# Cheat Sheet: Routing and Switching Reference

> Fast comparison table for high-yield Domain 2 routing and switching concepts.

---

## Routing Protocol Quick Compare

| Protocol | Type                     | Metric            | Typical Use                 | Key Note                          |
| -------- | ------------------------ | ----------------- | --------------------------- | --------------------------------- |
| RIP      | Distance vector          | Hop count         | Small/legacy networks       | Max 15 hops                       |
| OSPF     | Link state               | Cost (bandwidth)  | Enterprise internal routing | Fast convergence, Area 0 backbone |
| EIGRP    | Advanced distance vector | Bandwidth + delay | Cisco-heavy environments    | DUAL algorithm                    |
| BGP      | Path vector              | Path attributes   | Internet/inter-AS routing   | Uses TCP 179                      |

---

## Switching Essentials

| Concept           | Purpose                               | Key Commands            |
| ----------------- | ------------------------------------- | ----------------------- |
| VLAN              | Segmentation at Layer 2               | `show vlan brief`       |
| Trunking (802.1Q) | Carry multiple VLANs on one link      | `show interfaces trunk` |
| STP               | Prevent Layer 2 loops                 | `show spanning-tree`    |
| Port Security     | Restrict MAC behavior on access ports | `show port-security`    |

---

## VXLAN (N10-009 Priority)

| Technology | Identifier Space  | Encapsulation | Transport            | Primary Use                                      |
| ---------- | ----------------- | ------------- | -------------------- | ------------------------------------------------ |
| VLAN       | 12-bit (4096 max) | 802.1Q tag    | Layer 2 domain       | Campus segmentation                              |
| VXLAN      | 24-bit VNI (16M+) | UDP 4789      | Layer 2 over Layer 3 | Data center multi-tenancy and overlay networking |

Why it matters: VXLAN solves VLAN scale limits and enables stretched Layer 2 segments across routed networks.

---

## First-Pass Troubleshooting (Routing/Switching)

1. Verify interface state: `show ip interface brief`
2. Verify VLAN/trunk status: `show vlan brief`, `show interfaces trunk`
3. Verify MAC learning: `show mac address-table`
4. Verify route selection: `show ip route`
5. Verify path behavior: `traceroute` / `tracert`

---

See also: [Domain 2.1](../Domain_2_Network_Implementations/2.1_Routing_Technologies.md) and [Domain 2.2](../Domain_2_Network_Implementations/2.2_Switching_Technologies.md)
