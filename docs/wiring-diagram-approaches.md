# Marine Wiring Diagram Tooling Evaluation (AC & DC Systems)

This document evaluates free, Git-friendly approaches for defining,
maintaining, and publishing complete **AC and DC electrical wiring diagrams**
for **Seagram** (a 2006 Sabre 386 sailing yacht).

## Requirements

Any selected approach must satisfy all four core requirements:

1. **Complex AC & DC Boat Systems:** Must cleanly model Seagram's full
   electrical architecture — dual-line 230V AC shore power (isolated neutrals,
   galvanic isolator, RCBOs, distribution panel, outlets), 12V DC primary power
   (house/starter banks, combiner, switches, high-current fuses, bus bars), 12V
   DC branch panels, and low-voltage data/sensor buses (NMEA 2000 / SeaTalkng,
   SeaTalk1, 1-Wire, I2C, resistive/digital HALMET inputs).
2. **Free:** Zero license fees, no paywalled page/component caps, and no
   proprietary cloud lock-in.
3. **Git-Native Source Data:** Core definition files must live directly in this
   repository, support version history and PR review, and remain editable
   offline on macOS.
4. **HTML or Printable Colored Output:** Must produce crisp, color-coded wire
   documentation (ABYC E-11 / ISO 13297 wire colors, including striped wires)
   as navigable HTML and/or printable multi-page PDFs (A4/A3) for onboard
   troubleshooting.

Secondary criteria specific to this repository's workflow:

* Alignment with Seagram's device/cable naming convention
  (`<ZONE>-<TYPE>-<NAME>` and `CBL-<SYS>-<FROM>-<TO>` in
  [`tasks/README.md`](../tasks/README.md)).
* Ability to generate or stay in sync with wire schedules, BOMs, and printable
  label sheets (`tasks/*-labels.html`).
* Ease of reading and editing by both humans and coding agents.

---

## Table of Contents

