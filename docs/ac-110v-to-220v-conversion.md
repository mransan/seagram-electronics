# AC Shore-Power Conversion: 110V US to 220V European

This document describes the [AC](#ac-and-dc) shore-power conversion on
**Seagram** (a **2006 Sabre 386**, originally built to the 2006 [ABYC
E-11](#abyc-e-11) standard) from US **110V–120V / 60 Hz** architecture (dual
30A inlets) to European **220V–230V / 50 Hz** shore power (dual 16A inlets)
**without an isolation transformer**.

Design philosophy:

* **Long-Term European Cruising:** Seagram is expected to remain long-term in
  Europe, which is why **220V–230V** is adopted as the primary [AC](#ac-and-dc)
  voltage rather than installing a heavy, costly isolation transformer.
* **Easy Reversibility to US 110V:** Because there is still a chance the vessel
  may return to the US, the conversion is intentionally designed so reverting
  to 110V remains straightforward (reusing the original US wall boxes with zero
  woodwork, preserving existing 30A-capable feeder wiring, selecting
  dual-voltage 100–240V USB-C modules, and verifying 110V/60 Hz operation).

All technical acronyms and abbreviations used below are defined in the
[Acronyms & Glossary](#acronyms--glossary) section at the end of this document.

## Table of Contents

* [Conversion Status Overview](#conversion-status-overview)
* [Shore Connection](#shore-connection)
* [Breaker Panel LEDs](#breaker-panel-leds)
  * [Root Cause of Failure on 220V](#root-cause-of-failure-on-220v)
  * [Fix & Current Status](#fix--current-status)
* [Plugs](#plugs)
  * [Current Setup (110V US-Wired Boat)](#current-setup-110v-us-wired-boat)
  * [Why It Does Not Work on 220V–230V](#why-it-does-not-work-on-220v230v)
  * [Selected Solution: BTicino Livinglight Anthracite
    (Purchased)](#selected-solution-bticino-livinglight-anthracite-purchased)
  * [Wet-Location Outlets (Head & Galley) — Removal & Blank
    Covers](#wet-location-outlets-head--galley--removal--blank-covers)
  * [Other Wall-Plug Options Evaluated](#other-wall-plug-options-evaluated)
* [Breakers (Overcurrent & Leakage)](#breakers-overcurrent-and-current-leakage)
  * [Current US Approach](#current-us-approach-implemented-on-the-boat)
  * [Why It Does Not Work in
    Europe](#why-it-does-not-work-in-europe-230v-shore-power-no-transformer)
  * [Active Options Under Evaluation](#active-options-under-evaluation)
    * [Alternative 2 — True 2P RCBOs (ABB /
      Siemens)](#alternative-2--single-unit-true-2p-iec-61009-1-option)
    * [Alternative 3 — SVB + Siemens
      5SV1](#alternative-3--svb-marine-siemens-5sv1-setup)
  * [110V / 60 Hz & Honda Generator
    Operation](#110v--60-hz-operation--emergency-portable-generator-honda)
* [French & European Sourcing](#french--european-sourcing)
  * [Active Conversion Components](#active-conversion-components)
* [Installation & Commissioning
  Checklist](#installation--commissioning-checklist)
* [Annex: Deprioritized & Alternative
  Options](#annex-deprioritized--alternative-options)
  * [Alternative Wall-Plug Options](#annex-alternative-wall-plug-options)
    * [French Flush Box Options (Options 1 &
      2)](#annex-french-flush-box-options-options-1--2)
    * [Leviton 250V Drop-In Receptacles (Option
      4)](#annex-leviton-250v-drop-in-receptacles-option-4)
    * [Legrand Arteor in US Box (Option
      5)](#annex-legrand-arteor-in-us-box-option-5)
  * [Alternative 1 — Dual ABYC E-11 (UL 489) + ISO
    13297](#annex-alternative-1--dual-ul-489-mcb--2p-rcd)
* [Acronyms & Glossary](#acronyms--glossary)

---

## Conversion Status Overview

| Subsystem | Original US Setup (110V–120V) | Target EU Setup (220V–230V) | Status |
| :--- | :--- | :--- | :--- |
| **Shore Connection (Line 1)** | 1× 30A Marinco inlet | 1× 16A 220V Marinco inlet | **Done** |
| **Shore Connection (Line 2)** | 1× 30A Marinco inlet | 1× 16A 220V Marinco inlet | **Pending** |
| **Breaker Panel [LEDs](#led)** | 110V-dimensioned [LEDs](#led) + series resistors | Blue Sea Systems 230V [AC](#ac-and-dc) [LEDs](#led) | **Purchased (to install)** |
| **Wall Plugs** | 125V Leviton [GFCI](#gfci) + daisy-chained outlets in `Carlon B114R-UPC` boxes | BTicino Livinglight Anthracite (`L4140`) in existing `B114R-UPC` boxes + 3D-printed `Prusament PETG V0` blank plates (head/galley) | **Purchased (to install)** |
| **Overcurrent & Leakage Breakers** | 30A panel main breakers + inlet inline fuse + outlet 120V [GFCIs](#gfci) | Evaluating **Alt. 2** (true [2P](#1pn-and-2p) [RCBOs](#rcbo) in `F107N4D`) vs. **Alt. 3** (SVB `52910` + 2× Siemens `5SV1`) | **Evaluating (Alt. 2 vs. Alt. 3)** |

---

## Shore Connection

The original US shore-power setup on Seagram used **two 30A Marinco shore
plugs** (Line 1 and Line 2).

For European 220V–230V operation, the inlets are being re-wired to **two 16A
220V Marinco shore plugs**:

* **Line 1:** Already converted from 30A 120V to a 16A 220V Marinco inlet.
* **Line 2:** Still to be converted from the original 30A 120V Marinco inlet to
  a matching 16A 220V Marinco inlet.

Key wiring constraints across both shore inlets (already implemented as part of
Seagram's original 2006 [ABYC](#abyc-e-11)-compliant Sabre 386 wiring — must be
**preserved** through the new [RCBO](#rcbo) box):

* **Independent Neutrals:** The Neutral ([N](#l-n-and-pe)) conductors for Shore
  Line 1 and Shore Line 2 are already completely separate from the inlets
  through the [AC](#ac-and-dc) panel (per 2006 [ABYC E-11](#abyc-e-11)) and
  must remain strictly isolated through the new breakers.
* **No Onboard Neutral-Ground Bond:** Already unbonded onboard per 2006
  [ABYC](#abyc-e-11). Because there is no isolation transformer, Neutral and
  Protective Earth ([PE](#l-n-and-pe) / Ground) must remain unbonded onboard;
  any [N](#l-n-and-pe)-[PE](#l-n-and-pe) bond will immediately trip the
  upstream 30mA residual current breakers.
* **Galvanic Isolator:** The Protective Earth ([PE](#l-n-and-pe)) wires from
  the inlets remain connected through the existing galvanic isolator outside
  the [RCBO](#rcbo) breakers.

---

## Breaker Panel LEDs

### Root Cause of Failure on 220V

On the [AC](#ac-and-dc) distribution panel, multiple indicator [LEDs](#led)
show whether individual [AC](#ac-and-dc) branches are energized. Each
[LED](#led) used an inline series resistor dimensioned for **110V** rather than
**220V**.

When the vessel was connected to 220V–230V shore power, the voltage across the
series resistors roughly doubled, quadrupling power dissipation ($P = V^2 / R$)
and causing the resistors to overheat and smoke.

> [!WARNING] Also inspect the panel's **120V reverse-polarity indicator lamp**
> (wired between Neutral and Ground). On 230V shore power with reversed marina
> polarity, a 120V indicator bulb can burn out or leak enough current to Ground
> to trip a 30mA [RCD](#rcd)/[RCBO](#rcbo). Replace it with a 230V-rated
> reverse-polarity [LED](#led) (e.g., Blue Sea `8166` Red, 0.25 mA draw) rather
> than leaving an unrated 120V bulb connected.

### Fix & Current Status

* **Replacement Part:** **Blue Sea Systems 230V [AC](#ac-and-dc) [LEDs](#led)**
  (11/64" / 4.37 mm push-in mount, ~0.25 mA draw):
  * `8134` — Green (230V [AC](#ac-and-dc))
  * `8166` — Red (230V [AC](#ac-and-dc))
  * `8167` — Amber (230V [AC](#ac-and-dc))
* **Part-Number Sanity Check:** Confirm the purchased [LEDs](#led) are the
  **230V [AC](#ac-and-dc)** models above, not `8169` (120V [AC](#ac-and-dc)
  Amber) or `8171`/`8172` (12/24V [DC](#ac-and-dc)).
* **Status:** The Blue Sea Systems 220V/230V [LEDs](#led) have been
  **purchased** and still need to be **installed** on the [AC](#ac-and-dc)
  breaker panel.

---

## Plugs

### Current Setup (110V US-Wired Boat)

* Seagram uses **Carlon `B114R-UPC`** rectangular US single-gang old-work blue
  PVC electrical wall boxes (`14 cu. in.`, `57 × 92 mm` cutout, `83.34 mm`
  screw spacing, measured **`69.5 mm` depth in the center** tapering to **`40
  mm` at the corners** due to diagonal internal tabs) fitted with standard 125V
  Leviton outlets.
* There are **3 15A [AC](#ac-and-dc) branch breakers** dedicated to wall
  outlets:
  * **Starboard side:** Connects directly to a 125V [GFCI](#gfci) receptacle
    (with **Test/Reset** buttons), which daisy-chains to **2 downstream
    outlets**.
  * **Port side:** Connects directly to a 125V [GFCI](#gfci) receptacle, which
    daisy-chains to **2 downstream outlets**.
  * **Microwave:** Connects to a single regular (non-[GFCI](#gfci)) 125V
    outlet.
* On both the Starboard and Port branches, the 2 downstream outlets are
  currently wired under each [GFCI](#gfci)'s **`LOAD` terminals**, sharing its
  ground-fault protection.

### Why It Does Not Work on 220V–230V

* **No 230V US Wall-Mounted [GFCI](#gfci) Exists:** Standard Leviton
  [GFCI](#gfci) outlets are strictly rated for 125V. Neither Leviton nor other
  US manufacturers produce a 220V–240V wall-mounted [GFCI](#gfci) receptacle
  (240V [GFCI](#gfci) protection in North America is always provided at the
  breaker/panel level).
* **[GFCI](#gfci) Failure & Hidden Overheating Hazard:** Feeding European 230V
  shore power into a 125V [GFCI](#gfci) causes one of two failure modes
  depending on its internal design:
  * **Immediate lockout (newer units):** Tight ~130–150V surge absorbers and
    self-test lockout circuits burn out immediately, leaving the Test and Reset
    buttons completely dead.
  * **Silent continuous overheating (older / different-generation units):**
    Some 125V [GFCIs](#gfci) still latch and even trip when `TEST` is pressed
    on 230V, because their internal sensing chip stays powered via a series
    dropping resistor + Zener clamp. However, that dropping resistor then
    dissipates **~4×–4.7×** its rated power **continuously** whenever the
    `LINE` side is live (even with nothing plugged in or when tripped),
    creating a fire hazard inside an enclosed wooden bulkhead box. Keep branch
    breakers OFF until every 125V [GFCI](#gfci) is replaced.
* **Appliance Safety & 250V Rating Hazard:** Keeping vertical-blade 125V
  outlets energized at 230V risks someone plugging in a 110V-only appliance
  (equipment destruction or fire). Passive 125V outlets are also only qualified
  for 125V arc interruption when unplugged under load and 125V long-term
  surface tracking in humid marine air.

### Selected Solution: BTicino Livinglight Anthracite (Purchased)

The selected and **purchased** solution keeps Seagram's existing `Carlon
B114R-UPC` blue boxes with **zero woodwork**, relying on the upstream **30mA
[RCBO](#rcbo)** at the shore-power inlet box for ground-fault protection.
Italian **503** boxes share the exact **83.5 mm** mounting-screw spacing of US
single-gang blue boxes, and **BTicino Livinglight** (owned by Legrand) is
widely stocked across Europe. The **Anthracite** (matte dark charcoal/black,
`L`-prefix modules + `LNA4803AR` cover plate) finish replaces each 2-outlet US
duplex receptacle with **one** European 16A 250V socket — and/or **dual-voltage
100–240V USB Type-C charging**.

**Mechanical Fit Against Seagram's Carlon `B114R-UPC` Blue Box (Measured On
Board):**

| Dimension | Carlon `B114R-UPC` (14 cu. in.) | BTicino Livinglight Anthracite (`LN4703` + `L4140` / `L4192C`) | Fit Verdict |
| :--- | :--- | :--- | :--- |
| **Screw spacing** | **83.34 mm** (3.281", 6-32 screws) | **83.5 mm** (Italian 503 standard) | **Exact bolt-on** (0.16 mm delta; reuse 6-32 screws) |
| **Narrow cavity width** | ~51–52 mm internal (57.2 mm OD) | **44 mm** module body | **Fits cleanly** (~3.5–4 mm clearance per side) |
| **Length between bosses** | ~70–74 mm internal (92 mm cutout) | **66 mm** (3 × 22 mm modules) | **Fits cleanly** |
| **Box depth (center / corners)** | **69.5 mm center**, **40 mm corners** *(diagonal tabs)* | **30.5 mm** (`L4140`) / **30.0 mm** (`L4192C`) recessed | **Fits:** clears 40 mm corners by **~9.5–10 mm**; **avoid** flat `L4140/16F` (needs 40.5–50 mm) |
| **Cover plate size** | 114.3 × 69.8 mm (US Decora) | **120 × 86 mm** (`LNA4803AR`) | **Fully hides** cutout & old Decora outline (+6 mm tall, +16 mm wide) |

**Socket Choice — Elected BTicino `L4140` ([Schuko Type F](#schuko-type-f)):**

Livinglight Anthracite sockets occupy **2 modules (44 × 44 mm)**, sit **30.5
mm** deep behind the wall surface (clearing the `B114R-UPC`'s 40 mm corner tabs
by ~9.5 mm), are strictly rated **16A / 250V AC**, and feature **screw
terminals** rated for flexible/stranded wire up to **2.5 mm²** *(avoid push-in
automatic-terminal `AF` / `A` variants with stranded marine cable)*:

* **BTicino `L4140` ([Schuko Type F](#schuko-type-f) + Italian 10A, 16A 250V) —
  Elected & Purchased:** Clean round-hole faceplate that accepts 100% of modern
  French/EU grounded [CEE 7/7](#cee-77) hybrid plugs, 2-pin Europlugs, and
  Italian 10A plugs.
* **BTicino `L4140/16` (Universal [Schuko Type F](#schuko-type-f) + Italian
  10/16A, 16A 250V) — Optional Alternative:** Adds oversized slotted holes for
  legacy 16A 3-in-line Italian plugs at a slightly lower unit price. *(Avoid
  the flush-retracting flat **`L4140/16F`** variant: it requires 40.5–50 mm box
  depth, which conflicts with the `B114R-UPC`'s 40 mm diagonal corner tabs.)*
* **BTicino `L4142` (French [2P+T](#2pt) Type E earth-pin, 16A 250V, screw
  terminals):** Only required if using vintage pre-1990s French-only plugs
  without side earth clips; less commonly stocked online.

**Optional Dual-Voltage USB Type-C Modules (110V & 230V Compatible!):**

All modern BTicino Livinglight Anthracite USB Type-C chargers accept **100–240V
[AC](#ac-and-dc) at 50/60 Hz** (confirmed per official BTicino datasheets), so
they work seamlessly on **both European 230V/50 Hz shore power and US
110V–120V/60 Hz** (including the portable Honda generator). They use **screw
terminals** (up to 2.5 mm²), have ~30 mm recessed depth (40 mm min box depth),
and draw < 0.05 W in standby:

* **BTicino `L4192C` (1 module, 20W [USB-PD](#usb-pd) — Recommended):** Single
  Type-C port with fast Power Delivery (5V/3A, 9V/2.2A, 12V/1.6A, **100–240V
  50/60 Hz**). Because it takes only **1 module**, it can either sit **next to
  the 2-module `L4140` outlet** in the 3rd slot (replacing the `L4950` blank)
  **or** replace the AC plug altogether (e.g., 1–3× `L4192C` + `L4950` blanks
  in berth or nav-station boxes).
* **Other Catalog USB-C Variants (100–240V / 110–230V, 50/60 Hz):**
  * `L4191CC` (1 module): Dual USB-C, 5V / 15W total (no [USB-PD](#usb-pd)).
  * `L4286C2` (2 modules): Dual USB-C, 5V / 15W total (no [USB-PD](#usb-pd)).

**Complete Anthracite Kit (Single Cart on Elettronew — Verified 2026-12-18):**

* *1× EU Outlet + Blank:* `LN4703` + `LNA4803AR` + `L4140` + `L4950` = **€29.11
  [TTC](#ht-and-ttc)**.
* *1× EU Outlet + 1× 20W [USB-PD](#usb-pd) (no blank):* `LN4703` + `LNA4803AR`
  + `L4140` + `L4192C` = **€48.16 [TTC](#ht-and-ttc)**.
* *USB-C-Only Box (alternative to a wall plug, 2× 20W [USB-PD](#usb-pd) +
  Blank):* `LN4703` + `LNA4803AR` + 2× `L4192C` + `L4950` = **€50.21
  [TTC](#ht-and-ttc)**.

| Part | BTicino Ref | Role | Verified Stock & Price | Link |
| :--- | :--- | :--- | :--- | :--- |
| **Support Frame (83.5 mm)** *(purchased)* | `LN4703` | 3-module frame for 503 / US box | **In stock** — €1.86 [TTC](#ht-and-ttc) | [Elettronew](https://www.elettronew.com/fr/bticino-light-tech/bticino-livinglight-support-3-modules-ln4703-213.html) |
| **Cover Plate (Anthracite)** *(purchased)* | `LNA4803AR` | 3-module square plate (120 × 86 mm) | **In stock** — €5.36 [TTC](#ht-and-ttc) | [Elettronew](https://www.elettronew.com/fr/bticino-livinglight/bticino-plaque-livinglight-3-modules-carres-lna4803ar-3474.html) |
| **230V Socket (2 mod, Anthracite)** *(elected & purchased)* | `L4140` | [Schuko](#schuko-type-f) + IT 10A, 16A 250V, **screw terminals** (30.5 mm recessed) | **In stock** — €20.26 [TTC](#ht-and-ttc) | [Elettronew](https://www.elettronew.com/fr/bticino-living-international/bticino-livinglight-prise-schuko-2t-l4140-1319.html) |
| **230V Socket (2 mod, alt)** | `L4140/16` | Universal [Schuko](#schuko-type-f) + IT 10/16A, 16A 250V, **screw terminals** | **In stock** — €19.68 [TTC](#ht-and-ttc) | [Elettronew](https://www.elettronew.com/fr/bticino-living-international/bticino-living-light-prise-schuko-l4140-16-184.html) |
| **20W USB-C [PD](#usb-pd) Charger (1 mod, optional)** | `L4192C` | **100–240V 50/60 Hz**, 20W Type-C, **screw terminals** (30.0 mm recessed) | **In stock** — €20.68 [TTC](#ht-and-ttc) | [Elettronew](https://www.elettronew.com/fr/modules-antharacite-bticino-living-light/chargeur-usb-bticino-livinglight-type-c1-module-anthracite-l4192c-37122.html) |
| **Blank Filler (1 mod, Anthracite)** *(purchased)* | `L4950` | Fills unused 1-module slot(s) | **In stock** — €1.63 [TTC](#ht-and-ttc) | [Elettronew](https://www.elettronew.com/en/bticino-living-international/bticino-livinglight-falso-module-l4950-177.html) |

* **Centered 2-Module Alternative (best corner-tab clearance, no blank):**
  BTicino `LN4719` (centered 2-module 83.5 mm frame) + `LNA4819AR` (Anthracite
  cover plate with a single centered 2-module window) centers the `44 × 44 mm`
  socket squarely over the `B114R-UPC`'s **69.5 mm deep center cavity** away
  from the 40 mm corner tabs *(symmetrical look, though less commonly stocked
  than `LN4703` + `LNA4803AR` + `L4950`)*.
* **Tight Cabinetry / Trim Clearance — 3D-Printed Narrow Cover Plate:** While
  the factory `LNA4803AR` plate is **`120 × 86 mm`**, the underlying `LN4703`
  support frame is only **`106 × 71 mm`** (close to a US Decora plate at `114.3
  × 69.8 mm`). Where adjacent teak molding blocks the 120 × 86 mm plate, it is
  straightforward to 3D-print a custom snap-on trim plate (flat plate with a
  `66 × 44 mm` window and 4 perimeter clip tabs matching `LN4703`, or simply
  trimming/sanding 2–4 mm off a factory `LNA4803AR`) down to **`~108–110 ×
  73–75 mm`**, saving ~10–12 mm on each axis.
  * **Filament Safety Requirement (Never Use PLA):** Because this sits around
    live 230V wiring inside a warm boat cabin, **do not use PLA** (softens at
    ~55–60 °C and is flammable). Print exclusively in a **UL 94 V-0
    flame-retardant filament**. The printed cover acts purely as cosmetic trim
    over the CE-certified `LN4703` frame and `L4140` socket body (which carry
    all electrical insulation and plug-insertion forces).
  * **Selected Filament:** [Prusament PETG V0 Jet Black (1 kg, UL 94 V-0)](
    https://www.prusa3d.com/product/prusament-petg-v0-jet-black-1kg-nfc/)

> [!TIP] **Pre-Order & Marine Wiring Checks for `B114R-UPC` (14 cu. in.):** 1.
> **Test-fit one box first:** Test-fit one kit (`LN4703` + `LNA4803AR` +
> `L4140` + `L4192C` / `L4950`) in the tightest daisy-chained `B114R-UPC` box.
> While `L4140` + `L4950` leaves one end wide open for wire bends (and a
> centered standalone `L4192C` + 2× `L4950` sits dead center over the 69.5 mm
> cavity), packing **both** `L4140` + `L4192C` into a `14 cu. in.`
> daisy-chained box will be snug — tuck wire bends and Wago splices into the
> **69.5 mm center pocket** and confirm the `120 × 86 mm` plate clears adjacent
> teak trim. 2. **Stranded wire gauge (`2.5 mm²` screw-terminal limit):**
> Seagram's 14 [AWG](#awg) (2.08 mm²) tinned marine wire fits directly using
> insulated ferrules (`L4192C` accepts `1× 2.5 mm²` per terminal). Where a
> branch uses **12 [AWG](#awg) (3.31 mm²)** or daisy-chained parallel
> pass-through wires, splice inside the 69.5 mm center cavity with **WAGO
> `221-413`** lever connectors and run short 2.5 mm² ferruled pigtails.

### Wet-Location Outlets (Head & Galley) — Removal & Blank Covers

Per **[ABYC E-11](#abyc-e-11) (`E-11.13.3.5`)**, [AC](#ac-and-dc) receptacles
installed in a **head, galley, machinery space, or weather deck** require
localized **5 mA Type A [GFCI](#gfci)** personnel protection in addition to
whole-boat 30mA [ELCI](#elci)/[RCBO](#rcbo) protection. Because 230V wall
outlets do not include built-in 5 mA [GFCI](#gfci) protection, Seagram's **head
and galley outlets will be decommissioned and removed**:

* **Reference:** [Blue Sea Systems — Understanding ELCIs and GFCIs](
  https://www.bluesea.com/support/articles/AC_Circuits/1381/AC_Ground_Faults_the_Boater_and_ABYC-Understanding_Equipment_Leakage_Circuit_Interrupters_%5BELCIs%5D_and_Ground_Fault_Circuit_Interrupters_%5BGFCIs%5D_to_make_your_boat_safer)

* **Daisy-Chain Pass-Through Wiring:** Remove each 125V receptacle and join its
  incoming and outgoing `L`, `N`, and `PE` conductors inside the existing
  `Carlon B114R-UPC` box using **WAGO `221-412`** (2-port) or **`221-413`**
  (3-port) lever connectors. Keep each junction box **accessible** behind a
  removable screw-on blank cover plate (never permanently glue or glass over a
  live splice).
* **3D-Printed Blank Cover Plates (No Frame Needed):** Instead of buying
  BTicino support frames and blank modules, 3D-print two solid flat blank
  plates that bolt directly onto the existing `Carlon B114R-UPC` 6-32 mounting
  screws:
  * **Dimensions:** **`114.3 × 69.8 mm`** (matching the original US Decora
    plate footprint; adjust slightly if needed to hide old paint lines), ~3–4
    mm thick, with two centered clearance/countersunk holes spaced at **`83.34
    mm`** (`3.281"`).
  * **Material Safety (Never Use PLA):** Print strictly in **UL 94 V-0
    flame-retardant filament** (self-extinguishing and heat-resistant > 80 °C;
    **never PLA**, which softens in a warm cabin and is flammable). Optionally
    add a thin closed-cell silicone/neoprene perimeter gasket for extra
    moisture sealing in the head and galley.
  * **Selected Filament:** [Prusament PETG V0 Jet Black (1 kg, UL 94 V-0)](
    https://www.prusa3d.com/product/prusament-petg-v0-jet-black-1kg-nfc/)
    *(note: Prusament PETG V0 is offered in **Jet Black** and **Natural**, not
    pure White — print both plates in Jet Black, or use Natural for a lighter
    head plate).*

### Other Wall-Plug Options Evaluated

Other wall-plug approaches evaluated before selecting BTicino Livinglight are
documented in the [Annex: Alternative Wall-Plug
Options](#annex-alternative-wall-plug-options):

* **[Options 1 & 2 — French Flush Boxes (Vertical 2-Gang or Trim Bezel +
  1-Gang)](#annex-french-flush-box-options-options-1--2):** Off-the-shelf
  French sockets, but require enlarging the `57 × 92 mm` bulkhead cutout (and a
  backing bezel for 1-gang).
* **[Option 4 — Leviton 250V Drop-In Receptacles (`16662-W` /
  `16462-W`)](#annex-leviton-250v-drop-in-receptacles-option-4):** Shallowest
  drop-in (`~21.4 mm`), but requires US import and plug adapters for EU
  appliances.
* **[Option 5 — Legrand Arteor in US
  Box](#annex-legrand-arteor-in-us-box-option-5):** Bolts into the US box, but
  its `575230` cover plate is not stocked at public French retail stores.

---

## Breakers (Overcurrent and Current Leakage)

### Current US Approach Implemented on the Boat

* **Seagram (2006 Sabre 386)** has a US-style main [AC](#ac-and-dc) panel
  equipped with double-pole main breakers (typically rated for 30A at 120V),
  single-pole branch breakers, a reverse polarity indicator light (wired
  between Neutral and Ground), an **inline fuse right after the shore-power
  inlet**, and a galvanic isolator at the shore-power inlet.
* Because Seagram was built in **2006 (pre-2009 [ABYC E-11](#abyc-e-11)
  update)**, this original US architecture — pairing the inline inlet fuse
  (10-foot / 3 m feeder overcurrent rule `E-11.10.2.8.3`), the reverse-polarity
  indicator light, and local 120V [GFCI](#gfci) wall outlets — **met [ABYC
  E-11](#abyc-e-11) when built, but no longer meets modern post-2009 [ABYC
  E-11](#abyc-e-11)**, which added mandatory 30mA [ELCI](#elci) protection at
  the shore-power entry (`E-11.11.1`).

### Why It Does Not Work in Europe (230V Shore Power, No Transformer)

1. **No Outlet-Level [GFCI](#gfci) on 230V:** European 230V marine
   installations require **30mA residual-current protection
   ([RCD](#rcd)/[RCBO](#rcbo))** at the breaker/panel level rather than inside
   wall outlets.
2. **Reversed Polarity Risk:** European marina pedestals and shore adapters
   frequently reverse Live ([L](#l-n-and-pe)) and Neutral ([N](#l-n-and-pe)).
   Because single-pole US branch breakers only disconnect one conductor and
   only sense overloads on one pole, reversed polarity can leave the Neutral
   conductor energized at 230V without overcurrent protection unless upstream
   true [2P](#1pn-and-2p) protection (both poles protected) is installed or
   polarity is actively monitored and corrected.
3. **Neutral-Ground Separation & Panel Checks:** With no isolation transformer,
   Neutral and Ground must **not** be bonded onboard (otherwise a 30mA breaker
   trips immediately), and the Neutrals for Shore 1 and Shore 2 must stay
   completely separate. Additionally, 120V reverse-polarity indicator bulbs can
   burn out or trip the 30mA breaker if shore polarity reverses at 230V.
4. **3-Meter Inlet Rule & Legacy Inline Fuse:** Both **[ISO
   13297](#iso-13297)** and modern **[ABYC E-11](#abyc-e-11)** (`E-11.11.1`)
   require **30mA earth-leakage protection** ([RCD](#rcd)/[RCBO](#rcbo) or
   [ELCI](#elci)) within **3 meters (10 ft)** of the shore-power inlet (unless
   an isolation transformer is fitted within that distance). While Seagram's
   existing inline inlet fuse met the legacy 10-foot overcurrent feeder rule
   for 120V US service, a fuse provides **no 30mA ground-fault protection**, is
   sized for 30A rather than 16A (and may only fuse one conductor or carry a
   125V rating). The new < 3 m **16A 30mA [RCBO](#rcbo) box** replaces the
   legacy inline fuse with proper 16A overcurrent + 30mA leakage + simultaneous
   `L+N` disconnection.
5. **Why 16A Protection Is Required Even Though Seagram Is Wired for 30A:**
   Even though Seagram's internal shore feeder wiring (`10 AWG`) is sized to
   carry 30A — and the individual [AC](#ac-and-dc) branch breakers feeding the
   wall outlets are confirmed **15A** (so the downstream 16A-rated BTicino
   `L4140` outlets are already protected against overcurrent on their branch
   circuit) — stepping the main shore-entry breaker down to **16A** is still
   required to protect the **upstream 16A European shore-power cord** and **16A
   220V Marinco shore inlet**. Both are strictly rated for **16A maximum**;
   with multiple 15A branch loads running simultaneously, legacy 30A main
   breakers/fuses would allow sustained currents above 16A through the shore
   cord and inlet. *(Additionally, a true [2P](#1pn-and-2p) 16A [RCBO](#rcbo)
   ensures overcurrent protection on both conductors even if dock polarity is
   reversed and bypasses a single-pole 15A branch breaker.)*

### Active Options Under Evaluation

Two compact shore-entry [RCBO](#rcbo) architectures are currently under
evaluation (**Alternative 2** vs. **Alternative 3**). *(A separate
dual-certified [UL 489](#ul-489) [MCB](#mcb) + [2P](#1pn-and-2p) [RCD](#rcd)
architecture — **[Alternative
1](#annex-alternative-1--dual-ul-489-mcb--2p-rcd)** — was also evaluated but is
currently **deprioritized due to cost and its 12-module box footprint**; full
details and sourcing are archived in the Annex.)*

| Technology & Key Features | European Standard ([ISO 13297](#iso-13297)) | [ABYC](#abyc-e-11) Compliance ([ABYC E-11](#abyc-e-11)) | Representative Parts |
| :--- | :--- | :--- | :--- |
| **Alt. 2A — Single-Unit True [2P](#1pn-and-2p) [RCBO](#rcbo) (110V `TEST`):** 2 protected poles, 16A [C-curve](#b-curve-and-c-curve), 30mA [Type A](#type-a), 50/60 Hz; **only option whose `TEST` button works on 110V** (`110–253 V`); 2 mod/line (4-mod compact [IP65](#ip65-and-ip68) box) | **Yes** | **No** *(formal UL listing)* — [IEC 61009-1](#iec-60947-2-and-iec-61009-1) only, though functionally equivalent (true [2P](#1pn-and-2p), 30mA, 50/60 Hz, 110V `TEST` works) | 2× ABB `DS202C C16 A30` (`2CSR252140R1164`) + BTicino `F107N4D` *(~€762–€802 [TTC](#ht-and-ttc) complete)* |
| **Alt. 2B — Single-Unit True [2P](#1pn-and-2p) [RCBO](#rcbo) (230V `TEST`, Single-Cart Elettronew):** 2 protected poles, 16A [C-curve](#b-curve-and-c-curve), 30mA [Type A](#type-a), 6 kA; **~3× cheaper than 2A** and ships in one Elettronew cart with BTicino outlets; `TEST` ≥ 195 V; 2 mod/line (4-mod compact box) | **Yes** | **No** — [IEC 61009-1](#iec-60947-2-and-iec-61009-1) only (not [UL 489](#ul-489) / UL [ELCI](#elci)), rated 50 Hz, `TEST` button requires ≥ 195 V | 2× Siemens `5SU1326-7FP16` + BTicino `F107N4D` + flat `M32` or sealed `M25` glands *(~€282–€322 [TTC](#ht-and-ttc) complete)* |
| **Alt. 3 — Slim [`1P+N`](#1pn-and-2p) [RCBO](#rcbo):** 1 protected pole + switched neutral (`L+N` disconnect), 16A [B16/C16](#b-curve-and-c-curve), 30mA [Type A](#type-a), 50/60 Hz; **cheapest & ultra-compact** (1 mod/line in pre-wired 4-mod [IP65](#ip65-and-ip68) box); `TEST` ≥ 195 V | **Yes (with polarity check)** — requires 230V reverse-polarity indicator because Neutral has no overcurrent trip | **No** — [IEC 61009-1](#iec-60947-2-and-iec-61009-1) only, only 1 protected pole (vs. [2P](#1pn-and-2p) shore-inlet requirement), and `TEST` requires ≥ 195 V | SVB Art. `52910` (pre-installed 1× Siemens `5SV1`) + 1× Siemens `5SV1316-6KK16` ([B16](#b-curve-and-c-curve)) or `7KK16` ([C16](#b-curve-and-c-curve)) *(~€152–€164 [TTC](#ht-and-ttc) complete)* |

#### Alternative 2 — Single-Unit True 2P IEC 61009-1 Option

Use compact 2-module **true [2P](#1pn-and-2p)** (2 protected poles) 16A 30mA
[Type A](#type-a) [RCBOs](#rcbo) ([IEC 61009-1](#iec-60947-2-and-iec-61009-1))
inside a compact **4-module [IP65](#ip65-and-ip68) enclosure** (`BTicino
F107N4D`, `200 × 128 × 115.6 mm`, identical mold to Legrand Plexo³ `001904`).
Two clear sub-options cover whether the `TEST` button must work on 110V:

* **Sub-option 2A — 110V `TEST` Supported (ABB):** **ABB `DS202C C16 A30`**
  (`2CSR252140R1164`, 6 kA, 2 protected poles, [C-curve](#b-curve-and-c-curve),
  16A, 30mA [Type A](#type-a), 2 modules). Official ABB catalog
  `2CSC422004B0203.pdf` (p. 9) specifies **`110...253 V` `TEST` button**, 50/60
  Hz, and 2.8 Nm bi-directional terminals.
* **Sub-option 2B — 230V-Only `TEST`, Much Cheaper & Single-Cart Elettronew
  (Siemens):** **Siemens SENTRON `5SU1326-7FP16`** (6 kA, 2 protected poles,
  [C-curve](#b-curve-and-c-curve), 16A, 30mA [Type A](#type-a), 2 modules).
  Widely stocked in Europe at ~1/3 the price of ABB `DS202C`;
  voltage-independent 30mA tripping, rated 50 Hz, min `TEST` voltage **195 V**
  (test periodically on 230V shore power). Ships in a **single Elettronew
  cart** together with the `F107N4D` box, Cembre `M25` glands, and the
  purchased BTicino Livinglight wall plugs *(alternative on Blanc Habitat:
  Schneider Acti9 iC60 `A9D27216`, 10 kA [Type A](#type-a)-SI, €127.92
  [TTC](#ht-and-ttc))*.
* *(Note on Hager `ADA516D`: Although 2 modules wide, Hager's datasheet lists
  `ADA516D` as **[`1P+N`](#1pn-and-2p)** with only 1 protected pole and
  [B-curve](#b-curve-and-c-curve) — not true [2P](#1pn-and-2p) overcurrent
  protection.)*

**Complete Part List — Alternative 2 (2 Lines, Assumed `10/3` [AWG](#awg) Flat
Ancor Cable `6 × 17 mm`, Verified EU Stock 2026-12-19):**

* *Estimated total (excl. shipping):*
  * **Sub-option 2A (ABB `DS202C`, 110V `TEST`: Yes):** **~€762
    [TTC](#ht-and-ttc)** with round `M25` + sealant, or **~€802
    [TTC](#ht-and-ttc)** with true flat [IP68](#ip65-and-ip68) `M32` glands.
  * **Sub-option 2B (Siemens `5SU1326-7FP16`, 110V `TEST`: No):** **~€282
    [TTC](#ht-and-ttc)** with round `M25` + sealant (**~€277.11
    [TTC](#ht-and-ttc)** ships in one Elettronew cart alongside BTicino
    outlets, plus €4.56 for `6 mm²` ferrules), or **~€322 [TTC](#ht-and-ttc)**
    with true flat [IP68](#ip65-and-ip68) `M32` glands.

| Qty | Component | Model / Reference | 110V `TEST` | Supplier (FR/EU) | Verified Stock & Unit Price | Link |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **2×** | **Sub-option 2A: True [2P](#1pn-and-2p) [RCBO](#rcbo) (6 kA, C16, [Type A](#type-a))** | ABB `DS202C C16 A30` (`2CSR252140R1164`) | **Yes** (`110–253 V`) | Blanc Habitat (FR) | **In stock** — €367.20 [TTC](#ht-and-ttc) (€306.00 [HT](#ht-and-ttc)) | [Blanc Habitat](https://www.blanc-habitat.com/abb/254561-disj-diff-ds202c-2p-6-10ka-c-16a-30ma-type-a-2csr252140r1164-abb-472153) |
| **2×** | **Sub-option 2B: True [2P](#1pn-and-2p) [RCBO](#rcbo) (6 kA, C16, [Type A](#type-a))** | Siemens `5SU1326-7FP16` | **No** *(≥ 195 V)* | Elettronew (IT/FR) | **In stock** — €127.30 [TTC](#ht-and-ttc) | [Elettronew](https://www.elettronew.com/fr/interrupteurs-magnetothermique-differentiels-siemens/magnetothermique-differentiel-siemens-2p-16a-30ma-6ka-2m-type-a-41349.html) |
| **1×** | **[IP65](#ip65-and-ip68) [DIN-Rail](#din-rail) Box (4 mod, compact)** | BTicino Idroboard `F107N4D` (`200 × 128 × 115.6 mm`) | — | Elettronew (IT/FR) | **In stock** — €18.55 [TTC](#ht-and-ttc) | [Elettronew](https://www.elettronew.com/fr/tableaux-electriques/bticino-tableau-mural-renforce-ip65-4-modules-f107n4d-11063.html) |
| **1×** | **[IP65](#ip65-and-ip68) [DIN-Rail](#din-rail) Box (6 mod, wider)** *(alt)* | Schneider `10313` (`200 × 159 × 112 mm`) or BTicino `F107N6D` (`200 × 164 × 115.6 mm`) | — | Elettronew (IT/FR) | **In stock** — €22.28 / €18.55 [TTC](#ht-and-ttc) | [Schneider 10313](https://www.elettronew.com/fr/tableaux-electriques/tableau-mural-schneider-6-modules-ip65-porte-transparente-10313-14372.html) / [BTicino F107N6D](https://www.elettronew.com/fr/tableaux-electriques/bticino-tableau-mural-renforce-ip65-6-modules-f107n6d-11064.html) |
| **4×** | **Gland Opt. A: True Flat-Cable [IP68](#ip65-and-ip68) Gland (`M32`, `15–20 × 3–7 mm`)** | LAPP `SKINTOP® FLAT M32` (`53119376` + 4× `M32` locknuts `52103050`) | — | Comptoir du Câble (FR) | **In stock** — €9.60 [TTC](#ht-and-ttc) ea *(excl. ~€1.50 locknuts)* | [Comptoir du Câble](https://www.comptoir-du-cable.com/produits-base-kits/344-SKNTP-FLT.html) |
| **4×** | **Gland Opt. B: Round `M25` Gland + Sealant (`10–17 mm`, + locknut)** *(single-cart Elettronew)* | Cembre Maxiblock `1900.M25/X` + butyl tape (`3M 2228`) or marine silicone | — | Elettronew (IT/FR) | **In stock** — €0.99 [TTC](#ht-and-ttc) ea | [Elettronew](https://www.elettronew.com/fr/accessoires-pour-tuyauterie-externe/presse-etoupe-cembre-maxiblock-m25x1-5-ip68-1900-m25-x-43413.html) |
| **1×** | **`6 mm²` Insulated Wire Ferrules (×100, for `10 AWG = 5.26 mm²`)** | Achat-Electrique `6 mm²` (green) or Klauke `475/12` | — | Achat-Electrique (FR) / Elektro-Wandelt (DE) | **In stock** — €4.56 [TTC](#ht-and-ttc) (FR) / €6.48 (DE) | [Achat-Electrique](https://www.achat-electrique.com/fr/5645-embout-de-cablage-fil-souple-6mm-vert-100-pieces.html) / [Elektro-Wandelt](https://www.elektro-wandelt.de/Klauke-475-12-Aderendhuelsen-6-00mm-isoliert-100-Stueck.html) |

> [!NOTE] **Flat Ancor Triplex Cable (`10/3` [AWG](#awg) Assumed = `6 × 17
> mm`), Glands & Ferrules:** Standard round [`M20`](#pg16-and-m20) glands (7–13
> mm) will **not** fit flat Ancor `10/3` (`6 × 17 mm`) or `12/3` (`6 × 14 mm`)
> marine cable and cannot seal a flat jacket: * **Gland Opt. A (`LAPP 53119376`
> `M32`):** True [IP68](#ip65-and-ip68) (5 bar) slotted flat-cable elastomer
> seal (`15–20 × 3–7 mm`); preserves full [IP65](#ip65-and-ip68) washdown
> protection on `10/3` flat Ancor. * **Gland Opt. B (`Cembre 1900.M25/X` +
> sealant):** Budget single-cart Elettronew option for a **dry interior
> locker** (`10–17 mm` bore clears the `17 mm` cable width); wrap a round
> collar of **self-amalgamating butyl tape** (`3M Scotch 2228`) or seal the
> flat-side gaps with **marine neutral-cure silicone / Sikaflex** inside the
> gland throat *(good drip/dust seal, though not formally certified
> [IP65](#ip65-and-ip68) under water jets)*. * **Layout & Short-Jumper Tip:**
> On the compact `128 mm`-wide `F107N4D` box, mount the 4 glands **2 on top + 2
> on the bottom** (both `M25` and `M32` pairs fit comfortably). If mounting
> right beside the Marinco inlets, you can also wire the two short inlet →
> [RCBO](#rcbo) jumpers in round `3G2.5 mm²` `H07RN-F` cable (using standard
> round [`M20`](#pg16-and-m20) glands) so only **2×** flat/`M25` glands are
> needed on the outgoing Ancor side. * **Verify Actual Gauge on Board:** If the
> Ancor jacket reads **`12/3` [AWG](#awg)** (`6 × 14 mm`, `3.31 mm²`), use `4
> mm²` ferrules (and `LAPP SKINTOP® FLAT M25` `53119375`, `11–16 × 3–6 mm`,
> fits); if **`14/3` [AWG](#awg)** (`2.08 mm²`), use `2.5 mm²` ferrules. Both
> Siemens `5SU1`/`5SV1` (up to `10 mm²`) and ABB `DS202C` (up to `25 mm²`)
> accept `10` [AWG](#awg) directly. Keep [PE](#l-n-and-pe) earth wires routed
> through the galvanic isolator outside both [RCBOs](#rcbo).

#### Alternative 3 — SVB Marine Siemens 5SV1 Setup

Install the **SVB Marine [IP65](#ip65-and-ip68) Waterproof Shore-Power Box
(Art. `52910`)** right next to the shore-power inlets and galvanic isolator
(satisfying the 3-meter / 10 ft rule), expanded to protect both 16A shore
lines:

* **Pre-installed Unit (Line 1):**
  * 1× **Siemens `5SV1` 16A 30mA [RCBO](#rcbo)** inside the
    [IP65](#ip65-and-ip68) box (stated ~15 × 10 × 10 cm; physically verify
    internal [DIN-rail](#din-rail) slot count, bottom gland clearance, and that
    the pre-installed [RCBO](#rcbo) is **[Type A](#type-a)** and 1 module /
    17.6 mm wide).
  * Bi-directional top/bottom supply (`1/2`, `2/1`, and `N` terminals),
    switches both Live ([L](#l-n-and-pe)) and Neutral ([N](#l-n-and-pe))
    simultaneously.
* **Added Components for Line 2:**
  * 1× matching slim **Siemens `5SV1316-6KK16`** [RCBO](#rcbo)
    (**[1P+N](#1pn-and-2p)**, 16A, **[B-curve](#b-curve-and-c-curve)**, 30mA,
    [Type A](#type-a), 6 kA, 1 module / 17.6 mm wide) — or consider **Siemens
    `5SV1316-7KK16`** (**[C-curve](#b-curve-and-c-curve)**, same 1-module
    footprint) if high inrush inductive loads (battery chargers, water heater,
    air conditioning) risk nuisance trips on [B-curve](#b-curve-and-c-curve).
  * 2× **[IP68](#ip65-and-ip68) cable glands ([`PG16` /
    `M20`](#pg16-and-m20))** for the second shore-power inlet and outlet
    cables.
  * **2.5 mm² insulated wire ferrules** (*embouts de câblage*, per Siemens
    terminal spec for finely stranded wire, 0.75–10 mm²), torqued to **1.2–2.0
    Nm**.
* **Earth ([PE](#l-n-and-pe)) Routing:** Keep the protective earth wires
  connected through the **galvanic isolator** outside the [RCBO](#rcbo)
  breakers.

**Complete Part List — Alternative 3 (2 Lines, Verified EU Stock 2026-12-19):**

* *Estimated total (excl. shipping):* **~€152–€164 [TTC](#ht-and-ttc)**
  complete (~€100 for SVB `52910` + ~€52–€64 for Line 2; Siemens `5SV1` +
  Spelsberg `M20` glands can ship in one Elektro-Wandelt cart).

| Qty | Component | Model / Reference | Supplier (FR/EU) | Verified Stock & Unit Price | Link |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1×** | **[IP65](#ip65-and-ip68) Shore-Power Box + Line 1 [RCBO](#rcbo) & 2 Glands** | SVB Marine Art. `52910` (pre-installed 1× Siemens `5SV1`; swap round glands for flat Ancor `10/3`) | SVB Marine (DE/EU) | ~€100 [TTC](#ht-and-ttc) *(user-verified; automated HTTP 403)* | [SVB Marine (IT)](https://www.svb-marine.it/it/siemens-unita-di-alimentazione-da-banchina-30-ma.html) / [SVB24 (NL)](https://www.svb24.nl/nl/siemens-walaansluitingseenheid-30-ma.html) |
| **1×** | **Line 2 [RCBO](#rcbo) ([1P+N](#1pn-and-2p), 16A, 30mA, [Type A](#type-a), 1 mod)** | Siemens `5SV1316-6KK16` ([B16](#b-curve-and-c-curve)) or `5SV1316-7KK16` ([C16](#b-curve-and-c-curve)) | Elektro-Wandelt (DE) / Elektrobode (NL) | **In stock** — €46.88 (B16 DE) / €53.98 (C16 DE) / €52.87 (B16 NL) | [Elektro-Wandelt B16](https://www.elektro-wandelt.de/Siemens-5SV1316-6KK16-FI-LS-Schalter-6kA-TypA-30mA-B16.html) / [Elektro-Wandelt C16](https://www.elektro-wandelt.de/Siemens-5SV1316-7KK16-FI-LS-Schalter-6kA-TypA-30mA-C16.html) |
| **2–4×** | **Cable Glands for Flat `10/3` Ancor (`6 × 17 mm`)** | **Opt. A:** LAPP `53119376` (`M32` flat [IP68](#ip65-and-ip68)) or **Opt. B:** Cembre `1900.M25/X` (`M25` round + sealant) | Comptoir du Câble (FR) / Elettronew (IT/FR) | **In stock** — €9.60 (`M32` flat) / €0.99 (`M25` round) | [Comptoir du Câble](https://www.comptoir-du-cable.com/produits-base-kits/344-SKNTP-FLT.html) / [Elettronew](https://www.elettronew.com/fr/accessoires-pour-tuyauterie-externe/presse-etoupe-cembre-maxiblock-m25x1-5-ip68-1900-m25-x-43413.html) |
| **1×** | **`6 mm²` Insulated Wire Ferrules (for `10 AWG`; or `2.5 mm²` for round cable)** | Achat-Electrique `6 mm²` (×100) or Klauke `475/12` | Achat-Electrique (FR) / Elektro-Wandelt (DE) | **In stock** — €4.56 [TTC](#ht-and-ttc) (FR) / €6.48 (DE) | [Achat-Electrique](https://www.achat-electrique.com/fr/5645-embout-de-cablage-fil-souple-6mm-vert-100-pieces.html) / [Elektro-Wandelt](https://www.elektro-wandelt.de/Klauke-475-12-Aderendhuelsen-6-00mm-isoliert-100-Stueck.html) |

> [!CAUTION] **Important Limitation of [`1P+N`](#1pn-and-2p) [RCBOs](#rcbo)
> Under Reversed Polarity:** Per the Siemens datasheet, `5SV1316-6KK16` (and
> `5SV1316-7KK16`) is a **[`1P+N`](#1pn-and-2p)** [RCBO](#rcbo) (1 protected
> pole + switched neutral), **not** a true [2P](#1pn-and-2p) overcurrent
> breaker. While it disconnects both [L](#l-n-and-pe) and [N](#l-n-and-pe)
> simultaneously and detects 30mA earth leakage on either conductor, only the
> `L` (`1/2`) pole has a thermal-magnetic overcurrent trip element. Under
> **[ISO 13297](#iso-13297)**, when using [`1P+N`](#1pn-and-2p) protection on
> shore power where marina pedestals may reverse polarity, retain a
> **230V-rated reverse-polarity indicator** (or test pedestal polarity before
> energizing) and do not operate on reversed polarity. If full unpolarized
> overcurrent protection on both poles is required, step up to true
> [2P](#1pn-and-2p) devices ([Alternative
> 2](#alternative-2--single-unit-true-2p-iec-61009-1-option) above or
> [Alternative 1](#annex-alternative-1--dual-ul-489-mcb--2p-rcd) in the Annex).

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

### 110V / 60 Hz Operation & Emergency Portable Generator (Honda)

Seagram carries a portable 110V Honda inverter generator (for occasional
emergency battery charging at anchor). All evaluated [RCDs](#rcd) and
[RCBOs](#rcbo) (**Siemens `5SV1`**, **ABB `DS202C`**, **Siemens
`5SU1326-7FP16`**, **ABB `F202`**, and **Schneider `A9R21225`**) are
**voltage-independent (electromechanical)**, so **real 30mA earth-fault
tripping still works on 110V–120V**.

| Device | Real 30mA Trip @ 120V / 60 Hz | `TEST` Button @ 120V (Datasheet) |
| :--- | :--- | :--- |
| **Siemens `5SV1316-6KK16` / `7KK16`** *(Alt. 3)* | **Yes** (voltage-independent, 50/60 Hz) | **No** — min test voltage **195 V** (test periodically on 230V shore power) |
| **ABB `DS202C C16 A30`** *(Alt. 2A)* | **Yes** (voltage-independent, 50/60 Hz) | **Yes** — official ABB catalog `2CSC422004B0203.pdf` p. 9: **`110...253 V`** |
| **Siemens `5SU1326-7FP16`** *(Alt. 2B)* | **Yes** (voltage-independent; rated 50 Hz) | **No** — min test voltage **195 V** (test periodically on 230V shore power) |
| **ABB `F202 A-25/0.03`** / **Schneider `A9R21225`** *([Alt. 1 Annex](#annex-alternative-1--dual-ul-489-mcb--2p-rcd))* | **Yes** (voltage-independent, 50/60 Hz) | **Not guaranteed** on standard 230V SKUs *(ABB offers a `110V` variant `2CSF202199R1250`)* |

Key safety rules when running the 110V Honda generator at anchor:

* **Neutral–Ground Bonding Plug at the Generator:** Portable Honda inverter
  generators have a **floating neutral** ([N](#l-n-and-pe) is not bonded to
  [PE](#l-n-and-pe)). Because Seagram has no onboard
  [N](#l-n-and-pe)–[PE](#l-n-and-pe) bond, a first earth fault on the boat has
  no return path to the generator and will **not** trip the 30mA [RCBO](#rcbo).
  Plug a standard **Neutral–Ground bonding plug** ([NEMA](#nema) 5-15P with
  only Neutral and Ground bridged, Hot unconnected) into the Honda's spare 120V
  socket so the bond sits **upstream** of the boat's `5SV1` [RCBO](#rcbo).
* **Battery Charger & Panel Discipline:** Seagram's onboard battery charger is
  confirmed dual-voltage compatible (110V–230V [AC](#ac-and-dc)); keep draw
  within the Honda's continuous wattage limit (~900–1,000 W; throttle charger
  output if needed). Switch **OFF** all other [AC](#ac-and-dc) branch breakers
  before starting the generator — especially 230V-only motor/compressor loads —
  leaving **only the Battery Charger** breaker ON.
* **Cheapest Adapter Cord (DIY, Reusing the Existing EU Shore Cord):**
  Ready-made `NEMA 5-15P male → CEE P17 16A blue female` pigtails are not sold
  off the shelf in Europe (they cross US 125V household and EU 230V industrial
  standards), so build a short, clearly labeled DIY pigtail (~€10–€12, tagged
  `110V HONDA GENERATOR — CHARGER BREAKER ONLY`). The boat's existing European
  shore-power cord (whose dock end is a blue [CEE P17](#cee-p17-iec-60309)
  **male** plug) plugs straight into this **female** coupler.

**DIY Generator Pigtail & Bonding-Plug Parts (Verified 2026-12-18):**

| Part | Model / Spec | Supplier (FR/EU) | Verified Stock & Price | Link |
| :--- | :--- | :--- | :--- | :--- |
| **Blue [CEE P17](#cee-p17-iec-60309) 16A Female Coupler** | `IDE 2201` ([2P+T](#2pt), 16A, IP44) | Achat-Electrique (FR) | **In stock** — €4.26 [TTC](#ht-and-ttc) | [Achat-Electrique](https://www.achat-electrique.com/fr/4498-fiche-femelle-p17-16a-2pt-220v-etanche-ip44-ide.html) |
| **Blue [CEE P17](#cee-p17-iec-60309) 16A Female Coupler** *(alt)* | `HABA` P17 16A Female (IP44) | H2R Équipements (FR) | **In stock** — €6.80 [TTC](#ht-and-ttc) | [H2R Équipements](https://www.h2r-equipements.com/adapteur-secteur-cee-de-camping-car-et-van/5372-haba-fiche-femelle-p17-16a.html) |
| **Molded US [NEMA](#nema) 5-15P → C13 Cord (10A)** *(donor cord)* | Snip off C13 end, wire into P17 | Touslescables (FR) | **In stock** — €5.51 [TTC](#ht-and-ttc) | [Touslescables](https://www.touslescables.com/cable-secteur-us-c13-R5AL-366.html) |
| **Rewirable 15A [NEMA](#nema) 5-15P Male Plug** *(for N–G bonding plug or 15A cord)* | `Qualtek Q-910` (UL, screw terminals) | Mouser France | Valid catalog [SKU](#sku); verify stock in browser (automated HTTP blocked) | [Mouser France](https://www.mouser.fr/fr/ProductDetail/Qualtek/Q-910?qs=DuoOggApuK%2F3Zz%2FQ7m5KfQ%3D%3D) |

* **Wiring Map (Snipped Donor Cord → Blue P17 Female Coupler):** Crimp ferrules
  and land US **Black (Hot)** → P17 **`L`**, US **White (Neutral)** → P17
  **`N`**, and US **Green (Ground)** → P17 **`PE`**. *(A 10A @ 120V = 1,200 W
  donor cord is sufficient for a ~1 kW Honda; use a 15A rewirable plug + 3G2.5
  mm² H07RN-F rubber cord for ≥ 2 kW generators.)*
* **Neutral–Ground Bonding Plug Build:** Inside a rewirable [NEMA](#nema) 5-15P
  male plug (e.g., `Qualtek Q-910` or a spare US plug from Seagram), bridge
  only the **Neutral (silver)** and **Ground (green)** screws with a short
  jumper wire and leave the **Hot (brass)** screw disconnected.

---

## French & European Sourcing

Product pages and stock availability below were verified via live HTTP checks
(**2026-12-17 – 2026-12-19**) across French and European distributors for the
active and purchased conversion components. Prices are indicative
([TTC](#ht-and-ttc) / [HT](#ht-and-ttc)) and exclude shipping. *(Sourcing links
for deprioritized wall-plug and breaker options are archived in the
[Annex](#annex-deprioritized--alternative-options).)*

### Active Conversion Components

| Component | Part / Reference | Supplier (Country) | Verified Availability & Price | Link |
| :--- | :--- | :--- | :--- | :--- |
| **Marinco 16A 230V Shore Inlet (Inox)** | `OSC-14.302.00` | Comptoir Nautique (FR) | **In stock** — €142.90 [TTC](#ht-and-ttc) (€119.08 [HT](#ht-and-ttc)) | [Comptoir Nautique](https://www.comptoirnautique.com/prises-et-lignes-de-quai/52124-marinco-prise-marinco-inox-16-a.html) |
| **Marinco 16A 230V Shore Inlet (variants)** | Marinco 16A range | AD Nautic (FR) | **In stock** — from €23.90 / €34.90+ [TTC](#ht-and-ttc) | [AD Nautic](https://www.ad-nautic.com/prises-de-bord-16a-marinco-conf-l43149-1.html) |
| **Blue Sea 230V [AC](#ac-and-dc) [LED](#led) — Red** *(purchased)* | Blue Sea `8166` | AMZ eShop (EU) | **In stock** — €4.29 | [AMZ eShop (8166)](https://www.amz-eshop.com/en/indicator-light-led-230v-ac-230vled-red-8166.html) |
| **Blue Sea 230V [AC](#ac-and-dc) [LED](#led) — Green** *(purchased)* | Blue Sea `8134` | AMZ eShop (EU) / ASAP Supplies (UK) | **In stock** — €4.29 (EU) / £5.14 (UK) | [AMZ eShop (8134)](https://www.amz-eshop.com/en/indicator-light-led-230v-ac-230vled-green-8134.html) / [ASAP](https://www.asap-supplies.com/products/blue-sea-green-led-indicator-lamp-230v-ac-8-28134) |
| **BTicino Livinglight 3-Mod 83.5 mm Frame** *(purchased)* | `LN4703` | Elettronew (IT/FR) / Confort-Electrique (FR) | **In stock** — €1.86 [TTC](#ht-and-ttc) (Elettronew) / €5.49 [TTC](#ht-and-ttc) (FR) | [Elettronew](https://www.elettronew.com/fr/bticino-light-tech/bticino-livinglight-support-3-modules-ln4703-213.html) / [Confort-Electrique](https://www.confort-electrique.fr/support-vis-modules-bticino-living-light-p-13036.html) |
| **BTicino Livinglight 3-Mod Anthracite Plate** *(purchased)* | `LNA4803AR` | Elettronew (IT/FR) | **In stock** — €5.36 [TTC](#ht-and-ttc) (€4.39 [HT](#ht-and-ttc)) | [Elettronew](https://www.elettronew.com/fr/bticino-livinglight/bticino-plaque-livinglight-3-modules-carres-lna4803ar-3474.html) |
| **BTicino Livinglight Anthracite [Schuko](#schuko-type-f) Socket** *(elected & purchased)* | `L4140` | Elettronew (IT/FR) | **In stock** — €20.26 [TTC](#ht-and-ttc) (€16.61 [HT](#ht-and-ttc)) | [Elettronew](https://www.elettronew.com/fr/bticino-living-international/bticino-livinglight-prise-schuko-2t-l4140-1319.html) |
| **BTicino Livinglight Anthracite [Schuko](#schuko-type-f)+IT 16A Socket** *(alt)* | `L4140/16` | Elettronew (IT/FR) | **In stock** — €19.68 [TTC](#ht-and-ttc) (€16.13 [HT](#ht-and-ttc)) | [Elettronew](https://www.elettronew.com/fr/bticino-living-international/bticino-living-light-prise-schuko-l4140-16-184.html) |
| **BTicino Livinglight Anthracite 20W USB-C [PD](#usb-pd) (1 mod)** | `L4192C` | Elettronew (IT/FR) | **In stock** — €20.68 [TTC](#ht-and-ttc) (100–240V 50/60 Hz) | [Elettronew](https://www.elettronew.com/fr/modules-antharacite-bticino-living-light/chargeur-usb-bticino-livinglight-type-c1-module-anthracite-l4192c-37122.html) |
| **BTicino Livinglight 1-Mod Anthracite Blank** *(purchased)* | `L4950` | Elettronew (IT/FR) / Liberotech (FR) | **In stock** — €1.63 [TTC](#ht-and-ttc) (Elettronew) / €1.62 [TTC](#ht-and-ttc) (Liberotech) | [Elettronew](https://www.elettronew.com/en/bticino-living-international/bticino-livinglight-falso-module-l4950-177.html) / [Liberotech](https://www.liberotech.fr/fr/suppression-modules-anthracite-bticino-livilight-l4950.html) |
| **Prusament PETG V0 Jet Black (UL 94 V-0, 1 kg)** *(selected for 3D-printed plates)* | Prusament PETG V0 | Prusa Research (EU) | Official Prusa store (UL 94 V-0 self-extinguishing PETG) | [Prusa3D](https://www.prusa3d.com/product/prusament-petg-v0-jet-black-1kg-nfc/) |
| **ABB True [2P](#1pn-and-2p) 16A [C-Curve](#b-curve-and-c-curve) 30mA [Type A](#type-a) [RCBO](#rcbo) (110V `TEST`: Yes)** *(Alt. 2A)* | `DS202C C16 A30` (`2CSR252140R1164`) | Blanc Habitat (FR) | **In stock** — €367.20 [TTC](#ht-and-ttc) (€306.00 [HT](#ht-and-ttc)) | [Blanc Habitat](https://www.blanc-habitat.com/abb/254561-disj-diff-ds202c-2p-6-10ka-c-16a-30ma-type-a-2csr252140r1164-abb-472153) |
| **Siemens True [2P](#1pn-and-2p) 16A [C-Curve](#b-curve-and-c-curve) 30mA [Type A](#type-a) [RCBO](#rcbo) (110V `TEST`: No)** *(Alt. 2B)* | SENTRON `5SU1326-7FP16` | Elettronew (IT/FR) | **In stock** — €127.30 [TTC](#ht-and-ttc) | [Elettronew](https://www.elettronew.com/fr/interrupteurs-magnetothermique-differentiels-siemens/magnetothermique-differentiel-siemens-2p-16a-30ma-6ka-2m-type-a-41349.html) |
| **BTicino Compact 4-Mod [IP65](#ip65-and-ip68) Box** *(Alt. 2)* | Idroboard `F107N4D` (`200 × 128 × 115.6 mm`) | Elettronew (IT/FR) | **In stock** — €18.55 [TTC](#ht-and-ttc) | [Elettronew](https://www.elettronew.com/fr/tableaux-electriques/bticino-tableau-mural-renforce-ip65-4-modules-f107n4d-11063.html) |
| **SVB [IP65](#ip65-and-ip68) Shore-Power Box** *(Alt. 3)* | SVB Art. `52910` | SVB Marine (DE/EU) | ~€100 [TTC](#ht-and-ttc) *(user-verified; SVB blocks automated HTTP checks with 403)* | [SVB Marine (IT)](https://www.svb-marine.it/it/siemens-unita-di-alimentazione-da-banchina-30-ma.html) / [SVB24 (NL)](https://www.svb24.nl/nl/siemens-walaansluitingseenheid-30-ma.html) |
| **Siemens [1P+N](#1pn-and-2p) 16A [B16/C16](#b-curve-and-c-curve) 30mA [Type A](#type-a) [RCBO](#rcbo)** *(Alt. 3)* | `5SV1316-6KK16` (B16) / `5SV1316-7KK16` (C16) | Elektro-Wandelt (DE) / Elektrobode (NL) | **In stock** — €46.88 (B16 DE) / €53.98 (C16 DE) / €52.87 (B16 NL) | [Elektro-Wandelt B16](https://www.elektro-wandelt.de/Siemens-5SV1316-6KK16-FI-LS-Schalter-6kA-TypA-30mA-B16.html) / [Elektro-Wandelt C16](https://www.elektro-wandelt.de/Siemens-5SV1316-7KK16-FI-LS-Schalter-6kA-TypA-30mA-C16.html) |
| **LAPP True Flat-Cable [IP68](#ip65-and-ip68) `M32` Gland** *(Alt. 2/3, Opt. A)* | `SKINTOP® FLAT M32` (`53119376`, `15–20 × 3–7 mm`) | Comptoir du Câble (FR) | **In stock** — €9.60 [TTC](#ht-and-ttc) *(add `M32` locknuts `52103050`)* | [Comptoir du Câble](https://www.comptoir-du-cable.com/produits-base-kits/344-SKNTP-FLT.html) |
| **Cembre Round [IP68](#ip65-and-ip68) `M25` Gland + Locknut** *(Alt. 2/3, Opt. B + sealant)* | Maxiblock `1900.M25/X` (`10–17 mm`) | Elettronew (IT/FR) | **In stock** — €0.99 [TTC](#ht-and-ttc) | [Elettronew](https://www.elettronew.com/fr/accessoires-pour-tuyauterie-externe/presse-etoupe-cembre-maxiblock-m25x1-5-ip68-1900-m25-x-43413.html) |
| **`6 mm²` Insulated Wire Ferrules (×100, for `10 AWG`)** *(Alt. 2/3)* | Achat-Electrique `6 mm²` / Klauke `475/12` | Achat-Electrique (FR) / Elektro-Wandelt (DE) | **In stock** — €4.56 [TTC](#ht-and-ttc) (FR) / €6.48 (DE) | [Achat-Electrique](https://www.achat-electrique.com/fr/5645-embout-de-cablage-fil-souple-6mm-vert-100-pieces.html) / [Elektro-Wandelt](https://www.elektro-wandelt.de/Klauke-475-12-Aderendhuelsen-6-00mm-isoliert-100-Stueck.html) |
| **2.5 mm² Insulated Wire Ferrules (×30)** *(wall plugs / 14 AWG)* | GoTronic `EC250` | GoTronic (FR) | **In stock** — €1.45 [TTC](#ht-and-ttc) | [GoTronic](https://www.gotronic.fr/art-30-embouts-2-50mm-ec250-14998.htm) |

---

## Installation & Commissioning Checklist

* [ ] Convert the second 30A US Marinco shore inlet to 16A 220V Marinco.
* [ ] Finalize shore-entry breaker selection (**Alt. 2** true [2P](#1pn-and-2p)
  [RCBOs](#rcbo) in `F107N4D` vs. **Alt. 3** SVB `52910` + 2nd Siemens `5SV1`;
  if choosing Alt. 3, physically inspect SVB `52910` to confirm the
  pre-installed [RCBO](#rcbo) is [Type A](#type-a), 1 module wide, and has room
  for a second 1-module [RCBO](#rcbo)).
* [ ] Mount the new [IP65](#ip65-and-ip68) 16A 30mA [RCBO](#rcbo) box
  (`F107N4D` or SVB `52910`) within 3 m (10 ft) of the inlets and galvanic
  isolator, and remove/replace the legacy 30A shore-inlet inline fuse holder
  (replaced by the 16A [RCBOs](#rcbo)).
* [ ] Verify actual flat Ancor shore-feeder gauge on board (assumed `10/3`
  [AWG](#awg) = `6 × 17 mm`), install the matching flat `M32` (`LAPP 53119376`)
  or sealed round `M25` (`Cembre 1900.M25/X` + butyl tape/silicone) glands,
  terminate all stranded conductors with matching insulated ferrules (`6 mm²`
  for `10 AWG`, `4 mm²` for `12 AWG`, `2.5 mm²` for `14 AWG`), and torque
  [RCBO](#rcbo) terminals to spec (**1.2–2.0 Nm** Siemens / **2.8 Nm** ABB).
* [ ] Verify Protective Earth ([PE](#l-n-and-pe)) routes through the galvanic
  isolator outside both [RCBOs](#rcbo).
* [ ] Confirm with a multimeter (power disconnected) that **Neutral and Earth
  are not bonded** onboard and that **Shore 1 Neutral and Shore 2 Neutral are
  completely isolated** from each other.
* [ ] Verify purchased Blue Sea Systems [LEDs](#led) are the 230V
  [AC](#ac-and-dc) models (`8134` / `8166` / `8167`), install them on the
  [AC](#ac-and-dc) panel, and replace the 120V reverse-polarity lamp with a
  230V-rated equivalent.
* [ ] Decommission and remove the wet-location **head** and **galley** outlets
  ([ABYC E-11](#abyc-e-11) `E-11.13.3.5`), splice daisy-chain pass-through
  wires inside each `Carlon B114R-UPC` box with WAGO `221` lever connectors,
  and close with **3D-printed `Prusament PETG V0` (UL 94 V-0) blank cover
  plates** (`114.3 × 69.8 mm`, `83.34 mm` screw holes) bolted directly onto the
  existing 6-32 box screws.
* [ ] Install the purchased BTicino Livinglight Anthracite kits (`LN4703` +
  `LNA4803AR` + `L4140` + `L4192C` / `L4950`) in the remaining `Carlon
  B114R-UPC` boxes (`69.5 mm` center / `40 mm` corners, `14 cu. in.`),
  pigtailing 12 [AWG](#awg) / parallel branches via WAGO `221-413` + 2.5 mm²
  ferrules tucked in the 69.5 mm center cavity, and 3D-printing narrow plates
  in `Prusament PETG V0` where teak trim restricts the `120 × 86 mm` faceplate.
* [ ] Energize each line individually (after verifying shore polarity) and
  press the **Test** button on both [RCBOs](#rcbo) to confirm immediate 30mA
  trip operation.

---

## Annex: Deprioritized & Alternative Options

This annex preserves full technical details and European sourcing notes for
wall-plug and breaker options that were evaluated but are currently
deprioritized in favor of the active choices in the main document.

### Annex: Alternative Wall-Plug Options

| Option | Box Work Needed | Plug Standard | Outlets / Box | EU Sourcing |
| :--- | :--- | :--- | :--- | :--- |
| **Option 1: Vertical 2-Gang French Box** | Enlarge cutout only (`67 × 138 mm`; zero patching) | French [2P+T](#2pt) (Type E) | 2 (or 1 + USB) | Off-the-shelf at every FR DIY store (Leroy Merlin / Castorama) |
| **Option 2: Trim Bezel + 1-Gang French Box** | Backing plate (`~95 × 125 mm`) + widen center to `67 mm` | French [2P+T](#2pt) (Type E) | 1 | Off-the-shelf at every FR DIY store + custom wood/Starboard bezel |
| **Option 4: Keep US Blue Box — Leviton 250V** *(Shallowest drop-in)* | **None** (reuses US box & Decora plate; `~21.4 mm` recessed depth) | [NEMA](#nema) 6-15R / 6-20R | 2 | Not stocked in FR/EU (US import + EU adapters needed) |
| **Option 5: Keep US Blue Box — Legrand Arteor** | **None** (bolts onto existing `83.5 mm` screws; `48 mm` box depth rec.) | French [2P+T](#2pt) (Type E) | 1 | `576040` + `572021` stocked in FR; `575230` plate is B2B special-order |

#### Annex: French Flush Box Options (Options 1 & 2)

**Why a Standard 1-Gang French Box Does Not Directly Fit:** Seagram's existing
`Carlon B114R-UPC` old-work blue boxes (`14 cu. in.`, cutout `57 × 92 mm`) do
not match a standard 1-gang French round flush-mounting box (*boîte
d'encastrement cloison sèche*, Ø 67 mm):

| Dimension | Existing Box (Carlon `B114R-UPC`) | 1-Gang French Box (Ø 67 mm) | Result |
| :--- | :--- | :--- | :--- |
| **Cutout width** | **57 mm** (`2-1/4"`) | **67 mm** | Must **enlarge** width (+5 mm per side) |
| **Cutout height** | **92 mm** (`3-5/8"`) | **67 mm** | Old hole is **25 mm too tall** |
| **Cover plate size** | 114.3 × 69.8 mm (US Decora) | **~82–85 × 85–90 mm** (Dooxie/Céliane) | **Plate will not cover the US cutout** (~4–5 mm open gap top & bottom) |

* **Option 1 — Enlarge to a Vertical 2-Gang French Box (Off-the-Shelf FR):**
  Enlarge the cutout into a vertical 2-gang (*2 postes*, 71 mm
  center-to-center) French flush-mounting box (e.g., Legrand Batibox or
  Schneider Multifix *cloison sèche*): widen `57 mm → 67 mm` (+5 mm/side) and
  lengthen `92 mm → 138 mm` (+23 mm top/bottom). Standard vertical 2-gang
  **Legrand Dooxie** (`87 × 158 mm`), **Legrand Céliane** (`82 × 161 mm`), or
  **Schneider Odace** covers completely swallow the old US cutout, match the
  original 2-outlet capacity, and are stocked off the shelf at every French DIY
  store (Leroy Merlin, Castorama, Bricoman). Requires ~30–35 mm unobstructed
  height above/below the current box and ≥ 40–50 mm depth.
* **Option 2 — Trim Bezel + Standard 1-Gang French Box:** Where cabinet trim
  prevents enlarging vertically, fabricate a rectangular backing bezel (`~95 ×
  125 mm` in varnished teak/plywood, white Starboard/HDPE, or brushed
  stainless) covering the `57 × 92 mm` cutout, cut a **Ø 67 mm** hole through
  the bezel, widen the middle of the bulkhead cutout (`57 → 67 mm`), and mount
  any standard 1-gang French box + Dooxie/Céliane/Odace socket.

#### Annex: Leviton 250V Drop-In Receptacles (Option 4)

Replace the dead 125V [GFCI](#gfci) and its parallel outlet with 250V-rated
Leviton Decora Plus duplex receptacles:

* **[NEMA](#nema) 6-15R:** Leviton `16662-W` (15A, 250V, White, Decora Plus;
  **~21.4 mm** recessed depth / 29 mm overall thickness).
* **[NEMA](#nema) 6-20R:** Leviton `16462-W` (20A, 250V, White, Decora Plus).

> [!CAUTION] Do **not** use Leviton `5842` / `5842-W`. That part is a
> non-Decora **dual-voltage 125V/250V combination** receptacle (one
> [NEMA](#nema) 5-20R 125V outlet paired with one [NEMA](#nema) 6-20R 250V
> outlet), which would still allow a 110V vertical-blade plug to be inserted
> into a 230V circuit.

They mount directly into the existing rectangular US wall box (including
shallow marine boxes where 30.5 mm European socket bodies may be too deep),
reuse the existing Decora faceplate, keep **2 outlets per box**, physically
reject 110V vertical-blade plugs, and rely on the panel/inlet 30mA breaker for
leakage protection (trade-off: requires US import and plug adapters for EU
appliances).

#### Annex: Legrand Arteor in US Box (Option 5)

Keep the existing US wall box and install Legrand's US-box modular **Arteor**
assembly:

* **Support Frame:** Legrand Arteor `576040` (fits 83.5 mm US/Italian screw
  spacing, 1–3 modules).
* **230V Socket Module:** Legrand Arteor [2P+T](#2pt) 16A `572021` (French Type
  E, 2 modules, White, with shutters).
* **Cover Plate:** Legrand Arteor 2-module US/Italian square plate `575230`
  ([EAN](#ean) `3245065752304`, White, 127 × 92 mm).

> [!NOTE] **Box Depth & Cover-Plate Sourcing Check:** Legrand recommends a **48
> mm deep** US box (35 mm minimum) to clear the body and wiring of the 16A
> `572021` socket comfortably. `575230` is an international Arteor [SKU](#sku)
> not stocked on mainstream French retail websites and requires special
> ordering through a Legrand B2B distributor (Rexel / Sonepar).

| Component | Part / Reference | Supplier (Country) | Verified Availability & Price | Link |
| :--- | :--- | :--- | :--- | :--- |
| **Legrand Batibox + Dooxie / Céliane** *(Opt. 1 & 2)* | 1- or 2-gang French boxes & sockets | Leroy Merlin / Castorama / Bricoman (FR) | Widely stocked off the shelf across France | Local French DIY stores |
| **Legrand Arteor US Support Frame** *(Opt. 5)* | `576040` | Blanc Habitat (FR) / MaterielElectrique (FR) | **In stock** at Blanc Habitat (€3.40 [TTC](#ht-and-ttc)); BackOrder at MaterielElectrique (€2.80 [TTC](#ht-and-ttc)) | [Blanc Habitat](https://www.blanc-habitat.com/gamme-arteor/664429-product) / [MaterielElectrique](https://www.materielelectrique.com/catalogue/p/frame-3-modules-fixation-a-vis-2-x4-us-italie-n-f-b-674654) |
| **Legrand Arteor French [2P+T](#2pt) 16A Socket** *(Opt. 5)* | `572021` | Blanc Habitat (FR) / MaterielElectrique (FR) | **In stock** at Blanc Habitat (€8.22 [TTC](#ht-and-ttc)); BackOrder at MaterielElectrique (€8.20 [TTC](#ht-and-ttc)) | [Blanc Habitat](https://www.blanc-habitat.com/gamme-arteor/664216-product) / [MaterielElectrique](https://www.materielelectrique.com/catalogue/p/prise-de-courant-2p-t-10-16a-a-eclipses-arteor-carre-blanc-674442) |
| **Legrand Arteor 2-Mod US Cover Plate** *(Opt. 5)* | `575230` ([EAN](#ean) `3245065752304`) | B2B Wholesalers (Rexel / Sonepar FR) | **Not stocked** on public FR retail shops checked; special order required (~€2–€6 [HT](#ht-and-ttc) indicative) | Order via local Rexel / Sonepar counter |
| **Leviton Decora 250V [NEMA](#nema) 6-15R / 6-20R** *(Opt. 4)* | `16662-W` / `16462-W` | US Electrical Suppliers | **Not stocked** on mainstream FR/EU retail sites; requires US import | US import only |

### Annex: Alternative 1 — Dual UL 489 MCB + 2P RCD

Deprioritized due to high [UL 489](#ul-489) breaker cost and its large
12-module enclosure footprint (4 modules per line). Pair a true
[2P](#1pn-and-2p) (2 protected poles) [UL 489](#ul-489) + [IEC
60947-2](#iec-60947-2-and-iec-61009-1) [DIN-rail](#din-rail) [MCB](#mcb) with a
separate [2P](#1pn-and-2p) 30mA [Type A](#type-a) [RCD](#rcd) for each inlet
inside a 12-module [IP65](#ip65-and-ip68) box:

* **Compliance:** **European ([ISO 13297](#iso-13297)): Yes.** **[ABYC
  E-11](#abyc-e-11): Partial / Closest match** — the [UL 489](#ul-489) true
  [2P](#1pn-and-2p) [MCB](#mcb) meets [ABYC](#abyc-e-11) overcurrent rules, and
  the [IEC](#iec-60947-2-and-iec-61009-1) 30mA [RCD](#rcd) matches the
  [ELCI](#elci) trip curve *(strict `E-11.11.1` requires a UL-listed
  [ELCI](#elci))*.
* **[MCB](#mcb) (True [2P](#1pn-and-2p), [C-curve](#b-curve-and-c-curve), [UL
  489](#ul-489) + [IEC 60947-2](#iec-60947-2-and-iec-61009-1)):** ABB
  `SU202M-C16` (16A, `2CDS272337R0164`) or Schneider Multi9 `C60BP` 15A
  (`M9F42215`; [UL 489](#ul-489) `C60BP` steps from 15A to 20A with no 16A
  [SKU](#sku)).
* **[RCD](#rcd) ([2P](#1pn-and-2p), 25A, 30mA, [Type A](#type-a)):** ABB `F202
  A-25/0.03` (`2CSF202101R1250`) or Schneider Acti9 iID `A9R21225`.

| Component | Part / Reference | Supplier (Country) | Verified Availability & Price | Link |
| :--- | :--- | :--- | :--- | :--- |
| **ABB [2P](#1pn-and-2p) [UL 489](#ul-489) 16A [C-Curve](#b-curve-and-c-curve) [MCB](#mcb)** | `SU202M-C16` (`2CDS272337R0164`) | Blanc Habitat (FR) | **In stock** — €108.06 [TTC](#ht-and-ttc) (€90.05 [HT](#ht-and-ttc)) | [Blanc Habitat](https://www.blanc-habitat.com/abb/546494-disj-ul-489-su202m-c16-2cds272337r0164-abb-a993110) |
| **Schneider Multi9 [2P](#1pn-and-2p) [UL 489](#ul-489) 15A [C-Curve](#b-curve-and-c-curve) [MCB](#mcb)** | `C60BP` 15A (`M9F42215`) | Blanc Habitat (FR) | **In stock** — €187.17 [TTC](#ht-and-ttc) (€155.98 [HT](#ht-and-ttc)) | [Blanc Habitat](https://www.blanc-habitat.com/schneider/434655-multi9-c60-disjoncteur-2p-courbe-c-15a-10ka-480y-277v-ul489-schneider-m9f42215) |
| **ABB [2P](#1pn-and-2p) 25A 30mA [Type A](#type-a) [RCD](#rcd)** | `F202 A-25/0.03` (`2CSF202101R1250`) | Elektro-Wandelt (DE) / Blanc Habitat (FR) | **In stock** — €32.48 (DE) / €98.58 [TTC](#ht-and-ttc) (FR) | [Elektro-Wandelt](https://www.elektro-wandelt.de/ABB-2CSF202101R1250-FI-Schutzschalter-2P-Typ-A-25A-30mA.html) / [Blanc Habitat](https://www.blanc-habitat.com/abb/254673-inter-dif-f202-2p-25a-30ma-type-a-2csf202101r1250-abb-440141) |
| **Schneider Acti9 iID [2P](#1pn-and-2p) 25A 30mA [Type A](#type-a) [RCD](#rcd)** | `A9R21225` | Achat-Electrique (FR) | **Out of stock** (`Rupture`, €50.58 [TTC](#ht-and-ttc)) — check Rexel / Sonepar / RS France | [Achat-Electrique](https://www.achat-electrique.com/fr/10467-interrupteur-differentiel-bipolaire-2p-25a-30ma-type-a-acti9-iid-a9r21225.html) |

---

## Acronyms & Glossary

### 1P+N and 2P

Circuit-breaker pole protection designations:

* **`1P+N` (1 Protected Pole + Switched Neutral):** Contains a thermal-magnetic
  overcurrent trip element on **one pole only** (`L`), while mechanically
  disconnecting the Neutral (`N`) pole at the same time. If shore polarity is
  reversed, the hot conductor passes through the unprotected `N` pole.
* **`2P` (True 2-Pole / 2 Protected Poles):** Contains independent
  thermal-magnetic overcurrent trip elements on **both poles**, protecting both
  conductors against overloads and short circuits even if Live and Neutral are
  reversed.

### 2P+T

French abbreviation for **Deux Pôles + Terre** (2 Poles + Earth), referring to
the standard French **Type E** 230V / 16A wall socket with two round power
contacts and a protruding male earth pin.

### ABYC E-11

**American Boat & Yacht Council Standard E-11** (*AC and DC Electrical Systems
on Boats*). The primary North American marine electrical safety standard, which
requires 30mA Equipment Leakage Circuit Interrupter (ELCI) protection within 10
ft (3 m) of the shore-power inlet and UL 489 branch-circuit breakers.

### AC and DC

* **AC (Alternating Current):** Mains / shore-power electricity whose voltage
  reverses periodically (110V–120V at 60 Hz in North America; 220V–230V at 50
  Hz in Europe).
* **DC (Direct Current):** Unidirectional battery-bank power used for onboard
  yacht systems (typically 12V or 24V DC).

### AWG

**American Wire Gauge** — North American conductor cross-section standard used
in US-wired boats: **14 AWG ≈ 2.08 mm²** (fits 2.5 mm² European socket screw
terminals directly with ferrules) and **12 AWG ≈ 3.31 mm²** (exceeds 2.5 mm²
socket terminals; pigtail via WAGO `221` lever connectors).

### B-Curve and C-Curve

Miniature circuit breaker magnetic instantaneous tripping curves defined by IEC
60898-1 / IEC 61009-1:

* **B-Curve (e.g., `B16`):** Trips magnetically at **3–5×** rated current
  ($I_n$, i.e., 48–80 A for a 16A breaker). Suited to resistive and domestic
  loads, but can nuisance-trip on high-inrush marine equipment.
* **C-Curve (e.g., `C16`):** Trips magnetically at **5–10×** rated current
  ($I_n$, i.e., 80–160 A for a 16A breaker). Better tolerates startup inrush
  from battery chargers, water heaters, compressors, and motors.

### CEE 7/7

The standard modern European grounded **hybrid plug** fitted to virtually all
French and EU grounded appliances. It incorporates both a female receptacle for
the French Type E earth pin and side grounding clips for German/European Schuko
(Type F) sockets, so it mates safely with both socket standards.

### CEE P17 (IEC 60309)

The standard blue 3-pin (**2P+E, 16A, 230V**, 6h earth-pin clock position)
splashproof industrial/marina shore-power connector used on European dock
pedestals (commonly called **P17** in France or **CEE 16A blue** across
Europe). A European shore-power cord has a **male** blue P17 plug on the dock
end, so any generator adapter feeding it must terminate in a **female** blue
P17 coupler.

### DIN Rail

Standardized 35 mm wide metal mounting rail (named after *Deutsches Institut
für Normung*, EN 60715) used inside electrical enclosures to snap-mount modular
MCBs, RCDs, and RCBOs. Standard module width (1 MW / 1 TE) is ~17.5–18 mm.

### EAN

**European Article Number** (specifically EAN-13), a standardized 13-digit
product barcode identifier used by European wholesalers to match exact hardware
references across distributors.

### ELCI

**Equipment Leakage Circuit Interrupter** — the North American ABYC E-11 term
for whole-boat 30mA (≤ 100 ms) shore-power earth-leakage protection installed
within 10 ft (3 m) of the shore-power inlet (mandatory in ABYC E-11 since 2009;
functionally analogous to a European 30mA Type A RCD/RCBO).

### GFCI

**Ground-Fault Circuit Interrupter** — the North American term for a residual
current shock-protection device. Wall-mounted US GFCI receptacles trip at ~5 mA
and are strictly rated for 125V; whole-boat North American shore protection
uses a 30 mA **ELCI** (Equipment Leakage Circuit Interrupter).

### HT and TTC

French pricing abbreviations used on European distributor listings:

* **HT (*Hors Taxes*):** Price excluding Value-Added Tax (VAT / TVA).
* **TTC (*Toutes Taxes Comprises*):** Price including VAT (20% standard TVA in
  France).

### IEC 60947-2 and IEC 61009-1

International Electrotechnical Commission standards for modular circuit
protection:

* **IEC 60947-2:** Industrial / commercial low-voltage circuit breakers (MCBs)
  often dual-certified alongside UL 489.
* **IEC 61009-1:** Residual current operated circuit-breakers with integral
  overcurrent protection (RCBOs) for household and similar uses.

### IP65 and IP68

**Ingress Protection** enclosure ratings defined by IEC 60529:

* **IP65:** Completely dust-tight (`6`) and protected against low-pressure
  water jets from any direction (`5`) — standard for marine shore-power boxes.
* **IP68:** Completely dust-tight (`6`) and protected against continuous
  immersion in water (`8`) — used for watertight cable glands.

### ISO 13297

**International Organization for Standardization — Standard 13297** (*Small
craft — Electrical systems — Alternating and direct current installations*).
The European CE-compliance marine electrical standard requiring 30mA RCD
protection within 3 meters of the shore-power inlet, double-pole switching, and
reverse-polarity safeguards.

### L, N, and PE

Standard IEC conductor designations in single-phase 230V AC wiring:

* **L (Live / Line):** Energized phase conductor (230V AC relative to Earth,
  typically brown in EU wiring or black in US wiring).
* **N (Neutral):** Return current-carrying conductor (blue in EU wiring or
  white in US wiring).
* **PE (Protective Earth / Ground):** Safety grounding conductor (green/yellow
  in EU wiring or green in US wiring); routed through the galvanic isolator and
  never through an RCD/RCBO.

### LED

**Light-Emitting Diode** — low-power semiconductor indicator lamp used on
breaker panels to show energized branches or reverse-polarity warnings.

### MCB

**Miniature Circuit Breaker** — a modular breaker that provides **overcurrent
(overload and short-circuit) protection only**. It does **not** detect earth
leakage and must be paired with an RCD for shock protection.

### NEMA

**National Electrical Manufacturers Association** — defines North American plug
and receptacle blade geometries and voltage/current ratings:

* **NEMA 5-15R / 5-20R:** 125V receptacles with vertical parallel blades.
* **NEMA 6-15R / 6-20R:** 250V receptacles with horizontal blades (or T-slot on
  6-20R) that physically prevent 125V plugs from being inserted.

### PG16 and M20

Thread standards used for watertight IP68 cable glands:

* **PG16 (*Panzergewinde* 16):** Legacy German steel-conduit thread standard
  (~22.5 mm mounting hole, typically clamping 10–14 mm cable outer diameter).
* **M20:** Modern ISO metric thread standard (20 mm mounting hole), common on
  European IP65 enclosures.

### RCBO

**Residual Current Breaker with Overcurrent Protection** (French: *disjoncteur
différentiel*; German: *FI/LS-Schalter*). Combines both an **MCB** (overload
and short-circuit protection) and an **RCD** (30mA earth-leakage protection) in
a single DIN-rail device.

### RCD

**Residual Current Device** (also called **RCCB**, Residual Current Circuit
Breaker; French: *interrupteur différentiel*; German: *FI-Schalter*). Detects
earth-leakage current imbalances (e.g., 30mA) between Live and Neutral to
prevent electrocution, but provides **no** overcurrent or short-circuit
protection on its own.

### Schuko (Type F)

German *Schutzkontakt* 230V / 16A grounded wall socket standard (**Type F**)
using top-and-bottom side grounding clips instead of a protruding earth pin.
Widely used across Europe (Germany, Italy, Spain, Netherlands, Greece) and
fully compatible with modern French/EU [CEE 7/7](#cee-77) grounded plugs and
2-pin Europlugs.

### SKU

**Stock Keeping Unit** — a unique alphanumeric catalog code assigned by a
manufacturer or distributor to identify a specific product variant.

### Type A

An RCD / RCBO sensitivity class defined by IEC 61008 / IEC 61009. Unlike legacy
**Type AC** devices (which only detect pure sinusoidal AC faults), **Type A**
devices detect both sinusoidal AC and **pulsating DC** earth-leakage currents
generated by modern switch-mode power supplies, battery chargers, and inverters
onboard.

### UL 489

**Underwriters Laboratories Standard 489** (*Molded-Case Circuit Breakers*).
The North American branch-circuit breaker certification required by ABYC E-11
(distinct from UL 1077, which covers supplementary protectors only).

### USB-PD

**USB Power Delivery** — a USB Type-C fast-charging protocol that dynamically
negotiates higher voltages (e.g., 5V, 9V, 12V up to 20W on BTicino `L4192C`) to
fast-charge modern phones and tablets directly from 100–240V AC without an
external power brick.
