# Lab 02: VLAN and Trunking Configuration

**Exam Domains:** Domain 2 — Network Implementations (Objective 2.2)  
**Tool Required:** Cisco Packet Tracer  
**Estimated Time:** 45–60 minutes  
**Difficulty:** Intermediate

---

## Objectives

By the end of this lab you will be able to:

- Create VLANs on a Cisco switch
- Assign access ports to specific VLANs
- Configure a trunk port between two switches
- Configure inter-VLAN routing using Router-on-a-Stick
- Verify VLAN segmentation with ping tests

---

## Background

A VLAN (Virtual LAN) logically divides a physical switch into multiple broadcast domains. Traffic in VLAN 10 cannot reach VLAN 20 by Layer 2 alone — a router is required. A trunk port carries traffic for multiple VLANs between switches.

**Review before starting:**

- [2.2 Switching Technologies](../Domain_2_Network_Implementations/2.2_Switching_Technologies.md) — VLANs, 802.1Q trunking, inter-VLAN routing

---

## Lab Topology

```
       [PC1-Sales]          [PC3-IT]
       192.168.10.10        192.168.30.10
           |                    |
     Fa0/1 (VLAN 10)     Fa0/3 (VLAN 30)
           |                    |
     +-----[Switch 1]----------+
           |
      Trunk (Fa0/24)
           |
     +-----[Switch 2]----------+
           |                    |
     Fa0/1 (VLAN 20)     Fa0/3 (VLAN 30)
           |                    |
       [PC2-HR]           [PC4-IT]
       192.168.20.10      192.168.30.20
           |
      Fa0/24 to Router Gi0/0.10/20/30
           |
       [Router-RT]
```

### IP Address Plan

| Device            | Interface | IP Address    | VLAN | Subnet |
| ----------------- | --------- | ------------- | ---- | ------ |
| PC1 (Sales)       | NIC       | 192.168.10.10 | 10   | /24    |
| PC2 (HR)          | NIC       | 192.168.20.10 | 20   | /24    |
| PC3 (IT-Sw1)      | NIC       | 192.168.30.10 | 30   | /24    |
| PC4 (IT-Sw2)      | NIC       | 192.168.30.20 | 30   | /24    |
| Router Sub-int 10 | Gi0/0.10  | 192.168.10.1  | 10   | /24    |
| Router Sub-int 20 | Gi0/0.20  | 192.168.20.1  | 20   | /24    |
| Router Sub-int 30 | Gi0/0.30  | 192.168.30.1  | 30   | /24    |

---

## Part 1: Build the Topology in Packet Tracer

1. Drag onto the workspace:
   - Two **2960 switches** — label them `Switch1` and `Switch2`
   - One **Router-PT** — label it `Router`
   - Four **PC-PT** — label them `PC1-Sales`, `PC2-HR`, `PC3-IT`, `PC4-IT`

2. Connect with **Copper Straight-Through** cables:
   - PC1-Sales → Switch1 Fa0/1
   - PC3-IT → Switch1 Fa0/3
   - PC2-HR → Switch2 Fa0/1
   - PC4-IT → Switch2 Fa0/3
   - Switch1 Fa0/24 → Switch2 Fa0/24 (trunk)
   - Switch1 Fa0/23 → Router Gi0/0 (Router-on-a-Stick)

3. Configure IP addresses on each PC (Desktop → IP Configuration):
   - PC1-Sales: IP `192.168.10.10`, Mask `255.255.255.0`, Gateway `192.168.10.1`
   - PC2-HR: IP `192.168.20.10`, Mask `255.255.255.0`, Gateway `192.168.20.1`
   - PC3-IT: IP `192.168.30.10`, Mask `255.255.255.0`, Gateway `192.168.30.1`
   - PC4-IT: IP `192.168.30.20`, Mask `255.255.255.0`, Gateway `192.168.30.1`

---

## Part 2: Configure Switch 1

Click Switch1 → CLI tab:

