# AC Shore-Power Conversion: 110V US to 220V European

This document describes the AC shore-power conversion on **Seagram** from the
original US **110V–120V / 60 Hz** architecture (dual 30A inlets) to European
**220V–230V / 50 Hz** shore power (dual 16A inlets) **without an isolation
transformer**.

## Conversion Status Overview

| Subsystem | Original US Setup (110V–120V) | Target EU Setup (220V–230V) | Status |
| :--- | :--- | :--- | :--- |
| **Shore Connection (Line 1)** | 1× 30A Marinco inlet | 1× 16A 220V Marinco inlet | **Done** |
| **Shore Connection (Line 2)** | 1× 30A Marinco inlet | 1× 16A 220V Marinco inlet | **Pending** |
| **Breaker Panel LEDs** | 110V-dimensioned LEDs + series resistors | Blue Sea Systems 220V LEDs | **Purchased (to install)** |
| **Wall Plugs** | 125V Leviton GFCI + parallel outlets in US boxes | 250V Leviton NEMA 6-15R/6-20R or French 2P+T (Legrand Arteor) | **Options evaluated** |
| **Overcurrent & Leakage Breakers** | 30A panel main breakers + outlet-level 120V GFCIs | SVB Marine IP65 box (`52910`) + 2× Siemens `5SV1` 16A 30mA Type A RCBOs | **Selected (to install)** |

---

## Shore Connection

The original US shore-power setup on Seagram used **two 30A Marinco shore
plugs** (Line 1 and Line 2).

For European 220V–230V operation, the inlets are being re-wired to **two 16A
220V Marinco shore plugs**:

* **Line 1:** Already converted from 30A 120V to a 16A 220V Marinco inlet.
* **Line 2:** Still to be converted from the original 30A 120V Marinco inlet to
  a matching 16A 220V Marinco inlet.

Key wiring constraints across both shore inlets:

* **Independent Neutrals:** The Neutral conductors for Shore Line 1 and Shore
  Line 2 must remain completely separate from the inlets through the breakers
  and AC panel.
* **No Onboard Neutral-Ground Bond:** Because there is no isolation
  transformer, Neutral and Protective Earth (PE / Ground) must not be bonded
  onboard; any N-PE bond will immediately trip the upstream 30mA residual
  current breakers.
* **Galvanic Isolator:** The Protective Earth wires from the inlets remain
  connected through the existing galvanic isolator outside the RCBO breakers.

---

## Breaker Panel LEDs

### Root Cause of Failure on 220V

On the AC distribution panel, multiple indicator LEDs show whether individual
AC branches are energized. Each LED used an inline series resistor dimensioned
for **110V** rather than **220V**.

When the vessel was connected to 220V–230V shore power, the voltage across the
series resistors roughly doubled, quadrupling power dissipation ($P = V^2 / R$)
and causing the resistors to overheat and smoke.

> [!WARNING] Also inspect the panel's **120V reverse-polarity indicator lamp**
> (wired between Neutral and Ground). On 230V shore power with reversed marina
> polarity, a 120V indicator bulb can burn out or leak enough current to Ground
> to trip a 30mA RCD/RCBO. Replace it with a 230V-rated equivalent or
> disconnect it during commissioning.

### Fix & Current Status

* **Replacement Part:** **Blue Sea Systems 220V LEDs** rated for 220V–230V AC
  branch indication.
* **Status:** The Blue Sea Systems 220V LEDs have been **purchased** and still
  need to be **installed** on the AC breaker panel.

---

## Plugs

### Current Setup (110V US-Wired Boat)

* Seagram uses rectangular US electrical wall boxes fitted with standard 125V
  Leviton outlets wired in parallel, including a GFCI receptacle with
  **Test/Reset** buttons.
* When downstream outlets are wired to the GFCI's `LOAD` terminals, they share
  its ground-fault protection; when wired in true parallel via the `LINE`
  terminals, they operate independently.

### Why It Does Not Work on 220V–230V

* **No 230V US Wall-Mounted GFCI Exists:** Standard Leviton GFCI outlets are
  strictly rated for 125V. Neither Leviton nor other US manufacturers produce a
  220V–240V wall-mounted GFCI receptacle.
* **Immediate Electronics Failure:** Feeding European 230V shore power into a
  125V GFCI immediately burns out its internal sensing electronics, triggering
  its safety lockout so the Test and Reset buttons become completely dead and
  will not latch.
* **Appliance Safety Hazard:** Keeping vertical-blade 125V outlets energized at
  230V creates a severe risk of someone plugging in a 110V-only appliance,
  resulting in equipment destruction or fire.

### Solutions (Keeping the Existing US Wall Box)

Both options reuse the existing rectangular US wall boxes without cutting the
interior woodwork, and both rely on the upstream **30mA RCBO** at the
shore-power inlet box for ground-fault protection:

