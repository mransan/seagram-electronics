# T02: Install & Wire Fresh Water Tank Sensors

* **Task ID:** `T02`
* **Status:** `In Progress`
* **Zones:** `BAT` (Battery Area / Port Tank End), `NST` (Under Nav Seat /
  Starboard Tank Aft End), `NAV` (Nav Station)
* **Dependencies:** None for sensor installation and cabling; final analog
  termination depends on `NAV-GW-HALMET` installation at `NAV`.
* **Printable Labels:** [`02-wire-tank-sensors-labels.html`](
  02-wire-tank-sensors-labels.html)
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
(`T1`, accessed in the Battery Area `BAT`)** and **Starboard (`T2`, accessed
under the Nav Seat `NST`)** molded polyethylene fresh water tanks, and pre-wire
both sensors cleanly up to the Nav Station (`NAV`) via two mounted WAGO
junction hubs.

Instead of pulling two separate long cables from both sides of the yacht to the
Nav Station, the wiring consolidates under the nav seat (`NST`):

1. **Battery Area / Port Tank End (`BAT`):** Sensor pigtail terminates at the
   **Battery-Area WAGO Hub** (`2x WAGO 221-412` in `2x WAGO 221-502` mounting
   carriers) to bridge onto a 2-conductor extension cable running across to the
   under-nav-seat storage locker (`NST`).
2. **Under Nav Seat / Starboard Tank Aft End (`NST`):** Both the port extension
   pair (`T1`) and the starboard sensor pigtail (`T2`) terminate at the
   **Under-Nav-Seat WAGO Hub** (`4x WAGO 221-412` in `4x WAGO 221-502` mounting
   carriers), transitioning cleanly into a single **4-conductor trunk cable**
   routed up to the Nav Station (`NAV`).
3. **Nav Station (`NAV`):** The 4-conductor trunk terminates (or coils neatly
   with labels until commissioning) at `NAV-GW-HALMET` analog inputs **`A1`**
   (Port Tank `T1`) and **`A2`** (Starboard Tank `T2`), configured with
   HALMET's onboard **10 mA Constant-Current Source (CCS)** jumpers.

---

## 2. Wiring Schema & Labeling Topology

```mermaid
flowchart LR
    subgraph BAT["BAT: Battery Area (Port Tank End)"]
        BAT_SNS["BAT-SNS-WTR\nPort Tank Sender (T1)\n(2-Wire Pigtail)"]
        subgraph BAT_HUB["BAT-HUB-WAGO (2x 221-412 in 221-502)"]
            BW1["BAT-W1: T1+"]
            BW2["BAT-W2: T1-"]
        end
        BAT_SNS -->|"CBL-TNK-BAT-WAGO\n(Lead 1)"| BW1
        BAT_SNS -->|"CBL-TNK-BAT-WAGO\n(Lead 2)"| BW2
    end

    subgraph NST["NST: Under Nav Seat (Stbd Tank Aft End)"]
        NST_SNS["NST-SNS-WTR\nStarboard Tank Sender (T2)\n(2-Wire Pigtail)"]
        subgraph NST_HUB["NST-HUB-WAGO (4x 221-412 in 221-502)"]
            NW1["NST-W1: T1+"]
            NW2["NST-W2: T1-"]
            NW3["NST-W3: T2+"]
            NW4["NST-W4: T2-"]
        end
        NST_SNS -->|"CBL-TNK-NST-WAGO\n(Lead 1)"| NW3
        NST_SNS -->|"CBL-TNK-NST-WAGO\n(Lead 2)"| NW4
    end

    subgraph NAV["NAV: Nav Station (Future HALMET)"]
        HALMET["NAV-GW-HALMET\nA1+/A1- (Port T1, CCS ON)\nA2+/A2- (Stbd T2, CCS ON)"]
    end

    BW1 -->|"CBL-TNK-BAT-NST\n2-Core Ext (T1+)"| NW1
    BW2 -->|"CBL-TNK-BAT-NST\n2-Core Ext (T1-)"| NW2

    NW1 -.->|"CBL-TNK-NST-NAV\n4-Core Trunk (T1+ -> A1+)"| HALMET
    NW2 -.->|"CBL-TNK-NST-NAV\n4-Core Trunk (T1- -> A1-)"| HALMET
    NW3 -.->|"CBL-TNK-NST-NAV\n4-Core Trunk (T2+ -> A2+)"| HALMET
    NW4 -.->|"CBL-TNK-NST-NAV\n4-Core Trunk (T2- -> A2-)"| HALMET
```

