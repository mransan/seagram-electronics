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
| **Breaker Panel LEDs** | 110V-dimensioned LEDs + series resistors | Blue Sea Systems 230V AC LEDs | **Purchased (to install)** |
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
> to trip a 30mA RCD/RCBO. Replace it with a 230V-rated reverse-polarity LED
> (e.g., Blue Sea `8166` Red, 0.25 mA draw) rather than leaving an unrated 120V
> bulb connected.

### Fix & Current Status

* **Replacement Part:** **Blue Sea Systems 230V AC LEDs** (11/64" / 4.37 mm
  push-in mount, ~0.25 mA draw):
  * `8134` — Green (230V AC)
  * `8166` — Red (230V AC)
  * `8167` — Amber (230V AC)
* **Part-Number Sanity Check:** Confirm the purchased LEDs are the **230V AC**
  models above, not `8169` (120V AC Amber) or `8171`/`8172` (12/24V DC).
* **Status:** The Blue Sea Systems 220V/230V LEDs have been **purchased** and
  still need to be **installed** on the AC breaker panel.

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
  220V–240V wall-mounted GFCI receptacle (240V GFCI protection in North America
  is always provided at the breaker/panel level).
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
| **EU Sourcing** | Not stocked in FR/EU (US import required) | `576040` + `572021` stocked in FR; `575230` plate is special-order |
| **Ground-Fault Protection** | Upstream 30mA RCBO | Upstream 30mA RCBO |

#### Option 1 — Drop-In US 250V Non-GFCI Receptacles

Replace the dead 125V GFCI and its parallel outlet with 250V-rated Leviton
Decora Plus duplex receptacles:

* **NEMA 6-15R:** Leviton `16662-W` (15A, 250V, White, Decora Plus).
* **NEMA 6-20R:** Leviton `16462-W` (20A, 250V, White, Decora Plus).

> [!CAUTION] Do **not** use Leviton `5842` / `5842-W`. That part is a
> non-Decora **dual-voltage 125V/250V combination** receptacle (one NEMA 5-20R
> 125V outlet paired with one NEMA 6-20R 250V outlet), which would still allow
> a 110V vertical-blade plug to be inserted into a 230V circuit.

They mount directly into the existing rectangular US wall box and reuse the
existing Decora faceplate, physically reject 110V vertical-blade plugs, and
rely on the panel/inlet 30mA breaker for leakage protection.

#### Option 2 — French 2P+T Outlet in US Box (Legrand Arteor)

Keep the existing US wall box and install Legrand's US-box modular **Arteor**
assembly:

* **Support Frame:** Legrand Arteor `576040` (fits 83.5 mm US/Italian screw
  spacing, 1–3 modules).
* **230V Socket Module:** Legrand Arteor 2P+T 16A `572021` (French Type E, 2
  modules, White, with shutters).
* **Cover Plate:** Legrand Arteor 2-module US/Italian square plate `575230`
  (EAN `3245065752304`, White, 127 × 92 mm).

> [!NOTE] **Box Depth & Cover-Plate Sourcing Check:** Legrand recommends a **48
> mm deep** US box (35 mm minimum) to clear the body and wiring of the 16A
> `572021` socket comfortably. Measure Seagram's existing wall box depth before
> ordering. Also note that `575230` is an international Arteor SKU not stocked
> on mainstream French retail websites and typically requires special ordering
> through a Legrand distributor (e.g., Rexel or Sonepar).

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
   overcurrent protection unless upstream true 2-pole protection (both poles
   protected) is installed or polarity is actively monitored and corrected.
3. **Neutral-Ground Separation & Panel Checks:** With no isolation transformer,
   Neutral and Ground must **not** be bonded onboard (otherwise a 30mA breaker
   trips immediately), and the Neutrals for Shore 1 and Shore 2 must stay
   completely separate. Additionally, 120V reverse-polarity indicator bulbs can
   burn out or trip the 30mA breaker if shore polarity reverses at 230V.
4. **3-Meter Inlet Rule & Amperage Rating:** Both **ISO 13297** and **ABYC
   E-11** require 30mA earth-leakage protection within **3 meters (10 ft)** of
   the shore-power inlet (unless an isolation transformer is fitted within that
   distance). Furthermore, the two converted 16A inlets require **16A
   overcurrent protection** rather than the legacy 30A US main breakers.