| Feature | Option 1: US 250V Non-GFCI (Leviton Decora) | Option 2: French 2P+T (Legrand Arteor) |
| :--- | :--- | :--- |
| **Plug Standard** | NEMA 6-15R or NEMA 6-20R (horizontal blades) | French Type E (2P+T, 16A, 230V) |
| **Box & Plate Fit** | Fits existing US box and Decora faceplate directly | Fits existing US box (83.5 mm screw spacing) via Arteor frame |
| **110V Plug Prevention** | Horizontal blade slots block standard 125V vertical blades | Incompatible with US 125V plugs |
| **EU Appliance Use** | Requires travel adapters for European Schuko/Type E plugs | Direct native plug-in for European appliances |
| **Ground-Fault Protection** | Upstream 30mA RCBO | Upstream 30mA RCBO |

#### Option 1 — Drop-In US 250V Non-GFCI Receptacles

Replace the dead 125V GFCI and its parallel outlet with 250V-rated Leviton
Decora receptacles:

* **NEMA 6-15R:** Leviton `16662-W` (15A, 250V).
* **NEMA 6-20R:** Leviton `5842-W` (20A, 250V).

They mount directly into the existing rectangular US wall box and reuse the
existing Decora faceplate, physically reject 110V vertical-blade plugs, and
rely on the panel/inlet 30mA breaker for leakage protection.

#### Option 2 — French 2P+T Outlet in US Box (Legrand Arteor)

Keep the existing US wall box and install Legrand's US-box modular **Arteor**
assembly:

* **Support Frame:** Legrand Arteor `576040` (fits 83.5 mm US screw spacing).
* **230V Socket Module:** Legrand Arteor 2P+T 16A `572021`.
* **Cover Plate:** Legrand Arteor 2-module US/Italian plate `575230`.

---

## Breakers (Overcurrent and Current Leakage)

### Current US Approach Implemented on the Boat

* The boat has a US-style main AC panel equipped with double-pole main breakers
  (typically rated for 30A at 120V), single-pole branch breakers, a reverse
  polarity indicator light (wired between Neutral and Ground), and a galvanic
  isolator at the shore-power inlet.
* Ground-fault protection was previously handled locally at individual 120V
  GFCI wall outlets rather than at the shore-power inlet.

### Why It Does Not Work in Europe (230V Shore Power, No Transformer)

1. **No Outlet-Level GFCI on 230V:** European 230V marine installations require
   **30mA residual-current protection (RCD/RCBO)** at the breaker/panel level
   rather than inside wall outlets.
2. **Reversed Polarity Risk:** European marina pedestals and shore adapters
   frequently reverse Live and Neutral. Because single-pole US branch breakers
   only disconnect one conductor and only sense overloads on one pole, reversed
   polarity can leave the Neutral conductor energized at 230V without
   overcurrent protection unless upstream 2-pole protection is installed.
3. **Neutral-Ground Separation & Panel Checks:** With no isolation transformer,
   Neutral and Ground must **not** be bonded onboard (otherwise a 30mA breaker
   trips immediately), and the Neutrals for Shore 1 and Shore 2 must stay
   completely separate. Additionally, 120V reverse-polarity indicator bulbs can
   burn out or trip the 30mA breaker if shore polarity reverses at 230V.
4. **3-Meter Inlet Rule & Amperage Rating:** Both **ISO 13297** and **ABYC
   E-11** require 30mA earth-leakage protection within **3 meters (10 ft)** of
   the shore-power inlet. Furthermore, the two converted 16A inlets require
   **16A overcurrent protection** rather than the legacy 30A US main breakers.

### Compliance Options Evaluated

| Option | Standards / Topology | Representative Parts (per Inlet) | Enclosure Size |
| :--- | :--- | :--- | :--- |
| **Dual ABYC E-11 + ISO 13297 DIN-Rail** | Separate true 2P UL 489 + IEC 60947-2 MCB + 2P 30mA Type A RCD | MCB: ABB `SU202M-C16` or Schneider Multi9 `C60BP` 15A; RCD: ABB `F202 A-25/0.03` or Schneider Acti9 iID `A9R21225` | 12-module IP65 box |
| **Single-Unit True 2P RCBO (IEC 61009-1)** | Compact 2-module true 2P 16A 30mA Type A RCBO | ABB `DS202C M C16 A30` or Hager `ADA516D` | 6- or 8-module IP65 box |
| **Selected: SVB Marine Siemens 5SV1 Box** | 2× slim 1-module 16A 30mA Type A RCBOs switching L+N | Pre-installed Siemens `5SV1` + added Siemens `5SV1316-6KK16` inside SVB Art. `52910` | 15 × 10 × 10 cm IP65 box |

#### Alternative 1 — Dual ABYC E-11 (UL 489) + ISO 13297 DIN-Rail Option