*(Dashed lines to `NAV-GW-HALMET` indicate future termination once HALMET is
mounted at `NAV`; during T02, cap and label the 4 trunk conductors at `NAV`.)*

---

## 3. Component & WAGO Hub Label Schedule

### 3.1 Physical Devices & Junction Hubs

| Label ID | Component / Part | Qty | Location | Notes |
| :--- | :--- | :--- | :--- | :--- |
| `BAT-SNS-WTR` | Resistive Tank Level Sensor (AliExpress) | 1 | `BAT` | Port fresh water tank (`T1`), sensor end in battery area. 1.5" NPT bung or SAE 5-hole flange mount. |
| `BAT-HUB-WAGO` | WAGO `221-412` (2-port) in `221-502` carrier | 2 | `BAT` | Screw-mounted in battery area away from high-current bus bars. Slots `BAT-W1`..`BAT-W2`. |
| `NST-SNS-WTR` | Resistive Tank Level Sensor (AliExpress) | 1 | `NST` | Starboard fresh water tank (`T2`), aft end under nav seat. 1.5" NPT bung or SAE 5-hole flange mount. |
| `NST-HUB-WAGO` | WAGO `221-412` (2-port) in `221-502` carrier | 4 | `NST` | Screw-mounted inside under-nav-seat storage locker. Slots `NST-W1`..`NST-W4`. |
| `NAV-GW-HALMET` | Hat Labs HALMET (Future Destination) | 1 | `NAV` | Target channels `A1` (`T1` Port) & `A2` (`T2` Stbd) with CCS jumpers ON. |

### 3.2 WAGO Carrier Slot & Signal Pinout Map

Resistive tank senders are passive, non-polarized resistor ladders, so either
sensor lead can map to `+` or `-`. Following a consistent convention below
keeps troubleshooting and future HALMET hookup unambiguous:

| Hub & Carrier Label | Signal ID | Input Side (Sensor / Ext) | Output Side (Cable -> Destination) | Future HALMET Pin |
| :--- | :--- | :--- | :--- | :--- |
| `BAT-W1` | `T1+` | `BAT-SNS-WTR` Lead 1 (e.g. Blue/Red) | `CBL-TNK-BAT-NST` Wire 1 -> `NST-W1` | `A1+` (10 mA CCS) |
| `BAT-W2` | `T1-` | `BAT-SNS-WTR` Lead 2 (e.g. Black) | `CBL-TNK-BAT-NST` Wire 2 -> `NST-W2` | `A1-` (Iso GND) |
| `NST-W1` | `T1+` | `CBL-TNK-BAT-NST` Wire 1 (from `BAT-W1`) | `CBL-TNK-NST-NAV` Cond 1 -> `NAV` | `A1+` (10 mA CCS) |
| `NST-W2` | `T1-` | `CBL-TNK-BAT-NST` Wire 2 (from `BAT-W2`) | `CBL-TNK-NST-NAV` Cond 2 -> `NAV` | `A1-` (Iso GND) |
| `NST-W3` | `T2+` | `NST-SNS-WTR` Lead 1 (e.g. Blue/Red) | `CBL-TNK-NST-NAV` Cond 3 -> `NAV` | `A2+` (10 mA CCS) |
| `NST-W4` | `T2-` | `NST-SNS-WTR` Lead 2 (e.g. Black) | `CBL-TNK-NST-NAV` Cond 4 -> `NAV` | `A2-` (Iso GND) |

> [!TIP] **Record Actual Conductor Colors:** Once `CBL-TNK-BAT-NST` and
> `CBL-TNK-NST-NAV` are cut and stripped, update the table above with the exact
> wire colors used for `Cond 1`–`Cond 4` (e.g., Red/Black for `T1` and
> White/Green or Brown/Blue for `T2`).

---

## 4. Cable & Label Schedule

Print labels from [`02-wire-tank-sensors-labels.html`](
02-wire-tank-sensors-labels.html) (inline small font or perpendicular wrap/flag
larger font) and label **both ends** of each cable with its `Cable ID`:

