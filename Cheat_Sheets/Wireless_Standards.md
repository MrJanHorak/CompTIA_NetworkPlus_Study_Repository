# Cheat Sheet: Wireless Standards

> All IEEE 802.11 standards for the N10-009 exam.

---

## 802.11 Standards Summary Table

| Standard | Wi-Fi Name | Frequency           | Max Data Rate | Channel Width     | Key Technology                       |
| -------- | ---------- | ------------------- | ------------- | ----------------- | ------------------------------------ |
| 802.11b  | —          | 2.4 GHz             | 11 Mbps       | 20 MHz            | DSSS                                 |
| 802.11a  | —          | 5 GHz               | 54 Mbps       | 20 MHz            | OFDM (first 5 GHz)                   |
| 802.11g  | —          | 2.4 GHz             | 54 Mbps       | 20 MHz            | OFDM; backward compat with 'b'       |
| 802.11n  | Wi-Fi 4    | 2.4 / 5 GHz         | 600 Mbps      | 20/40 MHz         | MIMO                                 |
| 802.11ac | Wi-Fi 5    | **5 GHz only**      | 3.5 Gbps      | Up to 160 MHz     | MU-MIMO (DL), Beamforming            |
| 802.11ax | Wi-Fi 6    | 2.4 / 5 GHz         | 9.6 Gbps      | Up to 160 MHz     | OFDMA, MU-MIMO (UL+DL), BSS Coloring |
| 802.11ax | Wi-Fi 6E   | 2.4 / 5 / **6 GHz** | 9.6 Gbps      | Up to 160 MHz     | Adds 6 GHz band                      |
| 802.11be | Wi-Fi 7    | 2.4 / 5 / 6 GHz     | **46 Gbps**   | Up to **320 MHz** | Multi-Link Operation (MLO)           |

---

## Key Technology Definitions

| Technology   | Description                                                                   | Introduced                          |
| ------------ | ----------------------------------------------------------------------------- | ----------------------------------- |
| DSSS         | Direct Sequence Spread Spectrum — data spread across full channel             | 802.11b                             |
| OFDM         | Orthogonal Frequency Division Multiplexing — divides channel into subcarriers | 802.11a/g                           |
| MIMO         | Multiple Input, Multiple Output — multiple antennas for throughput            | Wi-Fi 4                             |
| MU-MIMO      | Multi-User MIMO — serve multiple clients simultaneously                       | Wi-Fi 5 (DL only) → Wi-Fi 6 (DL+UL) |
| OFDMA        | OFDM + Multiple Access — multiple users share one channel's subcarriers       | Wi-Fi 6                             |
| Beamforming  | AP focuses signal toward specific client                                      | Wi-Fi 5+                            |
| BSS Coloring | Labels overlapping network frames to reduce interference                      | Wi-Fi 6                             |
| MLO          | Multi-Link Operation — use multiple bands simultaneously                      | Wi-Fi 7                             |

---

## Frequency Band Comparison

| Band    | Non-overlapping Channels | Range   | Interference                       | Best For                     |
| ------- | ------------------------ | ------- | ---------------------------------- | ---------------------------- |
| 2.4 GHz | 3 (CH 1, 6, 11)          | Longer  | More (microwaves, BT, other Wi-Fi) | Range-sensitive environments |
| 5 GHz   | 24+                      | Shorter | Less                               | High-performance indoor      |
| 6 GHz   | 59+                      | Short   | Near zero (exclusive to Wi-Fi 6E+) | High-density, short range    |

**Non-overlapping 2.4 GHz channels:** **1, 6, 11**

---

## Wireless Security Protocols

| Protocol | Encryption | Status                      | Auth           |
| -------- | ---------- | --------------------------- | -------------- |
| WEP      | RC4        | **Deprecated — do not use** | Pre-shared key |
| WPA      | TKIP       | **Deprecated**              | PSK / 802.1X   |
| WPA2     | AES-CCMP   | Current minimum             | PSK / 802.1X   |
| WPA3     | AES-GCMP   | **Recommended**             | SAE / 802.1X   |

**WPA3 Advantages over WPA2:**

- SAE (Simultaneous Authentication of Equals) — resistant to offline dictionary attacks
- Forward secrecy — past sessions still safe if key is later compromised
- Enhanced Open — encryption on open/public networks

---

## 802.1X Enterprise Authentication Components

| Role                  | Device                        |
| --------------------- | ----------------------------- |
| Supplicant            | Client device (laptop, phone) |
| Authenticator         | Wireless Access Point         |
| Authentication Server | RADIUS server                 |

---

## Common Wireless Troubleshooting Quick Reference

| Symptom                             | Cause                                 | Fix                                          |
| ----------------------------------- | ------------------------------------- | -------------------------------------------- |
| Slow in crowded area                | Co-channel interference               | Move to 5/6 GHz; use Wi-Fi 6 (OFDMA)         |
| Old laptop won't connect to new AP  | WPA3 only; old device supports WPA2   | Enable WPA2/WPA3 transition mode             |
| Can't connect; wrong password error | Wrong passphrase or security mismatch | Forget and re-enter; verify AP security mode |
| Dead zone in corner of building     | Coverage gap                          | Perform site survey; add AP                  |
| Rogue AP detected                   | Unauthorized AP                       | WIDS detection; disable port; enforce 802.1X |

---

_See [Domain 2.3 — Wireless Technologies](../Domain_2_Network_Implementations/2.3_Wireless_Technologies.md) for full wireless notes._