### Compliance Options Evaluated

| Option | Standards / Topology | Representative Parts (per Inlet) | Enclosure Size |
| :--- | :--- | :--- | :--- |
| **Dual ABYC E-11 + ISO 13297 DIN-Rail** | True 2P (2 protected poles) UL 489 + IEC 60947-2 MCB + 2P 30mA Type A RCD | MCB: ABB `SU202M-C16` (`2CDS272337R0164`) or Schneider Multi9 `C60BP` 15A (`M9F42215`); RCD: ABB `F202 A-25/0.03` (`2CSF202101R1250`) or Schneider Acti9 iID `A9R21225` | 12-module IP65 box |
| **Single-Unit True 2P RCBO (IEC 61009-1)** | Compact 2-module true 2P (2 protected poles) 16A 30mA Type A RCBO | ABB `DS202C M C16 A30` (`2CSR272140R1164`) | 6- or 8-module IP65 box |
| **Selected: SVB Marine Siemens 5SV1 Box** | 2× slim 1-module **1P+N** 16A 30mA Type A RCBOs switching L+N | Pre-installed Siemens `5SV1` + added Siemens `5SV1316-6KK16` (B16) or `5SV1316-7KK16` (C16) inside SVB Art. `52910` | Compact IP65 box |

#### Alternative 1 — Dual ABYC E-11 (UL 489) + ISO 13297 DIN-Rail Option

Pair a true 2-pole (2 protected poles) UL 489 + IEC 60947-2 DIN-rail breaker
with a separate 2P 30mA Type A RCD for each inlet inside a 12-module IP65 box:

* **MCB (True 2P, C-curve, UL 489 + IEC 60947-2):** ABB `SU202M-C16` (16A,
  `2CDS272337R0164`) or Schneider Multi9 `C60BP` 15A (`M9F42215`; UL 489
  `C60BP` steps from 15A to 20A with no 16A SKU).
* **RCD (2P, 25A, 30mA, Type A):** ABB `F202 A-25/0.03` (`2CSF202101R1250`) or
  Schneider Acti9 iID `A9R21225`.

#### Alternative 2 — Single-Unit True 2P IEC 61009-1 Option

Use compact 2-module **true 2P** (2 protected poles) 16A 30mA Type A RCBOs
inside a 6- or 8-module IP65 enclosure:

* **Verified True 2P RCBO:** ABB `DS202C M C16 A30` (`2CSR272140R1164`, 2
  protected poles, C-curve, 16A, 30mA Type A, 10 kA, 2 modules).
* *(Note on Hager `ADA516D`: Although 2 modules wide, Hager's datasheet lists
  `ADA516D` as **`1P+N`** with only 1 protected pole and B-curve — not true 2P
  overcurrent protection.)*

### Selected Solution: SVB Marine Siemens 5SV1 Setup

Install the **SVB Marine IP65 Waterproof Shore-Power Box (Art. `52910`)** right
next to the shore-power inlets and galvanic isolator (satisfying the 3-meter /
10 ft rule), expanded to protect both 16A shore lines:

* **Pre-installed Unit (Line 1):**
  * 1× **Siemens `5SV1` 16A 30mA RCBO** inside the IP65 box (stated ~15 × 10 ×
    10 cm; physically verify internal DIN-rail slot count, bottom gland
    clearance, and that the pre-installed RCBO is **Type A** and 1 module /
    17.6 mm wide).
  * Bi-directional top/bottom supply (`1/2`, `2/1`, and `N` terminals),
    switches both Live (L) and Neutral (N) simultaneously.
* **Added Components for Line 2:**
  * 1× matching slim **Siemens `5SV1316-6KK16`** RCBO (**1P+N**, 16A,
    **B-curve**, 30mA, Type A, 6 kA, 1 module / 17.6 mm wide) — or consider
    **Siemens `5SV1316-7KK16`** (**C-curve**, same 1-module footprint) if high
    inrush inductive loads (battery chargers, water heater, A/C) risk nuisance
    trips on B-curve.
  * 2× **IP68 cable glands (`PG16` / `M20`)** for the second shore-power inlet
    and outlet cables.
  * **2.5 mm² insulated wire ferrules** (*embouts de câblage*, per Siemens
    terminal spec for finely stranded wire, 0.75–10 mm²), torqued to **1.2–2.0
    Nm**.