| Cable ID | Conductors & Recommended Spec | Route (From -> To) | Notes |
| :--- | :--- | :--- | :--- |
| `CBL-TNK-BAT-WAGO` | 2-wire factory sensor pigtail | `BAT-SNS-WTR` -> `BAT-HUB-WAGO` | Keep slack for sensor removal; secure with P-clip strain relief. |
| `CBL-TNK-BAT-NST` | 2-core sheathed marine tinned cable (22–18 AWG) | `BAT-HUB-WAGO` -> `NST-HUB-WAGO` | Carries `T1+` and `T1-` from battery area to under-nav-seat hub. |
| `CBL-TNK-NST-WAGO` | 2-wire factory sensor pigtail | `NST-SNS-WTR` -> `NST-HUB-WAGO` | Keep slack for sensor removal; secure with P-clip strain relief. |
| `CBL-TNK-NST-NAV` | 4-core sheathed marine tinned cable (22–18 AWG, shielded preferred) | `NST-HUB-WAGO` -> `NAV` | Carries `T1+`/`T1-` and `T2+`/`T2-` up to Nav Station. Leave 30–50 cm service loop at `NAV`. |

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
* **Carrier Mounting & Clearance:** Fasten the `221-502` mounting carriers to a
  dry vertical surface above tank-top level (or inside a small IP65 junction
  box). In `BAT`, keep `BAT-HUB-WAGO` and sensor leads well separated from
  high-current battery cables, fuses, combiner, and negative bus bar to avoid
  chafing or EMI. Add cable clamps within 10 cm of each hub for strain relief.
* **Built-In Test Slots:** The `221-502` carrier keeps the WAGO `221-412` test
  slots accessible so you can probe tank resistance directly at `BAT-HUB-WAGO`
  or `NST-HUB-WAGO` with multimeter needles without opening levers.
* **Tank-Side Moisture & Gasket Seal:** Verify sender float stem clearance (at
  least 15–25 mm above tank bottom to prevent binding) and test gasket / thread
  seal against leaks when tanks are filled.

---

## 6. Execution & Verification Checklist

### Bench & Mechanical Installation
- [ ] Bench-test both `BAT-SNS-WTR` and `NST-SNS-WTR` with a multimeter across
  full float travel; record sensor standard (`0–190 Ω` EU or `240–33 Ω` US) and
  actual Empty / Mid / Full ohm readings:
  - [ ] `BAT-SNS-WTR` (`T1` Port): Empty = `___ Ω`, Full = `___ Ω`
  - [ ] `NST-SNS-WTR` (`T2` Stbd): Empty = `___ Ω`, Full = `___ Ω`
- [ ] Install `BAT-SNS-WTR` into port fresh water tank (`BAT`) and verify
  leak-free seal.
- [ ] Install `NST-SNS-WTR` into starboard fresh water tank (`NST`) and verify
  leak-free seal.

### WAGO Hubs & Cabling
- [ ] Mount `BAT-HUB-WAGO` (`2x 221-502` + `2x 221-412`), label `BAT-W1: T1+`
  and `BAT-W2: T1-`, and terminate `CBL-TNK-BAT-WAGO`.
- [ ] Pull and secure `CBL-TNK-BAT-NST` (2-core) from `BAT-HUB-WAGO` to
  `NST-HUB-WAGO`; label both ends.
- [ ] Mount `NST-HUB-WAGO` (`4x 221-502` + `4x 221-412`), label `NST-W1: T1+`,
  `NST-W2: T1-`, `NST-W3: T2+`, `NST-W4: T2-`.
- [ ] Terminate `CBL-TNK-BAT-NST` (`NST-W1`/`NST-W2`) and `CBL-TNK-NST-WAGO`
  (`NST-W3`/`NST-W4`).
- [ ] Pull and secure `CBL-TNK-NST-NAV` (4-core trunk) from `NST-HUB-WAGO` up
  to `NAV`; label both ends and tag individual conductors (`T1+`, `T1-`, `T2+`,
  `T2-`) at `NAV`.
- [ ] Record actual wire colors in Section 3.2 above.

### Electrical Verification at Nav Station (`NAV`)
- [ ] Measure resistance across `T1+` / `T1-` at the `NAV` end of
  `CBL-TNK-NST-NAV`; confirm it matches `BAT-SNS-WTR` bench reading (+ < 1 Ω
  cable loop resistance).
- [ ] Measure resistance across `T2+` / `T2-` at the `NAV` end of
  `CBL-TNK-NST-NAV`; confirm it matches `NST-SNS-WTR` bench reading (+ < 1 Ω
  cable loop resistance).
- [ ] Verify open circuit (`OL` / infinite Ω) between `T1` conductors and `T2`
  conductors, and between all conductors and vessel DC ground.
- [ ] Cap exposed conductor ends at `NAV` (or terminate on spare WAGO/terminal
  block) until `NAV-GW-HALMET` is installed (`A1` & `A2`, CCS jumpers ON).
- [ ] Update status in [`tasks/README.md`](README.md) to `Completed`.