Pair a true 2-pole UL 489 + IEC 60947-2 DIN-rail breaker (such as ABB
`SU202M-C16` or Schneider Multi9 `C60BP` 15A) with a separate 2P 30mA Type A
RCD (such as ABB `F202 A-25/0.03` or Schneider Acti9 iID `A9R21225`) for each
inlet inside a 12-module IP65 box.

#### Alternative 2 — Single-Unit True 2P IEC 61009-1 Option

Use compact 2-module true 2P 16A 30mA Type A RCBOs (such as Hager `ADA516D` or
ABB `DS202C M C16 A30`) inside a 6- or 8-module IP65 enclosure.

### Selected Solution: SVB Marine Siemens 5SV1 Setup

Install the **SVB Marine IP65 Waterproof Shore-Power Box (Art. `52910`)** right
next to the shore-power inlets and galvanic isolator (satisfying the 3-meter /
10 ft rule), expanded to protect both 16A shore lines:

* **Pre-installed Unit (Line 1):**
  * 1× **Siemens `5SV1` 16A 30mA RCBO** inside the 15 × 10 × 10 cm IP65 box.
  * Bi-directional `1/2L` and `2/1L` terminals, 1 module (18 mm) wide.
  * Switches both Live (L) and Neutral (N) simultaneously.
* **Added Components for Line 2:**
  * 1× matching slim **Siemens `5SV1316-6KK16`** RCBO (16A, 30mA, Type A, 1
    module / 18 mm wide).
  * 2× **IP68 cable glands (`PG16` / `M20`)** for the second shore-power inlet
    and outlet cables.
  * **2.5 mm² insulated wire ferrules** (*embouts de câblage*, per Page 3 of
    the Siemens manual and marine standards), torqued to **1.2–2.0 Nm**.
* **Earth (PE) Routing:** Keep the protective earth wires connected through the
  **galvanic isolator** outside the RCBO breakers.

```mermaid
flowchart LR
    subgraph Inlets["Shore Inlets (2x 16A 220V Marinco)"]
        S1["Shore Inlet 1\n(16A 220V - Done)"]
        S2["Shore Inlet 2\n(16A 220V - Pending)"]
    end

    subgraph Box["SVB Marine IP65 Box (Art. 52910)\n< 3 m from Inlets"]
        RCBO1["Line 1 RCBO\nSiemens 5SV1\n16A / 30mA Type A\n(Pre-installed)"]
        RCBO2["Line 2 RCBO\nSiemens 5SV1316-6KK16\n16A / 30mA Type A\n(Added + 2x IP68 glands)"]
    end

    GI["Galvanic Isolator\n(Outside RCBOs)"]

    subgraph Panel["Existing AC Panel (Separate Neutrals, No N-PE Bond)"]
        L1["AC Line 1 Bus\n(Blue Sea 220V LEDs)"]
        L2["AC Line 2 Bus\n(Blue Sea 220V LEDs)"]
        PE["Boat AC Earth Bus\n(PE)"]
    end

    S1 -->|"L1, N1 (2.5 mm2 + ferrules)"| RCBO1
    S2 -->|"L2, N2 (2.5 mm2 + ferrules)"| RCBO2
    RCBO1 -->|"Protected L1, N1"| L1
    RCBO2 -->|"Protected L2, N2"| L2

    S1 -.->|"PE"| GI
    S2 -.->|"PE"| GI
    GI -.->|"Isolated PE"| PE
```

### Installation & Commissioning Checklist

* [ ] Convert the second 30A US Marinco shore inlet to 16A 220V Marinco.
* [ ] Mount SVB Marine IP65 box (`52910`) within 3 m (10 ft) of the inlets and
  galvanic isolator.
* [ ] Install the second Siemens `5SV1316-6KK16` RCBO and two IP68
  (`PG16`/`M20`) cable glands in the IP65 box.
* [ ] Terminate all 2.5 mm² stranded conductors with insulated ferrules and
  torque RCBO terminals to **1.2–2.0 Nm**.
* [ ] Verify Protective Earth (PE) routes through the galvanic isolator outside
  both RCBOs.
* [ ] Confirm with a multimeter (power disconnected) that **Neutral and Earth
  are not bonded** onboard and that **Shore 1 Neutral and Shore 2 Neutral are
  completely isolated** from each other.
* [ ] Replace the burned 110V AC panel indicator LEDs with the purchased Blue
  Sea Systems 220V LEDs and address the 120V reverse-polarity indicator lamp.
* [ ] Replace all 125V Leviton wall outlets / dead GFCI receptacles with either
  250V Leviton NEMA 6-15R/6-20R outlets or Legrand Arteor French 2P+T outlets.
* [ ] Energize each line individually and press the **Test** button on both
  Siemens `5SV1` RCBOs to confirm immediate 30mA trip operation.
