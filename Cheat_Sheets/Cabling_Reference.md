# Cheat Sheet: Cabling Reference

> T568A/B pinouts, cable categories, fiber types, and connector identification.

---

## T568A vs T568B Pinout

| Pin | T568A Wire Color | T568B Wire Color | Function     |
| --- | ---------------- | ---------------- | ------------ |
| 1   | White/Green      | **White/Orange** | Transmit +   |
| 2   | Green            | **Orange**       | Transmit −   |
| 3   | White/Orange     | **White/Green**  | Receive +    |
| 4   | Blue             | Blue             | Unused / PoE |
| 5   | White/Blue       | White/Blue       | Unused / PoE |
| 6   | Orange           | **Green**        | Receive −    |
| 7   | White/Brown      | White/Brown      | Unused / PoE |
| 8   | Brown            | Brown            | Unused / PoE |

**The only difference:** T568A and T568B swap the orange and green pairs.

**Memory aid:**

- **A** = **A**pple = **Green** leads on pins 1–2
- **B** = **B**asketball = **Orange** leads on pins 1–2

---

## Cable Type Reference

### Straight-Through vs Crossover vs Rollover

| Cable                  | Wiring                                   | Connects                                            |
| ---------------------- | ---------------------------------------- | --------------------------------------------------- |
| **Straight-through**   | Same standard both ends                  | Unlike devices: PC→Switch, Switch→Router            |
| **Crossover**          | T568A on one end, T568B on other         | Like devices: Switch→Switch, PC→PC                  |
| **Rollover (Console)** | Pins reversed end-to-end (pin 1↔8, 2↔7…) | Console port: PC RS-232/USB → Router/Switch console |

> Modern devices support **Auto-MDI/MDI-X**, making crossover cables largely unnecessary.

---

## Twisted Pair Category Quick Reference

| Category | Speed              | Max Distance | Notes                                |
| -------- | ------------------ | ------------ | ------------------------------------ |
| Cat 5    | 100 Mbps           | 100 m        | Legacy                               |
| Cat 5e   | 1 Gbps             | 100 m        | Common in older installs             |
| Cat 6    | 1 Gbps / 10 Gbps\* | 100 m / 55 m | \*10 Gbps only at ≤55 m              |
| Cat 6a   | **10 Gbps**        | **100 m**    | Augmented; full 10G at full distance |
| Cat 7    | 10 Gbps            | 100 m        | Shielded; GG45 connector             |
| Cat 8    | 25–40 Gbps         | 30 m         | Data center only                     |

**Connector:** RJ-45 (8P8C) for all standard Ethernet

---

## Fiber Optic Reference

| Property      | Single-Mode (SMF)            | Multi-Mode (MMF)                  |
| ------------- | ---------------------------- | --------------------------------- |
| Core diameter | 8–10 µm                      | 50 or 62.5 µm                     |
| Light source  | **Laser**                    | LED                               |
| Max distance  | Tens of kilometers           | ~550 m (OM4)                      |
| Cost          | Higher                       | Lower                             |
| Jacket color  | **Yellow**                   | Orange (OM1/OM2) / Aqua (OM3/OM4) |
| Use           | WAN, carrier, inter-building | Intra-building, data center       |

### Fiber Connectors

| Connector | Shape         | Locking            | Notes                                |
| --------- | ------------- | ------------------ | ------------------------------------ |
| **LC**    | Small square  | Push-pull latch    | Most common modern connector         |
| **SC**    | Larger square | Push-pull          | Legacy; still common in data centers |
| **ST**    | Round         | Bayonet twist-lock | Legacy installations                 |
| **FC**    | Round         | Screw-on           | High-vibration environments          |
| **MTRJ**  | Small duplex  | Snap               | Legacy enterprise                    |

### Fiber Polish Types

| Type    | End-Face  | Visual ID                | Use             |
| ------- | --------- | ------------------------ | --------------- |
| PC      | Flat      | Blue connector body      | General         |
| UPC     | Fine flat | Blue connector body      | Standard data   |
| **APC** | 8° angle  | **Green** connector body | Long-haul, CATV |

---

## Coaxial Cable Reference

| Type  | Impedance | Connector      | Use                     |
| ----- | --------- | -------------- | ----------------------- |
| RG-6  | 75 Ω      | F-type (screw) | Cable modem, CATV       |
| RG-59 | 75 Ω      | F-type / BNC   | Legacy CCTV             |
| RG-58 | 50 Ω      | BNC            | Legacy 10BASE2 Ethernet |

---

## Power over Ethernet (PoE) Standards

| Standard     | IEEE    | Max Power                  | Typical Use                     |
| ------------ | ------- | -------------------------- | ------------------------------- |
| PoE          | 802.3af | 15.4 W (12.95 W at device) | Basic WAPs, IP phones           |
| PoE+         | 802.3at | 30 W (25.5 W at device)    | Higher-power WAPs, video phones |
| PoE++ Type 3 | 802.3bt | 60 W                       | PTZ cameras, thin clients       |
| PoE++ Type 4 | 802.3bt | 100 W                      | Laptops, displays               |

---

## SFP Transceiver Reference

| Module | Max Speed | Notes                   |
| ------ | --------- | ----------------------- |
| SFP    | 1 Gbps    | Accepts fiber or copper |
| SFP+   | 10 Gbps   | Enhanced SFP            |
| QSFP   | 40 Gbps   | 4 × 10G lanes           |
| QSFP28 | 100 Gbps  | 4 × 25G lanes           |
| GBIC   | 1 Gbps    | Older; larger than SFP  |

---

_See [Domain 2.4 — Physical Connectivity](../Domain_2_Network_Implementations/2.4_Physical_Connectivity.md) for full cabling notes._
