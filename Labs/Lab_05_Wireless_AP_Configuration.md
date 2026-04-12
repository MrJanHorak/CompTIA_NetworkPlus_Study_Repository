# Lab 05: Wireless AP Configuration

**Exam Domains:** Domain 2 — Network Implementations (Objective 2.3)  
**Tool Required:** Cisco Packet Tracer  
**Estimated Time:** 45–60 minutes  
**Difficulty:** Intermediate

---

## Objectives

By the end of this lab you will be able to:

- Deploy a wireless access point (AP) in Packet Tracer
- Configure SSID, security mode, encryption, and channel
- Connect wireless clients (laptops) to the AP
- Verify wireless connectivity with ping tests
- Apply wireless security hardening best practices
- Configure a wireless guest network on a separate SSID

---

## Background

**Review before starting:**

- [2.3 Wireless Technologies](../Domain_2_Network_Implementations/2.3_Wireless_Technologies.md) — Standards, WPA3, 802.1X, channel selection
- [Wireless Standards Cheat Sheet](../Cheat_Sheets/Wireless_Standards.md)

---

## Lab Topology

```
[Laptop 1 — WiFi]          [Laptop 2 — WiFi]
       |                          |
       +-------[Wireless AP]------+
                     |
               [Switch (Fa0/1)]
                     |
               [Router (Gi0/0)]
               192.168.1.1/24 (LAN)
                     |
               [Internet cloud — simulated]
```

### Address Plan

| Device             | IP              | Assignment |
| ------------------ | --------------- | ---------- |
| Router Gi0/0 (LAN) | 192.168.1.1/24  | Static     |
| AP (wired port)    | 192.168.1.2/24  | Static     |
| Laptop 1           | 192.168.1.10–50 | DHCP       |
| Laptop 2           | 192.168.1.10–50 | DHCP       |

---

## Part 1: Build the Topology

1. In Packet Tracer, drag:
   - One **Router-PT** labeled `Router`
   - One **2960 Switch**
   - One **Access Point** (from Wireless Devices category — use `AccessPoint-PT`)
   - Two **Laptop-PT** labeled `Laptop1` and `Laptop2`

2. Connect with cables:
   - Router Gi0/0 → Switch Fa0/1 (**Copper Straight-Through**)
   - Switch Fa0/2 → AP Port 1 (**Copper Straight-Through**)

3. No physical cable connects to laptops — they connect wirelessly.

---

## Part 2: Configure the Router

```
Router> enable
Router# configure terminal

Router(config)# interface GigabitEthernet0/0
Router(config-if)# ip address 192.168.1.1 255.255.255.0
Router(config-if)# no shutdown
Router(config-if)# exit

! Configure DHCP pool for wireless clients
Router(config)# ip dhcp excluded-address 192.168.1.1 192.168.1.9
Router(config)# ip dhcp pool WIFI-POOL
Router(dhcp-config)# network 192.168.1.0 255.255.255.0
Router(dhcp-config)# default-router 192.168.1.1
Router(dhcp-config)# dns-server 8.8.8.8
Router(dhcp-config)# exit

Router(config)# end
```

---

## Part 3: Configure the Wireless Access Point

1. Click the **AP** in the workspace
2. Click the **Config** tab

### Step 3A — Set the AP Interface IP

1. Under **INTERFACE → Port 1**, set:
   - IP Address: `192.168.1.2`
   - Subnet Mask: `255.255.255.0`
   - Gateway: `192.168.1.1`

### Step 3B — Configure the Primary SSID (WPA2)

1. Click **INTERFACE → Wireless** in the AP Config tab
2. Set the following:

| Setting         | Value                          |
| --------------- | ------------------------------ |
| SSID            | `CorpNetwork`                  |
| Channel         | `6` (2.4 GHz, non-overlapping) |
| Authentication  | `WPA2-PSK`                     |
| PSK Pass Phrase | `SecurePass1234`               |
| Encryption      | `AES`                          |

3. Ensure **SSID Broadcast** is enabled for this exercise (in production, disabling it adds minor obscurity)

> **Exam Tip:** On the real exam, always select WPA3 if available. In this Packet Tracer lab, WPA2-PSK with AES is the closest equivalent supported.

---

## Part 4: Connect Laptops Wirelessly

### Add a Wireless NIC to Each Laptop

By default, Laptop-PT devices may have a wired NIC. To use WiFi:

1. Click **Laptop1** → **Physical** tab
2. Power off the laptop (click the power button icon)
3. Drag the existing wired NIC out of the slot, then drag a **Wireless WPC300N** card into the slot
4. Power the laptop back on

Repeat for Laptop2.

### Configure Wireless Connection on Laptop 1

1. Click **Laptop1** → **Desktop** → **PC Wireless**
2. Click the **Connect** tab
3. You should see `CorpNetwork` in the list
4. Click **Connect**
5. Enter the pre-shared key: `SecurePass1234`
6. Click **Connect**

