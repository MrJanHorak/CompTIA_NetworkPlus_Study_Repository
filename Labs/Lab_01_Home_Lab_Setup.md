# Lab 01: Home Lab Setup

**Exam Domains:** All Domains  
**Estimated Time:** 30–60 minutes  
**Difficulty:** Beginner

---

## Objectives

By the end of this lab you will have:

- Installed Cisco Packet Tracer
- Installed Wireshark
- Optionally set up VirtualBox with a test VM
- Verified your environment is ready for Labs 02–05

---

## Part 1: Cisco Packet Tracer

Packet Tracer is a free, official Cisco network simulator. It is the primary tool used in Labs 02, 03, and 05.

### Installation Steps

1. Go to [netacad.com](https://www.netacad.com)
2. Create a free **Cisco Networking Academy** account
3. Navigate to **Resources → Packet Tracer**
4. Download the version for your OS (Windows / Mac / Linux)
5. Install and log in with your Networking Academy credentials

### Verify Installation

1. Open Packet Tracer
2. Drag a **Switch-PT** and a **PC-PT** onto the workspace
3. Connect them with a **Copper Straight-Through** cable
4. Click the PC → Desktop tab → Command Prompt
5. Verify the interface: the PC should show an IP address or allow manual configuration

---

## Part 2: Wireshark

Wireshark captures live network traffic on your real machine for packet analysis.

### Installation Steps

1. Go to [wireshark.org/download.html](https://www.wireshark.org/download.html)
2. Download the stable release for your OS
3. Install — accept the default options including WinPcap/Npcap driver (Windows)

### Verify Installation

1. Open Wireshark
2. Select your active network interface (usually labeled with an activity graph)
3. Click the blue shark fin (Start capture)
4. Open a browser and navigate to any website
5. Stop capture — you should see DNS queries (port 53), TCP handshakes, and HTTP/HTTPS traffic
6. In the filter bar, type `dns` and press Enter to filter only DNS traffic

---

## Part 3: VirtualBox (Optional — for DHCP/DNS Server Labs)

VirtualBox allows you to run virtual machines for server-based lab scenarios.

### Installation Steps

1. Go to [virtualbox.org/wiki/Downloads](https://www.virtualbox.org/wiki/Downloads)
2. Download VirtualBox platform package for your OS
3. Also download the **VirtualBox Extension Pack** (same page)
4. Install VirtualBox first, then double-click the Extension Pack to add it

### Download a Test OS

| OS                       | Download                                                         | Notes                                    |
| ------------------------ | ---------------------------------------------------------------- | ---------------------------------------- |
| Ubuntu Server 22.04 LTS  | [ubuntu.com/download/server](https://ubuntu.com/download/server) | Good for Linux CLI labs                  |
| Windows Server 2022 Eval | [microsoft.com/evalcenter](https://www.microsoft.com/evalcenter) | For DHCP/DNS Server roles (180-day eval) |

### Create a Test VM

1. In VirtualBox, click **New**
2. Name: `Ubuntu-Network-Lab`, Type: Linux, Version: Ubuntu 64-bit
3. RAM: 1024 MB minimum, 2048 MB recommended
4. Create a new virtual hard disk: 10 GB, VDI, dynamically allocated
5. In Settings → Storage, attach your downloaded ISO to the virtual optical drive
6. Start the VM and complete OS installation

---

## Part 4: Install Optional CLI Tools (Windows)

For Lab 04 you will use Windows command-line tools. Verify they are all available:

```cmd
ipconfig /?
ping /?
tracert /?
netstat /?
arp /?
nslookup /?
route /?
pathping /?
```

Each command should return its help text. All are included in Windows 10/11 by default.

---

## Part 5: Quick Packet Tracer Orientation

Practice navigating the interface before Lab 02:

### Key Interface Areas

| Area                         | Location     | Purpose                                               |
| ---------------------------- | ------------ | ----------------------------------------------------- |
| Device Type Panel            | Bottom left  | Categories: Network Devices, End Devices, Connections |
| Workspace                    | Center       | Drag and drop devices here                            |
| Physical mode / Logical mode | Top          | Toggle between views                                  |
| Simulation mode              | Bottom right | Step-through packet animation                         |

### Building Your First Network

Build this simple topology:

```
[PC1]---copper straight-through---[Switch]---copper straight-through---[PC2]
```

1. Drag two **PC-PT** and one **2960 Switch** onto the workspace
2. Select **Copper Straight-Through** cable from Connections panel
3. Connect PC1 FastEthernet0 → Switch FastEthernet0/1
4. Connect PC2 FastEthernet0 → Switch FastEthernet0/2
5. Configure IP addresses:
   - PC1: click → Desktop → IP Configuration → IP: `192.168.1.10`, Mask: `255.255.255.0`
   - PC2: click → Desktop → IP Configuration → IP: `192.168.1.20`, Mask: `255.255.255.0`
6. From PC1 Desktop → Command Prompt, type: `ping 192.168.1.20`
7. You should receive 4 replies — Layer 2 and Layer 3 connectivity confirmed

---

## Lab Complete

You now have a working lab environment. Proceed to:

- [Lab 02 — VLAN and Trunking](Lab_02_VLAN_and_Trunking.md)
- [Lab 03 — DHCP and DNS Configuration](Lab_03_DHCP_and_DNS_Configuration.md)

---

Previous: [Labs README](README.md) | Next: [Lab 02 — VLAN and Trunking](Lab_02_VLAN_and_Trunking.md)