* **Earth (PE) Routing:** Keep the protective earth wires connected through the
  **galvanic isolator** outside the RCBO breakers.

> [!CAUTION] **Important Limitation of `1P+N` RCBOs Under Reversed Polarity:**
> Per the Siemens datasheet, `5SV1316-6KK16` (and `5SV1316-7KK16`) is a
> **`1P+N`** RCBO (1 protected pole + switched neutral), **not** a true 2-pole
> overcurrent breaker. While it disconnects both L and N simultaneously and
> detects 30mA earth leakage on either conductor, only the `L` (`1/2`) pole has
> a thermal-magnetic overcurrent trip element. Under **ISO 13297**, when using
> `1P+N` protection on shore power where marina pedestals may reverse polarity,
> retain a **230V-rated reverse-polarity indicator** (or test pedestal polarity
> before energizing) and do not operate on reversed polarity. If full
> unpolarized overcurrent protection on both poles is required, step up to true
> 2P devices (Alternative 1 or Alternative 2 above).

```mermaid
flowchart LR
    subgraph Inlets["Shore Inlets (2x 16A 220V Marinco)"]
        S1["Shore Inlet 1\n(16A 220V - Done)"]
        S2["Shore Inlet 2\n(16A 220V - Pending)"]
    end

    subgraph Box["SVB Marine IP65 Box (Art. 52910)\n< 3 m from Inlets"]
        RCBO1["Line 1 RCBO\nSiemens 5SV1 (1P+N)\n16A / 30mA Type A\n(Pre-installed)"]
        RCBO2["Line 2 RCBO\nSiemens 5SV1316-6KK16 (B16)\nor 5SV1316-7KK16 (C16)\n16A / 30mA Type A, 1P+N"]
    end

    GI["Galvanic Isolator\n(Outside RCBOs)"]

    subgraph Panel["Existing AC Panel (Separate Neutrals, No N-PE Bond)"]
        L1["AC Line 1 Bus\n(Blue Sea 230V LEDs)"]
        L2["AC Line 2 Bus\n(Blue Sea 230V LEDs)"]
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

---

## French & European Sourcing

Product pages and stock availability below were verified via live HTTP checks
on **2026-12-17** across French and European distributors. Prices are
indicative and exclude shipping.

### Selected Conversion Components

| Component | Part / Reference | Supplier (Country) | Verified Availability & Price | Link |
| :--- | :--- | :--- | :--- | :--- |
| **Marinco 16A 230V Shore Inlet (Inox)** | `OSC-14.302.00` | Comptoir Nautique (FR) | **In stock** — €142.90 TTC (€119.08 HT) | [Comptoir Nautique](https://www.comptoirnautique.com/prises-et-lignes-de-quai/52124-marinco-prise-marinco-inox-16-a.html) |
| **Marinco 16A 230V Shore Inlet (variants)** | Marinco 16A range | AD Nautic (FR) | **In stock** — from €23.90 / €34.90+ TTC | [AD Nautic](https://www.ad-nautic.com/prises-de-bord-16a-marinco-conf-l43149-1.html) |
| **Blue Sea 230V AC LED — Red** *(spares)* | Blue Sea `8166` | AMZ eShop (EU) | **In stock** — €4.29 | [AMZ eShop (8166)](https://www.amz-eshop.com/en/indicator-light-led-230v-ac-230vled-red-8166.html) |
| **Blue Sea 230V AC LED — Green** *(spares)* | Blue Sea `8134` | AMZ eShop (EU) / ASAP Supplies (UK) | **In stock** — €4.29 (EU) / £5.14 (UK) | [AMZ eShop (8134)](https://www.amz-eshop.com/en/indicator-light-led-230v-ac-230vled-green-8134.html) / [ASAP](https://www.asap-supplies.com/products/blue-sea-green-led-indicator-lamp-230v-ac-8-28134) |
| **SVB IP65 Shore-Power Box** | SVB Art. `52910` | SVB Marine (DE/EU) | Catalog item valid; SVB blocks automated HTTP checks (403) — verify stock in browser | [SVB Marine (IT)](https://www.svb-marine.it/it/siemens-unita-di-alimentazione-da-banchina-30-ma.html) / [SVB24 (NL)](https://www.svb24.nl/nl/siemens-walaansluitingseenheid-30-ma.html) |
| **Siemens 1P+N 16A B-Curve 30mA Type A RCBO** | `5SV1316-6KK16` | Elektro-Wandelt (DE) / Elektrobode (NL) | **In stock** — €46.88 (DE) / €52.87 (NL) | [Elektro-Wandelt](https://www.elektro-wandelt.de/Siemens-5SV1316-6KK16-FI-LS-Schalter-6kA-TypA-30mA-B16.html) / [Elektrobode](https://www.elektrobode.nl/products/siemens-5sv1316-aardlekautomaat-2p-16a-0-03ma-b-5sv1316-6kk16-5sv13166kk16) |
| **Siemens 1P+N 16A C-Curve 30mA Type A RCBO** *(alt)* | `5SV1316-7KK16` | Elektro-Wandelt (DE) | **In stock** — €53.98 | [Elektro-Wandelt](https://www.elektro-wandelt.de/Siemens-5SV1316-7KK16-FI-LS-Schalter-6kA-TypA-30mA-C16.html) |
| **IP68 Cable Gland (`PG16`, 10–14 mm)** | GoTronic `PG16` | GoTronic (FR) | **In stock** — €1.60 TTC | [GoTronic](https://www.gotronic.fr/art-presse-etoupe-pg16-6375.htm) |
| **2.5 mm² Insulated Wire Ferrules (×30)** | GoTronic `EC250` | GoTronic (FR) | **In stock** — €1.45 TTC | [GoTronic](https://www.gotronic.fr/art-30-embouts-2-50mm-ec250-14998.htm) |

### Wall Plug Options

| Component | Part / Reference | Supplier (Country) | Verified Availability & Price | Link |
| :--- | :--- | :--- | :--- | :--- |
| **Legrand Arteor US Support Frame** *(Opt. 2)* | `576040` | Blanc Habitat (FR) / MaterielElectrique (FR) | **In stock** at Blanc Habitat (€3.40 TTC); BackOrder at MaterielElectrique (€2.80 TTC) | [Blanc Habitat](https://www.blanc-habitat.com/gamme-arteor/664429-product) / [MaterielElectrique](https://www.materielelectrique.com/catalogue/p/frame-3-modules-fixation-a-vis-2-x4-us-italie-n-f-b-674654) |
| **Legrand Arteor French 2P+T 16A Socket** *(Opt. 2)* | `572021` | Blanc Habitat (FR) / MaterielElectrique (FR) | **In stock** at Blanc Habitat (€8.22 TTC); BackOrder at MaterielElectrique (€8.20 TTC) | [Blanc Habitat](https://www.blanc-habitat.com/gamme-arteor/664216-product) / [MaterielElectrique](https://www.materielelectrique.com/catalogue/p/prise-de-courant-2p-t-10-16a-a-eclipses-arteor-carre-blanc-674442) |
| **Legrand Arteor 2-Mod US Cover Plate** *(Opt. 2)* | `575230` (EAN `3245065752304`) | B2B Wholesalers (Rexel / Sonepar FR) | **Not stocked** on public FR retail shops checked; special order required (~€2–€6 HT indicative) | Order via local Rexel / Sonepar counter |
| **Leviton Decora 250V NEMA 6-15R / 6-20R** *(Opt. 1)* | `16662-W` / `16462-W` | US Electrical Suppliers | **Not stocked** on mainstream FR/EU retail sites; requires US import | US import only |

### Alternative True 2-Pole Breaker Components

| Component | Part / Reference | Supplier (Country) | Verified Availability & Price | Link |
| :--- | :--- | :--- | :--- | :--- |
| **ABB 2P UL 489 16A C-Curve MCB** *(Alt. 1)* | `SU202M-C16` (`2CDS272337R0164`) | Blanc Habitat (FR) | **In stock** — €108.06 TTC (€90.05 HT) | [Blanc Habitat](https://www.blanc-habitat.com/abb/546494-disj-ul-489-su202m-c16-2cds272337r0164-abb-a993110) |
| **Schneider Multi9 2P UL 489 15A C-Curve MCB** *(Alt. 1)* | `C60BP` 15A (`M9F42215`) | Blanc Habitat (FR) | **In stock** — €187.17 TTC (€155.98 HT) | [Blanc Habitat](https://www.blanc-habitat.com/schneider/434655-multi9-c60-disjoncteur-2p-courbe-c-15a-10ka-480y-277v-ul489-schneider-m9f42215) |
| **ABB 2P 25A 30mA Type A RCD** *(Alt. 1)* | `F202 A-25/0.03` (`2CSF202101R1250`) | Elektro-Wandelt (DE) / Blanc Habitat (FR) | **In stock** — €32.48 (DE) / €98.58 TTC (FR) | [Elektro-Wandelt](https://www.elektro-wandelt.de/ABB-2CSF202101R1250-FI-Schutzschalter-2P-Typ-A-25A-30mA.html) / [Blanc Habitat](https://www.blanc-habitat.com/abb/254673-inter-dif-f202-2p-25a-30ma-type-a-2csf202101r1250-abb-440141) |
| **Schneider Acti9 iID 2P 25A 30mA Type A RCD** *(Alt. 1)* | `A9R21225` | Achat-Electrique (FR) | **Out of stock** (`Rupture`, €50.58 TTC) — check Rexel / Sonepar / RS France | [Achat-Electrique](https://www.achat-electrique.com/fr/10467-interrupteur-differentiel-bipolaire-2p-25a-30ma-type-a-acti9-iid-a9r21225.html) |
| **ABB True 2P 16A C-Curve 30mA Type A RCBO** *(Alt. 2)* | `DS202C M C16 A30` (`2CSR272140R1164`) | Blanc Habitat (FR) | **In stock** — €395.25 TTC (€329.38 HT) | [Blanc Habitat](https://www.blanc-habitat.com/abb/254572-disj-diff-ds202cm-2p-10ka-c-16a-30ma-type-a-2csr272140r1164-abb-472453) |

---

## Installation & Commissioning Checklist

* [ ] Convert the second 30A US Marinco shore inlet to 16A 220V Marinco.
* [ ] Physically inspect SVB Marine IP65 box (`52910`) to confirm the
  pre-installed Siemens RCBO is Type A, 1 module wide, and that the DIN rail
  and enclosure wall fit a second 1-module RCBO plus two `PG16`/`M20` glands.
* [ ] Mount SVB Marine IP65 box (`52910`) within 3 m (10 ft) of the inlets and
  galvanic isolator.
* [ ] Install the second Siemens `5SV1316-6KK16` (B16) or `5SV1316-7KK16` (C16)
  RCBO and two IP68 (`PG16`/`M20`) cable glands in the IP65 box.
* [ ] Terminate all 2.5 mm² stranded conductors with insulated ferrules and
  torque RCBO terminals to **1.2–2.0 Nm**.
* [ ] Verify Protective Earth (PE) routes through the galvanic isolator outside
  both RCBOs.
* [ ] Confirm with a multimeter (power disconnected) that **Neutral and Earth
  are not bonded** onboard and that **Shore 1 Neutral and Shore 2 Neutral are
  completely isolated** from each other.
* [ ] Verify purchased Blue Sea Systems LEDs are the 230V AC models (`8134` /
  `8166` / `8167`), install them on the AC panel, and replace the 120V
  reverse-polarity lamp with a 230V-rated equivalent.
* [ ] Measure existing US wall box depth (48 mm recommended for Legrand Arteor
  `572021`) and replace all 125V Leviton outlets / dead GFCIs with either 250V
  Leviton NEMA 6-15R (`16662-W`) / 6-20R (`16462-W`) or Legrand Arteor French
  2P+T outlets.
* [ ] Energize each line individually (after verifying shore polarity) and
  press the **Test** button on both Siemens `5SV1` RCBOs to confirm immediate
  30mA trip operation.
