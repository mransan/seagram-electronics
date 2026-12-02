# T02: Install & Wire Fresh Water Tank Sensors

* **Task ID:** `T02`
* **Status:** `In Progress`
* **Zones:** `PRT` (Port Tank Bay), `STB` (Starboard Tank Bay), `NAV` (Nav
  Station)
* **Dependencies:** None for sensor installation and cabling; final analog
  termination depends on `NAV-GW-HALMET` installation at `NAV`.
* **References:**
  * [Resistive Tank Level Sensors — HALMET Integration Guide](
    ../docs/HALMET-integration/resistive-tank-level-sensors.md)
  * [HALMET Hardware Specification](../parts/HALMET.md)
  * [Purchased Tank Sensors (AliExpress)](
    https://fr.aliexpress.com/item/1005012387264252.html)
  * [Execution Tracker & Naming Convention](README.md)

---

## 1. Objective & Context

Install the two purchased resistive water level senders on Seagram's **Port
(`T1`)** and **Starboard (`T2`)** molded polyethylene fresh water tanks, and
pre-wire both sensors cleanly back to the Nav Station (`NAV`) via two mounted
WAGO junction hubs.

Instead of pulling two separate long cables from both sides of the yacht to the
Nav Station, the wiring consolidates at the starboard tank bay:

1. **Port Tank (`PRT`):** Sensor pigtail terminates at a compact **Port WAGO
   Hub** (`2x WAGO 221-412` in `2x WAGO 221-502` mounting carriers) to bridge
   onto a 2-conductor extension cable running across to the starboard tank bay.
2. **Starboard Tank (`STB`):** Both the port extension pair (`T1`) and the
   starboard sensor pigtail (`T2`) terminate at the **Starboard WAGO Hub** (`4x
   WAGO 221-412` in `4x WAGO 221-502` mounting carriers), transitioning cleanly
   into a single **4-conductor trunk cable** routed to the Nav Station.
3. **Nav Station (`NAV`):** The 4-conductor trunk terminates (or coils neatly
   with labels until commissioning) at `NAV-GW-HALMET` analog inputs **`A1`**
   (Port Tank `T1`) and **`A2`** (Starboard Tank `T2`), configured with
   HALMET's onboard **10 mA Constant-Current Source (CCS)** jumpers.

---

## 2. Wiring Schema & Labeling Topology

```mermaid
flowchart LR
    subgraph PRT["PRT: Port Tank Bay"]
        PRT_SNS["PRT-SNS-WTR\nPort Tank Sender (T1)\n(2-Wire Pigtail)"]
        subgraph PRT_HUB["PRT-HUB-WAGO (2x 221-412 in 221-502)"]
            PW1["PRT-W1: T1+"]
            PW2["PRT-W2: T1-"]
        end
        PRT_SNS -->|"CBL-TNK-PRT-WAGO\n(Lead 1)"| PW1
        PRT_SNS -->|"CBL-TNK-PRT-WAGO\n(Lead 2)"| PW2
    end

    subgraph STB["STB: Starboard Tank Bay"]
        STB_SNS["STB-SNS-WTR\nStarboard Tank Sender (T2)\n(2-Wire Pigtail)"]
        subgraph STB_HUB["STB-HUB-WAGO (4x 221-412 in 221-502)"]
            SW1["STB-W1: T1+"]
            SW2["STB-W2: T1-"]
            SW3["STB-W3: T2+"]
            SW4["STB-W4: T2-"]
        end
        STB_SNS -->|"CBL-TNK-STB-WAGO\n(Lead 1)"| SW3
        STB_SNS -->|"CBL-TNK-STB-WAGO\n(Lead 2)"| SW4
    end

    subgraph NAV["NAV: Nav Station (Future HALMET)"]
        HALMET["NAV-GW-HALMET\nA1+/A1- (Port T1, CCS ON)\nA2+/A2- (Stbd T2, CCS ON)"]
    end

    PW1 -->|"CBL-TNK-PRT-STB\n2-Core Ext (T1+)"| SW1
    PW2 -->|"CBL-TNK-PRT-STB\n2-Core Ext (T1-)"| SW2

    SW1 -.->|"CBL-TNK-STB-NAV\n4-Core Trunk (T1+ -> A1+)"| HALMET
    SW2 -.->|"CBL-TNK-STB-NAV\n4-Core Trunk (T1- -> A1-)"| HALMET
    SW3 -.->|"CBL-TNK-STB-NAV\n4-Core Trunk (T2+ -> A2+)"| HALMET
    SW4 -.->|"CBL-TNK-STB-NAV\n4-Core Trunk (T2- -> A2-)"| HALMET
```

*(Dashed lines to `NAV-GW-HALMET` indicate future termination once HALMET is
mounted at `NAV`; during T02, cap and label the 4 trunk conductors at `NAV`.)*

---

## 3. Component & WAGO Hub Label Schedule

### 3.1 Physical Devices & Junction Hubs

| Label ID | Component / Part | Qty | Location | Notes |
| :--- | :--- | :--- | :--- | :--- |
| `PRT-SNS-WTR` | Resistive Tank Level Sensor (AliExpress) | 1 | `PRT` | Port fresh water tank (`T1`). 1.5" NPT bung or SAE 5-hole flange mount. |
| `PRT-HUB-WAGO` | WAGO `221-412` (2-port) in `221-502` carrier | 2 | `PRT` | Screw-mounted on dry bulkhead near port tank. Slots `PRT-W1`..`PRT-W2`. |
| `STB-SNS-WTR` | Resistive Tank Level Sensor (AliExpress) | 1 | `STB` | Starboard fresh water tank (`T2`). 1.5" NPT bung or SAE 5-hole flange mount. |
| `STB-HUB-WAGO` | WAGO `221-412` (2-port) in `221-502` carrier | 4 | `STB` | Screw-mounted on dry bulkhead near starboard tank. Slots `STB-W1`..`STB-W4`. |
| `NAV-GW-HALMET` | Hat Labs HALMET (Future Destination) | 1 | `NAV` | Target channels `A1` (`T1` Port) & `A2` (`T2` Stbd) with CCS jumpers ON. |

### 3.2 WAGO Carrier Slot & Signal Pinout Map

Resistive tank senders are passive, non-polarized resistor ladders, so either
sensor lead can map to `+` or `-`. Following a consistent convention below
keeps troubleshooting and future HALMET hookup unambiguous:

| Hub & Carrier Label | Signal ID | Input Side (Sensor / Ext) | Output Side (Cable -> Destination) | Future HALMET Pin |
| :--- | :--- | :--- | :--- | :--- |
| `PRT-W1` | `T1+` | `PRT-SNS-WTR` Lead 1 (e.g. Blue/Red) | `CBL-TNK-PRT-STB` Wire 1 -> `STB-W1` | `A1+` (10 mA CCS) |
| `PRT-W2` | `T1-` | `PRT-SNS-WTR` Lead 2 (e.g. Black) | `CBL-TNK-PRT-STB` Wire 2 -> `STB-W2` | `A1-` (Iso GND) |
| `STB-W1` | `T1+` | `CBL-TNK-PRT-STB` Wire 1 (from `PRT-W1`) | `CBL-TNK-STB-NAV` Cond 1 -> `NAV` | `A1+` (10 mA CCS) |
| `STB-W2` | `T1-` | `CBL-TNK-PRT-STB` Wire 2 (from `PRT-W2`) | `CBL-TNK-STB-NAV` Cond 2 -> `NAV` | `A1-` (Iso GND) |
| `STB-W3` | `T2+` | `STB-SNS-WTR` Lead 1 (e.g. Blue/Red) | `CBL-TNK-STB-NAV` Cond 3 -> `NAV` | `A2+` (10 mA CCS) |
| `STB-W4` | `T2-` | `STB-SNS-WTR` Lead 2 (e.g. Black) | `CBL-TNK-STB-NAV` Cond 4 -> `NAV` | `A2-` (Iso GND) |

> [!TIP] **Record Actual Conductor Colors:** Once `CBL-TNK-PRT-STB` and
> `CBL-TNK-STB-NAV` are cut and stripped, update the table above with the exact
> wire colors used for `Cond 1`–`Cond 4` (e.g., Red/Black for `T1` and
> White/Green or Brown/Blue for `T2`).

---

## 4. Cable & Label Schedule

Label **both ends** of each cable with its `Cable ID`:

| Cable ID | Conductors & Recommended Spec | Route (From -> To) | Notes |
| :--- | :--- | :--- | :--- |
| `CBL-TNK-PRT-WAGO` | 2-wire factory sensor pigtail | `PRT-SNS-WTR` -> `PRT-HUB-WAGO` | Keep slack for sensor removal; secure with P-clip strain relief. |
| `CBL-TNK-PRT-STB` | 2-core sheathed marine tinned cable (22–18 AWG) | `PRT-HUB-WAGO` -> `STB-HUB-WAGO` | Carries `T1+` and `T1-` across to starboard junction hub. |
| `CBL-TNK-STB-WAGO` | 2-wire factory sensor pigtail | `STB-SNS-WTR` -> `STB-HUB-WAGO` | Keep slack for sensor removal; secure with P-clip strain relief. |
| `CBL-TNK-STB-NAV` | 4-core sheathed marine tinned cable (22–18 AWG, shielded preferred) | `STB-HUB-WAGO` -> `NAV` | Carries `T1+`/`T1-` and `T2+`/`T2-` to Nav Station. Leave 30–50 cm service loop at `NAV`. |

*(Per the [tank sensor integration guide](
../docs/HALMET-integration/resistive-tank-level-sensors.md), even 22 AWG over a
4 m one-way / 8 m round-trip run adds only ~0.42 Ω / ~0.2% error under HALMET's
10 mA CCS; sheathed 20 AWG or 18 AWG marine cable is ideal for abrasion and
pull durability.)*

---

## 5. Installation Best Practices (WAGO 221-412 / 221-502)

* **Strip Length:** Strip conductors to **11 mm** (`0.43 in`) using the gauge
  molded on the side of the WAGO `221-412` housing. Never tin stranded ends
  with solder before inserting into spring-clamp levers.
* **Carrier Mounting:** Fasten the `221-502` mounting carriers to a dry
  vertical surface above tank-top level (or inside a small IP65 junction box)
  and add cable clamps / zip-tie anchors within 10 cm of each hub for strain
  relief.
* **Built-In Test Slots:** The `221-502` carrier keeps the WAGO `221-412` test
  slots accessible so you can probe tank resistance directly at `PRT-HUB-WAGO`
  or `STB-HUB-WAGO` with multimeter needles without opening levers.
* **Tank-Side Moisture & Gasket Seal:** Verify sender float stem clearance (at
  least 15–25 mm above tank bottom to prevent binding) and test gasket / thread
  seal against leaks when tanks are filled.

---

## 6. Execution & Verification Checklist

### Bench & Mechanical Installation
- [ ] Bench-test both `PRT-SNS-WTR` and `STB-SNS-WTR` with a multimeter across
  full float travel; record sensor standard (`0–190 Ω` EU or `240–33 Ω` US) and
  actual Empty / Mid / Full ohm readings:
  - [ ] `PRT-SNS-WTR` (`T1`): Empty = `___ Ω`, Full = `___ Ω`
  - [ ] `STB-SNS-WTR` (`T2`): Empty = `___ Ω`, Full = `___ Ω`
- [ ] Install `PRT-SNS-WTR` into port fresh water tank and verify leak-free
  seal.
- [ ] Install `STB-SNS-WTR` into starboard fresh water tank and verify
  leak-free seal.

### WAGO Hubs & Cabling
- [ ] Mount `PRT-HUB-WAGO` (`2x 221-502` + `2x 221-412`), label `PRT-W1: T1+`
  and `PRT-W2: T1-`, and terminate `CBL-TNK-PRT-WAGO`.
- [ ] Pull and secure `CBL-TNK-PRT-STB` (2-core) from `PRT-HUB-WAGO` to
  `STB-HUB-WAGO`; label both ends.
- [ ] Mount `STB-HUB-WAGO` (`4x 221-502` + `4x 221-412`), label `STB-W1: T1+`,
  `STB-W2: T1-`, `STB-W3: T2+`, `STB-W4: T2-`.
- [ ] Terminate `CBL-TNK-PRT-STB` (`STB-W1`/`STB-W2`) and `CBL-TNK-STB-WAGO`
  (`STB-W3`/`STB-W4`).
- [ ] Pull and secure `CBL-TNK-STB-NAV` (4-core trunk) from `STB-HUB-WAGO` to
  `NAV`; label both ends and tag individual conductors (`T1+`, `T1-`, `T2+`,
  `T2-`) at `NAV`.
- [ ] Record actual wire colors in Section 3.2 above.

### Electrical Verification at Nav Station (`NAV`)
- [ ] Measure resistance across `T1+` / `T1-` at the `NAV` end of
  `CBL-TNK-STB-NAV`; confirm it matches `PRT-SNS-WTR` bench reading (+ < 1 Ω
  cable loop resistance).
- [ ] Measure resistance across `T2+` / `T2-` at the `NAV` end of
  `CBL-TNK-STB-NAV`; confirm it matches `STB-SNS-WTR` bench reading (+ < 1 Ω
  cable loop resistance).
- [ ] Verify open circuit (`OL` / infinite Ω) between `T1` conductors and `T2`
  conductors, and between all conductors and vessel DC ground.
- [ ] Cap exposed conductor ends at `NAV` (or terminate on spare WAGO/terminal
  block) until `NAV-GW-HALMET` is installed (`A1` & `A2`, CCS jumpers ON).
- [ ] Update status in [`tasks/README.md`](README.md) to `Completed`.