* [Quick Comparison Matrix](#quick-comparison-matrix)
* [Executive Recommendation](#executive-recommendation)
* [Approach 1: QElectroTech (Open-Source Electrical
  CAD)](#approach-1-qelectrotech-open-source-electrical-cad)
* [Approach 2: KiCad Schematic Editor
  (`Eeschema`)](#approach-2-kicad-schematic-editor-eeschema)
* [Approach 3: WireViz (YAML Harness & Wiring
  Generator)](#approach-3-wireviz-yaml-harness--wiring-generator)
* [Approach 4: diagrams.net / draw.io](#approach-4-diagramsnet--drawio)
* [Approach 5: Custom YAML Single Source of Truth +
  Generator](#approach-5-custom-yaml-single-source-of-truth--generator)
* [Other Tools Evaluated (Secondary /
  Excluded)](#other-tools-evaluated-secondary--excluded)
* [Recommended Path for Seagram](#recommended-path-for-seagram)
* [Proposed Proof of Concept (Next Step)](#proposed-proof-of-concept-next-step)

---

## Quick Comparison Matrix

| Criterion | 1. QElectroTech | 2. KiCad (`Eeschema`) | 3. WireViz | 4. draw.io | 5. Custom YAML + Gen |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **License / Cost** | Free (GPLv2) | Free (GPLv3) | Free (GPLv3) | Free (Apache 2.0) | Free (Repo scripts) |
| **Core File Format** | XML (`.qet`, `.elmt`) | S-expression (`.kicad_sch`) | YAML (`.yml`) | Uncompressed XML / `.drawio.svg` | YAML / JSON |
| **Git Diff & Agent Friendliness** | Low (verbose XML) | Medium (text, noisy coords) | **Very High** | Low–Medium | **Very High** |
| **AC + DC Schematic Symbols** | **Excellent** (IEC 60617) | Good (EDA focus; custom marine lib needed) | None (pin/connector tables) | Good (pictorial + IEC icons) | Depends on renderer |
| **Multi-Page & Cross-Refs** | **Excellent** (auto folio links) | **Excellent** (hierarchical sheets) | Manual (split YAML files) | Multi-tab pages (manual links) | Generated multi-page HTML |
| **Wire Colors & Stripes** | Solid + custom styles | Netclass colors + stroke width | **Excellent** (IEC + stripes + hex) | **Excellent** (full SVG styling) | **Excellent** |
| **HTML Output** | Via SVG wrapper | Via SVG wrapper | **Native** (SVG + BOM) | **Native** (interactive, layers) | **Native** (custom atlas) |
| **Printable Colored PDF** | **Native** (GUI + CLI) | **Native** (GUI + CLI) | Via HTML/SVG print or WeasyPrint | **Native** (GUI + CLI) | Via HTML/CSS `@media print` |
| **Wire Lists / BOM / Checks** | Native BOM + wire/cable CSV | BOM + ERC (electrical checks) | Native BOM (TSV/HTML) | None (manual) | **Custom** (BOM, labels, V-drop, LEN) |
| **Layout Control** | Manual (exact) | Manual (exact) | Automated (Graphviz) | Manual (exact + hull overlay) | Auto (Graphviz/ELK) or hybrid |
| **macOS Experience** | Good (unsigned binary caveat) | **Excellent** (native app) | **Excellent** (CLI / Python) | **Excellent** (Desktop + VS Code) | **Excellent** (CLI / Python) |
| **Upfront Effort** | Medium | Medium–High | Low | Low | High (initial schema/scripts) |

---

## Executive Recommendation

No single free tool simultaneously provides **formal IEC electrical
schematics**, **zero-noise Git YAML diffs**, **physical hull routing
overlays**, and **automated marine engineering checks** (voltage drop, label
sheets). However, two clear winners emerge depending on which workflow you
prioritize:

* **Best Overall Fit for This Repository (Recommended): Hybrid Approach —
  Modular YAML (WireViz or Custom SSOT) + Optional Visual Overlay (draw.io).**
  Define each electrical subsystem (AC Shore, DC Primary, DC Branches,
  N2K/SeaTalk, HALMET Sensors) as modular, clean YAML files checked into Git,
  compiled into a single **colored, searchable, printable HTML Electrical
  Manual** with auto-generated BOMs and synchronized `tasks/*-labels.html`
  label sheets. Optionally add one `draw.io` (`.drawio.svg`) hull plan
  (building on `seagram_v1.svg`) solely for physical cable routing across boat
  zones (`NAV`, `BAT`, `NST`, `ENG`, `POD`, `HLM`, `CMP`).
* **Best Single-Tool Traditional Electrical CAD: QElectroTech.** If you want
  classic industrial/marine multi-folio schematics with standard IEC symbols
  (RCBOs, switches, relays, bus bars, terminal strips), exact manual wire
  placement, automatic cross-page conductor references, and headless CLI
  exports to printable colored PDFs and wire lists — without writing custom
  code — **QElectroTech** is the strongest free tool available.

---

## Approach 1: QElectroTech (Open-Source Electrical CAD)

[QElectroTech](https://qelectrotech.org/) (QET) is a free, open-source (GPLv2)
desktop CAD suite built specifically for **AC and DC electrical control and
power schematics**, rather than PCB design.

### Core Data & Output Pipeline

* **Checked-in files:** Single project XML file (`.qet`) plus any custom symbol
  definitions (`.elmt` XML) committed directly in the repo.
* **macOS support:** Official Intel (`x86_64`) and Apple Silicon (`arm64`)
  builds are available. Because releases are not Apple-notarized, macOS
  Gatekeeper typically requires a one-time bypass (`xattr -d
  com.apple.quarantine /Applications/qelectrotech.app`).
* **Export & CLI:** Recent builds (v0.101+ development line) include a headless
  CLI for scripted builds and CI:
  * `qelectrotech --export-pdf project.qet out.pdf` (multi-page colored PDF)
  * `qelectrotech --export-svg project.qet out_dir/` (one SVG per folio, easily
    wrapped into an HTML viewer)
  * `--export-bom`, `--export-cables`, `--export-wires` (CSV schedules)

### Fit for Seagram's AC & DC Systems

QElectroTech excels at marine power systems because it natively understands
multi-folio electrical concepts:

* **Standard IEC 60617 Symbol Library:** Includes DIN-rail MCBs, RCDs/RCBOs,
  contactor/relay coils and contacts, rotary battery switches, fuses, shunts,
  batteries, alternators, motors, terminals (WAGO/DIN blocks), and Protective
  Earth (PE) symbols out of the box.
* **Cross-Folio References:** Automatically links conductors continuing from
  Sheet 1 (AC Shore Inlets & RCBO Box) to Sheet 2 (AC Breaker Panel & Outlets),
  or relay coils to remote contacts.
* **Conductor Properties:** Every wire carries color, cross-section (mm² or
  AWG), voltage/protocol, function, and cable ID metadata.

### Pros

* Purpose-built for AC and DC power/control wiring (unlike PCB tools).
* Crisp, professional, multi-page colored printable PDF schematics with title
  blocks, grid coordinates, and automatic cross-references.
* Native BOM, terminal strip, and wire/cable list generation.
* Entire project lives in plain-text XML files checked into Git.

### Cons

* **Poor Git diffs & agent editability:** `.qet` XML files are large and
  coordinate-heavy; reviewing schematic changes via `git diff` or having a
  coding agent edit them directly is impractical.
* **No native interactive HTML export:** HTML documentation requires wrapping
  exported SVGs in a small static HTML shell.
* **Dated Qt UI & macOS packaging friction:** Interface feels older than KiCad
  or draw.io, and newer CLI features live on newer/dev releases with unsigned
  macOS bundles.
* **Weak for physical boat layout:** Great for logical schematics, not suited
  for physical hull-plan cable routing overlays.

---

## Approach 2: KiCad Schematic Editor (`Eeschema`)

[KiCad](https://www.kicad.org/) (v8/v9+) is the premier free, open-source
(GPLv3) Electronic Design Automation suite. Although built for PCBs, its
hierarchical Schematic Editor (`Eeschema`) and `kicad-cli` are widely used for
complex vehicle, robotics, and marine wiring schematics.

### Core Data & Output Pipeline

* **Checked-in files:** Human-readable S-expression text files (`.kicad_pro`,
  `.kicad_sch` per sheet, custom `.kicad_sym` marine library).
* **Colored wires:** KiCad 8+ supports **Netclasses** (assigning wire color,
  line width, and solid/dashed style per net pattern — e.g., `AC_L` brown,
  `AC_N` blue, `AC_PE` green/yellow, `DC_12V_POS` red, `DC_12V_NEG` yellow,
  `N2K_H` white, `N2K_L` blue) plus per-wire style overrides.
* **Export & CLI:** First-class headless CLI (`kicad-cli`) works reliably on
  macOS and CI:
  * `kicad-cli sch export pdf -o seagram-wiring.pdf seagram.kicad_sch`
  * `kicad-cli sch export svg -o build/svg/ seagram.kicad_sch`
  * Built-in Electrical Rules Check (`kicad-cli sch erc`) and BOM export
    (`kicad-cli sch export bom`).

### Fit for Seagram's AC & DC Systems

* **Hierarchical Multi-Sheet Design:** A root block diagram sheet links cleanly
  to dedicated child sheets (`ac_shore.kicad_sch`, `dc_primary.kicad_sch`,
  `dc_panel.kicad_sch`, `n2k_backbone.kicad_sch`, `halmet_sensors.kicad_sch`)
  using typed hierarchical pins and global power flags.
* **Bonus for DIY Electronics:** If Seagram's refit expands to custom ESP32 /
  HALMET breakout boards or signal-conditioning circuits (e.g.,
  [`esp32-n2k-wifi-gateway.md`](esp32-n2k-wifi-gateway.md)), KiCad covers both
  boat-level and board-level schematics in one tool.

### Pros

* Polished, actively maintained, native macOS application with rock-solid CLI.
* True hierarchical schematics with ERC (catches unconnected pins, shorted
  power rails, or missing labels).
* Clean vector PDF/SVG output with customizable color themes and wire
  thicknesses.
* Huge community ecosystem and scripting APIs (Python `sexpdata`/KiCad tools).

### Cons

* **PCB-centric vocabulary and libraries:** Lacks native marine/industrial
  symbols (Marinco shore inlets, Blue Sea panels, Siemens 5SV1 RCBOs, WAGO 221
  hubs, Raymarine SeaTalkng T-pieces) — requires building a custom `.kicad_sym`
  library upfront.
* **No native multi-conductor cable/harness model:** Representing jacketed
  cables with shields, lengths, crimp ferrules, and striped wire jackets
  (`GNYE`, `YERD`) is awkward compared to WireViz or QElectroTech.
* **Coordinate-heavy diffs:** S-expressions are cleaner than XML, yet moving a
  block still causes noisy diffs and makes reliable AI-agent layout editing
  difficult.

---

## Approach 3: WireViz (YAML Harness & Wiring Generator)

[WireViz](https://github.com/wireviz/WireViz) (v0.4+, GPLv3) is a Python tool
that transforms concise, human-readable **YAML** files into detailed,
color-coded wiring diagrams (SVG, PNG, Graphviz DOT), an **HTML page**, and a
**Bill of Materials (TSV/HTML)**.

### Core Data & Output Pipeline

* **Checked-in files:** Pure YAML files (e.g., `wiring/ac-shore.yml`,
  `wiring/t02-tank-sensors.yml`), trivially readable and diffable in Git.
* **Wire colors & ABYC support:** Uses IEC 60757 two-letter codes (`BK`, `BN`,
  `RD`, `OG`, `YE`, `GN`, `BU`, `VT`, `GY`, `WH`), native multi-band stripes by
  concatenation (`GNYE`, `YERD`, `WHBU`, `BNYE`), and arbitrary hex stripes
  (`#FFFF00:#009900`). Supports AWG and mm² gauges, shields, splices, ferrules,
  part numbers, and lengths.
* **Export & CLI:** `wireviz wiring/ac-shore.yml` directly outputs `.svg`,
  `.png`, `.html` (diagram + formatted BOM + metadata), and `.bom.tsv`.

### Concrete Seagram Example (YAML)

```yaml
metadata:
  title: Seagram AC Shore Line 1 (230V EU)
  pn: SEA-AC-L1

connectors:
  SHORE-INLET-L1:
    type: Marinco 16A 230V Inlet
    pinlabels: [L, N, PE]
  NAV-RCBO-L1:
    type: Siemens 5SV1 16A 30mA Type A
    pinlabels: [L_IN, N_IN, L_OUT, N_OUT]
  NAV-BUS-PE:
    type: Galvanic Isolator / PE Bus
    pinlabels: [PE_IN, PE_OUT]

cables:
  CBL-AC-INL1-RCBO1:
    gauge: 10 AWG
    length: 1.5
    colors: [BN, BU, GNYE]
    notes: Ancor 10/3 triplex, 6 mm2 ferrules

connections:
  - - SHORE-INLET-L1: [1, 2]
    - CBL-AC-INL1-RCBO1: [1, 2]
    - NAV-RCBO-L1: [1, 2]
  - - SHORE-INLET-L1: [3]
    - CBL-AC-INL1-RCBO1: [3]
    - NAV-BUS-PE: [1]
```

### Pros

* **Best-in-class Git & coding-agent workflow:** Clean, minimal YAML; PR diffs
  show exact wire/pin/gauge changes with zero coordinate noise.
* **Native colored HTML + BOM output:** Generates a printable/viewable HTML
  document with color-coded striped wires, pinouts, cable specs, and BOM out of
  the box.
* **Zero drift with `tasks/`:** Uses Seagram's exact device and cable IDs
  (`CBL-AC-...`, `BAT-HUB-WAGO`, `NAV-GW-HALMET`) natively.
* **Scriptable:** Because the source is standard YAML, small Python scripts can
  validate naming rules, calculate voltage drop, or emit `tasks/*-labels.html`.

### Cons

* **Not a full-boat single-sheet schematic tool:** Graphviz auto-layout
  produces wide or tangled graphs if you put an entire boat in one file. You
  *must* modularize into per-subsystem YAML sheets (typically 5–12 sheets) and
  link them via a simple HTML index page.
* **No standard electrical schematic symbols:** Components render as pinout
  tables (with optional embedded PNG/SVG images) rather than IEC symbols for
  breakers, diodes, switches, or relays.
* **No electrical rules checking (ERC):** WireViz validates pin counts and
  syntax, not electrical correctness (e.g., whether an AC neutral is bonded to
  PE or whether a fuse protects a wire gauge).

---

## Approach 4: diagrams.net / draw.io

[draw.io](https://www.drawio.com/) (diagrams.net) is a free, open-source
(Apache 2.0) vector diagramming tool available as a native macOS desktop app, a
VS Code extension (`hediet.vscode-drawio`), and a headless CLI.

### Core Data & Output Pipeline

* **Checked-in files:** Either uncompressed `.drawio` / `.xml` (for readable
  text diffs) or **`.drawio.svg`** (a single file that renders natively in
  GitHub and web browsers while remaining 100% editable in draw.io).
* **Export & CLI:**
  * `drawio -x -f html -o seagram.html seagram.drawio` (standalone interactive
    HTML viewer with pan/zoom, multi-page tabs, and **interactive layer
    toggles**!)
  * `drawio -x -f pdf --crop --all-pages -o seagram.pdf seagram.drawio`
  * `drawio -x -f xml --uncompressed -o seagram.xml seagram.drawio`

### Fit for Seagram's AC & DC Systems

* **Layer-Based Multi-System Views:** Put `230V AC`, `12V DC Primary`, `12V DC
  Branches`, `NMEA 2000 / SeaTalk`, and `HALMET Sensors` on separate layers so
  you can inspect one system at a time or overlay all of them in the
  interactive HTML export.
* **Pictorial "Victron-Style" Schematics & Hull Overlays:** Easily combines IEC
  symbols, real component icons (HALMET, Raymarine eS97, Blue Sea panels),
  color-coded wires of arbitrary thickness/dash patterns, and Seagram's hull
  outline (`seagram_v1.svg`) to show *where* cables physically run on the boat.

### Pros

* Fastest learning curve; total visual control over aesthetics and readability.
* Outstanding **interactive HTML** output (pan, zoom, tabs, layer toggles) and
  multi-page printable colored PDFs.
* `.drawio.svg` embeds the editable source inside a previewable SVG — zero
  build step needed to view diagrams directly on GitHub.
* Uniquely capable of **physical boat-zone routing overlays** on a hull plan.

### Cons

* **Zero electrical awareness:** It is a drawing tool, not a wiring database.
  No netlist, no connectivity validation, no automatic BOM, no wire schedule.
* **High drift risk:** Changing a cable ID, gauge, or breaker rating in a
  drawing does not update BOMs, task tables, or printable label sheets.
* **Noisy Git diffs & poor agent authoring:** Even uncompressed XML mixes
  geometry, styles, and text; agents cannot reliably lay out complex diagrams
  without overlapping lines.

---

## Approach 5: Custom YAML Single Source of Truth + Generator

Instead of relying on a single GUI tool's file format, define a clean,
normalized **Seagram Electrical Model** in YAML (e.g., `wiring/zones.yml`,
`wiring/devices.yml`, `wiring/cables.yml`, `wiring/circuits.yml`) and build a
small Python pipeline in `scripts/` that compiles it into multiple outputs.

### Architecture

```text
wiring/*.yml (Single Source of Truth in Git)
   ├──> scripts/validate_wiring.py
   │       • Naming convention checks (<ZONE>-<TYPE>-<NAME>, CBL-*)
   │       • ABYC E-11 / ISO 13297 wire ampacity & 3%/10% voltage drop
   │       • NMEA 2000 LEN power budget verification
   │       • AC safety checks (Line 1/2 neutral isolation, no N-PE bond)
   ├──> Diagram Renderer Backend(s)
   │       • WireViz YAML -> per-subsystem colored pinout/harness SVGs
   │       • D2 (MPL-2.0, ELK layout) -> system-level block & panel SVGs
   ├──> Printable HTML Electrical Manual (single colored book + @media print)
   │       • Navigable subsystem diagrams, terminal pinouts, wire schedules, BOM
   └──> Printable Label Sheets (auto-generates tasks/*-labels.html)
```

### Why D2 + ELK Is Worth Noting as a Renderer Backend

[D2](https://d2lang.com/) (MPL-2.0) includes the open-source **ELK (Eclipse
Layout Kernel)** engine at no cost. Compared to Graphviz, ELK handles nested
containers (e.g., boat zones -> breaker panels -> individual terminals) and
orthogonal 90-degree wire routing much more cleanly, compiling directly to
CSS-scoped SVGs suitable for embedding in a multi-page HTML manual.

### Pros

* **True Single Source of Truth (SSOT):** Eliminates drift between diagrams,
  BOMs, `tasks/` wire tables, and printable HTML label sheets.
* **Automated marine safety & engineering validation:** Can verify fuse sizing,
  voltage drop over round-trip cable lengths, N2K LEN load, and AC neutral
  isolation in CI/locally on every PR.
* **Maximally Git- and AI-agent-friendly:** Updating a boat upgrade task means
  editing a few lines of semantic YAML; diagrams, labels, and tables regenerate
  deterministically.
* **Tailored colored HTML / printable book:** Full CSS control (`@media print`,
  page breaks, color legend, clickable cross-links between subsystems).

### Cons

* **Upfront engineering effort:** Requires designing the YAML schema and
  maintaining a Python generator script (typically ~300–600 lines of Python).
* **Auto-layout visual ceiling:** Graphviz/ELK diagrams are clean and accurate
  for harness/subsystem sheets, but still lack the hand-crafted visual polish
  of an electrical engineer's QElectroTech schematic or Victron pictorial.

---

## Other Tools Evaluated (Secondary / Excluded)

| Tool | Category | Verdict & Rationale |
| :--- | :--- | :--- |
| **Mermaid** | Diagram-as-code (MIT) | Already used in `tasks/` and renders natively on GitHub. Great for quick task overviews, but lacks multi-conductor cables, pin tables, striped wire colors, and BOMs — insufficient as the primary full-boat wiring format. |
| **D2 (standalone)** | Diagram-as-code (MPL-2.0 + ELK) | Strong orthogonal layout and SVG output, but no native electrical/harness domain model (no BOM, AWG/mm², or wire-color conventions). Better used as a rendering backend under Approach 5 than standalone. |
| **No-Sparks / Wireframe** | Browser marine diagram tools | Free web apps built for 12V/24V/48V off-grid boats/vans with local JSON export/import. Handy for quick DC sketches, but browser-dependent and too limited for complex multi-line 230V AC + N2K + sensor systems or CLI/HTML publishing. |
| **LibreCAD / QCAD Community** | 2D CAD (DXF) | Free and produces crisp printable drawings, but purely geometric (no electrical model, huge DXF diffs, slow manual drafting, no HTML output). |
| **EasyEDA / Lucidchart / CircuitLab** | Cloud web tools | Free tiers are cloud-locked, capped by sheet/shape count, or lack offline Git-native workflows. |
| **SkyCAD / ProfiCAD / TinyCAD** | Windows E-CAD | Free/freemium tiers exist, but Windows-only and/or proprietary binary file formats (poor fit for macOS + Git). |
| **AutoCAD Electrical / EPLAN / Visio / OmniGraffle** | Commercial CAD / diagramming | Paid proprietary software; violates the free requirement. |

---

## Recommended Path for Seagram

Because this repository is **Git-first, Markdown/HTML-driven, maintained on
macOS, and actively built with coding agents**, the right choice depends on one
key question: **Do you prefer editing text/YAML (data-first) or drawing in a
GUI (schematic-first)?**

### Recommendation A — Data-First Hybrid (Best Fit for This Repo)

Combine **Approach 3 (Modular WireViz YAML)** evolving toward **Approach 5
(YAML SSOT + HTML Atlas)**, optionally paired with **Approach 4 (draw.io)** for
physical boat layout:

1. **Per-Subsystem Wiring Source (`wiring/*.yml`):** Split Seagram into clean,
   focused WireViz YAML modules (e.g., `ac-shore-power.yml`,
   `ac-distribution.yml`, `dc-primary-batteries.yml`, `dc-panel-branches.yml`,
   `n2k-seatalk-backbone.yml`, `halmet-sensors.yml`).
2. **Unified Printable Colored HTML Manual (`scripts/build_wiring.py`):**
   Render each YAML module via WireViz (SVG + BOM) and assemble them into a
   single, styled, multi-section **HTML Electrical Manual** with a table of
   contents, ABYC/IEC wire-color legend, full cable schedule, and CSS `@media
   print` page breaks for printing a laminated onboard binder.
3. **Incremental SSOT Upgrades:** Because the source is YAML, later scripts can
   read the same files to auto-generate `tasks/*-labels.html` and run voltage
   drop / ampacity / LEN checks — zero rework required.
4. **Physical Routing Companion (Optional):** Keep a single
   `wiring/hull-routing.drawio.svg` file (overlaying zones and main cable
   trunks onto Seagram's hull outline) for spatial orientation when pulling
   wires on the boat.

### Recommendation B — Traditional Electrical CAD (Formal IEC Sheets)

Choose **Approach 1 (QElectroTech)** if you strongly prefer drawing formal,
hand-routed IEC 60617 electrical schematics (breakers, RCBOs, relays, contact
cross-references) in a dedicated CAD GUI:

* Store the `.qet` project and custom `.elmt` symbols in `wiring/`.
* Export colored multi-page PDFs, per-folio SVGs (wrapped in a simple HTML
  index), and CSV wire/BOM tables via QElectroTech's CLI before committing or
  printing.
* Keep `tasks/` Markdown/Mermaid specs for incremental refit execution.

### Quick Decision Rule

* Choose **Recommendation A (Modular WireViz YAML + HTML Manual)** if you want
  clean Git diffs, AI-agent assistance when adding new circuits, guaranteed
  sync with cable labels/BOMs, and fast iteration without fighting CAD layout.
* Choose **Recommendation B (QElectroTech)** if you prioritize traditional
  IEC-compliant multi-page schematic aesthetics and visual schematic drafting
  over Git diffability and agent editing.
* Choose **KiCad** over QElectroTech only if you also plan to design custom
  PCBs/electronics and want one unified native macOS EDA tool.

---

## Proposed Proof of Concept (Next Step)

Before modeling the entire yacht, run a small 1–2 hour benchmark on **two
representative Seagram subsystems** that already have complete specs in this
repo:

1. **AC Subsystem:** Shore Line 1 (`16A 230V Marinco` -> `10/3 Ancor` ->
   `Siemens 5SV1 RCBO` -> `AC Panel Main` + Galvanic Isolator PE bus, from
   [`docs/ac-110v-to-220v-conversion.md`](ac-110v-to-220v-conversion.md)).
2. **DC / Sensor Subsystem:** Fresh Water Tank Sensors (`BAT-SNS-WTR` /
   `NST-SNS-WTR` -> `BAT-HUB-WAGO` / `NST-HUB-WAGO` -> `CBL-TNK-NST-NAV` ->
   `NAV-GW-HALMET`, from
   [`tasks/02-wire-tank-sensors.md`](../tasks/02-wire-tank-sensors.md)).

Implementing those two circuits in **WireViz (+ HTML wrapper)** — and
optionally in **QElectroTech** — will immediately reveal how readable the
printed colored output is on A4/A3 paper before committing to full-boat entry.