Repeat for Laptop2.

### Verify IP Assignment

1. Click **Laptop1** → **Desktop** → **IP Configuration**
2. Select **DHCP**
3. Laptop should receive an IP in the `192.168.1.10–50` range
4. Verify: **Default Gateway** shows `192.168.1.1` and **DNS** shows `8.8.8.8`

---

## Part 5: Verify Wireless Connectivity

### Ping the Router Gateway

From Laptop1 Desktop → Command Prompt:

```
ping 192.168.1.1
```

Expected: 4 replies from the router

### Ping Between Laptops

From Laptop1 Desktop → Command Prompt:

```
ping [Laptop2's IP address]
```

Expected: 4 replies — both laptops are on the same network through the AP

---

## Part 6: Apply Wireless Security Hardening

Work through the following hardening steps in the AP config. For each one, understand **why** it matters:

| Hardening Step                   | Where to Configure            | Why It Matters                            |
| -------------------------------- | ----------------------------- | ----------------------------------------- |
| Disable WPS                      | AP Config → Wireless          | WPS PIN is brute-forceable in hours       |
| Change default admin password    | AP Config → Global → Password | Default passwords are publicly known      |
| Use AES (not TKIP)               | Encryption setting            | TKIP is vulnerable to KRACK-style attacks |
| Disable unused SSIDs             | AP Config → Wireless          | Reduces attack surface                    |
| Enable AP isolation (guest mode) | Per SSID setting              | Prevents client-to-client attacks         |

---

## Part 7: Guest Network — Second SSID

In production environments, a guest SSID is separate from the corporate network.

### Add a Guest SSID (Challenge)

1. In the AP Config, look for a way to add a second SSID or VLAN-tagged SSID
2. Configure:
   - SSID: `GuestWifi`
   - Authentication: WPA2-PSK
   - PSK: `GuestOnly9999`
   - If supported: VLAN tag 20

**Note:** Full guest network isolation requires VLAN configuration on the switch and router (as covered in Lab 02). The goal here is understanding that separate SSIDs should map to separate VLANs and separate DHCP pools.

---

## Part 8: Wireless Troubleshooting Scenarios

### Scenario A — Cannot See SSID

**Possible causes:**

1. SSID broadcast disabled — verify AP config
2. Wrong channel / frequency — confirm laptop supports 2.4 GHz vs 5 GHz
3. AP is too far away — signal strength too low
4. AP is down — check physical connections and switch port status

### Scenario B — Can See SSID but Cannot Connect

**Possible causes:**

1. Wrong passphrase — re-enter
2. Security mismatch — client using WPA vs AP using WPA2
3. MAC address filtering blocking the client
4. Client NIC driver issue — reset wireless adapter

### Scenario C — Connected but No Internet

**Possible causes:**

1. No IP address received — DHCP server not reachable (`ipconfig` shows 169.254.x.x)
2. Correct IP but no gateway — default gateway not set in DHCP pool
3. DNS failure — `ping 8.8.8.8` works but `ping google.com` fails

Work through the Scenario C troubleshooting using the methodology from Lab 04.

---

## 802.11 Standard Quick Reference

| Standard | Wi-Fi Name | Frequency   | Max Speed | Notes                |
| -------- | ---------- | ----------- | --------- | -------------------- |
| 802.11b  | Wi-Fi 1    | 2.4 GHz     | 11 Mbps   | Oldest; avoid        |
| 802.11a  | Wi-Fi 2    | 5 GHz       | 54 Mbps   | 5 GHz, fewer walls   |
| 802.11g  | Wi-Fi 3    | 2.4 GHz     | 54 Mbps   | Legacy               |
| 802.11n  | Wi-Fi 4    | 2.4/5 GHz   | 600 Mbps  | MIMO                 |
| 802.11ac | Wi-Fi 5    | 5 GHz       | 3.5 Gbps  | MU-MIMO, beamforming |
| 802.11ax | Wi-Fi 6/6E | 2.4/5/6 GHz | 9.6 Gbps  | OFDMA, BSS Coloring  |
| 802.11be | Wi-Fi 7    | 2.4/5/6 GHz | 46 Gbps   | MLO, 320 MHz         |

---

## Active Recall Check

1. What is the difference between WPA2-PSK and WPA2-Enterprise (802.1X)?
2. Why is channel 6 a good choice for 2.4 GHz deployments?
3. What does OFDMA improve in Wi-Fi 6 networks?
4. Why is WPS considered a vulnerability?
5. A laptop shows as connected to the AP but gets a `169.254.x.x` address. Where is the failure?

---

Previous: [Lab 04 — CLI Diagnostic Drills](Lab_04_CLI_Diagnostic_Drills.md) | Next: [Lab 06 — Security ACL and Segmentation](Lab_06_Security_ACL_and_Segmentation.md)
