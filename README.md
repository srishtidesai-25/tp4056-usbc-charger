# TP4056 USB-C Li-Ion Battery Charger PCB

A compact, functional **1A single-cell Li-Ion / LiPo battery charger** with a **USB Type-C** input, designed in KiCad from open-source hardware documentation and the TP4056 datasheet.

> **Open-Source Reference:** Inspired by [ebastler/unified-usb-pcb](https://github.com/ebastler/unified-usb-pcb) (`unified-usb-pcb_batt`) and the NanJing Top Power TP4056 datasheet.

---

## 1. Key Datasheet & Design Parameters

| Parameter | Specification | Design Implementation |
| :--- | :--- | :--- |
| **Charger IC** | `TP4056-42-ESOP8` | Standalone CC/CV linear Li-Ion charger with exposed thermal pad |
| **Input Voltage ($V_{IN}$)** | $4.5\text{ V} - 5.5\text{ V}$ (USB-C) | USB-C receptacle with dual **$5.1\text{ k}\Omega$** `CC1`/`CC2` pull-down resistors |
| **Charge Voltage** | $4.2\text{ V} \pm 1\%$ | Fixed single-cell Li-Ion float voltage |
| **Charge Current ($I_{BAT}$)** | **$1\text{ A}$** | Set via $R_{PROG} = 1.2\text{ k}\Omega$ ($I_{BAT} \approx \frac{1200}{R_{PROG}}$) |
| **Status Indicators** | Dual `0805` LEDs | `CHRG` (Charging) & `STDBY` (Full) with $1\text{ k}\Omega$ resistors |
| **Filtering** | Input & Output Caps | $10\ \mu\text{F}$ (`0805`) on both `VCC` and `VBAT` |

---

## 2. Schematic Diagram
![Schematic](schematic.png)

---

## 3. PCB Layout & 3D Render

### 2D PCB Layout
![PCB Layout](pcb_layout.png)

### 3D Board View
![3D View](pcb_3d.png)

- **Compact SMD Design:** `ESOP-8` IC + `0805` passives + flush-edge USB-C port.
- **Thermal & Ground Management:** Dual-layer (`F.Cu` + `B.Cu`) `GND` filled zones connected to the `TP4056` exposed thermal pad via thermal vias.
- **Verification:** Passed both **ERC** and **DRC** with **0 Errors**.