```
Switch> enable
Switch# configure terminal

! Create VLANs
Switch(config)# vlan 10
Switch(config-vlan)# name Sales
Switch(config-vlan)# exit

Switch(config)# vlan 20
Switch(config-vlan)# name HR
Switch(config-vlan)# exit

Switch(config)# vlan 30
Switch(config-vlan)# name IT
Switch(config-vlan)# exit

! Assign access ports
Switch(config)# interface FastEthernet0/1
Switch(config-if)# switchport mode access
Switch(config-if)# switchport access vlan 10
Switch(config-if)# exit

Switch(config)# interface FastEthernet0/3
Switch(config-if)# switchport mode access
Switch(config-if)# switchport access vlan 30
Switch(config-if)# exit

! Configure trunk port to Switch2
Switch(config)# interface FastEthernet0/24
Switch(config-if)# switchport mode trunk
Switch(config-if)# exit

! Configure trunk port to Router (for Router-on-a-Stick)
Switch(config)# interface FastEthernet0/23
Switch(config-if)# switchport mode trunk
Switch(config-if)# exit

Switch(config)# end
Switch# show vlan brief
Switch# show interfaces trunk
```

### Expected Output — `show vlan brief`

```
VLAN Name                             Status    Ports
---- -------------------------------- --------- ------
1    default                          active    ...
10   Sales                            active    Fa0/1
20   HR                               active
30   IT                               active    Fa0/3
```

---

## Part 3: Configure Switch 2

```
Switch> enable
Switch# configure terminal

Switch(config)# vlan 20
Switch(config-vlan)# name HR
Switch(config-vlan)# exit

Switch(config)# vlan 30
Switch(config-vlan)# name IT
Switch(config-vlan)# exit

Switch(config)# interface FastEthernet0/1
Switch(config-if)# switchport mode access
Switch(config-if)# switchport access vlan 20
Switch(config-if)# exit

Switch(config)# interface FastEthernet0/3
Switch(config-if)# switchport mode access
Switch(config-if)# switchport access vlan 30
Switch(config-if)# exit

Switch(config)# interface FastEthernet0/24
Switch(config-if)# switchport mode trunk
Switch(config-if)# exit

Switch(config)# end
Switch# show vlan brief
```

---

## Part 4: Configure the Router (Router-on-a-Stick)

```
Router> enable
Router# configure terminal

Router(config)# interface GigabitEthernet0/0
Router(config-if)# no shutdown
Router(config-if)# exit

! Sub-interface for VLAN 10
Router(config)# interface GigabitEthernet0/0.10
Router(config-subif)# encapsulation dot1Q 10
Router(config-subif)# ip address 192.168.10.1 255.255.255.0
Router(config-subif)# exit

! Sub-interface for VLAN 20
Router(config)# interface GigabitEthernet0/0.20
Router(config-subif)# encapsulation dot1Q 20
Router(config-subif)# ip address 192.168.20.1 255.255.255.0
Router(config-subif)# exit

! Sub-interface for VLAN 30
Router(config)# interface GigabitEthernet0/0.30
Router(config-subif)# encapsulation dot1Q 30
Router(config-subif)# ip address 192.168.30.1 255.255.255.0
Router(config-subif)# exit

Router(config)# end
Router# show ip interface brief
Router# show ip route
```

---

## Part 5: Verification Tests

### Test 1 — Intra-VLAN (should succeed)

From PC3-IT Desktop → Command Prompt:

```
ping 192.168.30.20
```

Expected: 4 replies from PC4-IT in the same VLAN

### Test 2 — Inter-VLAN (should succeed with router)

From PC1-Sales Desktop → Command Prompt:

```
ping 192.168.20.10
```

Expected: 4 replies from PC2-HR through the router

### Test 3 — VLAN Isolation Without Router (should fail)

Temporarily disconnect the router cable, then:

```
ping 192.168.20.10
```

Expected: Request timeout — VLANs cannot route without a Layer 3 device

Reconnect the router cable before proceeding.

---

## Part 6: Challenge — Port Security

Add port security to Switch1 FastEthernet0/1 (PC1-Sales):

```
Switch(config)# interface FastEthernet0/1
Switch(config-if)# switchport port-security
Switch(config-if)# switchport port-security maximum 1
Switch(config-if)# switchport port-security violation restrict
Switch(config-if)# switchport port-security mac-address sticky
Switch(config-if)# exit

Switch# show port-security interface FastEthernet0/1
```

---

## Active Recall Check

1. What command shows all VLANs and their assigned ports?
2. What is the difference between an access port and a trunk port?
3. What does `encapsulation dot1Q 10` do on a router sub-interface?
4. Why can't VLAN 10 communicate with VLAN 20 without a router?
5. What is the native VLAN and why does its misconfiguration matter?

---

Previous: [Lab 01 — Home Lab Setup](Lab_01_Home_Lab_Setup.md) | Next: [Lab 03 — DHCP and DNS](Lab_03_DHCP_and_DNS_Configuration.md)
