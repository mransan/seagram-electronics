# Seagram Electronics Upgrade Execution Tracker

This directory tracks concrete physical upgrades, wiring jobs, and as-built
documentation for Seagram's electronics refit.

While `parts/` holds static component datasheets and `docs/` holds protocol
specifications and sensor design evaluations, `tasks/` records **what is
actually being installed on the boat**, its current status, exact cable and
device labels, printable label sheets, and verification checklists.

---

## 1. Active & Planned Tasks

| ID | Task | Status | Zones | Depends On | Spec & Labels |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **T01** | Re-wire N2K / SeaTalkng Backbone | **In Progress** | `NAV`, `POD`, `HLM`, `CMP` | None | [`01-rewire-n2k-backbone.md`](01-rewire-n2k-backbone.md) / [Labels](01-rewire-n2k-backbone-labels.html) |
| **T02** | Install & Wire Fresh Water Tank Sensors | **In Progress** | `BAT`, `NST`, `NAV` | None (final HALMET hookup deferred) | [`02-wire-tank-sensors.md`](02-wire-tank-sensors.md) / [Labels](02-wire-tank-sensors-labels.html) |

### Status Lifecycle
* **Planned:** Design approved, parts may still be on order.
* **In Progress:** Active physical installation, cabling, or bench prep.
* **Blocked:** Waiting on hardware, another task, or vessel access.
* **Testing:** Wired on board; undergoing multimeter, bus, or sea-trial tests.
* **Completed:** Physically verified and promoted into Seagram's as-built
  architecture baseline.

---

## 2. Vessel Labeling & Naming Convention

Every device, junction hub, terminal, and cable installed on Seagram follows a
compact, uniform naming scheme sized to fit 9 mm or 12 mm heat-shrink / tape
labels and the printable HTML label sheets in this directory.

### 2.1 Boat Zone Codes (`<ZONE>`)

| Code | Physical Area on Seagram |
| :--- | :--- |
| `NAV` | Navigation Station (central electronics hub, DC panel, S2G course computer) |
| `NST` | Under Nav Seat — Starboard Storage (starboard water tank aft sensor end) |
| `BAT` | Battery Area — Port Tank End (batteries & fuses, negative bus bar, battery combiner, house battery switch, bilge pump remote, port water tank sensor end) |
| `POD` | Helm NavPod (cockpit pedestal chartplotter enclosure: `eS97` MFD) |
| `HLM` | Helm Coaming (starboard vertical cockpit coaming face by the helm: engine panel & `ST6001+` autopilot control head) |
| `CMP` | Companionway Pod (overhead pod above companionway: 3x daisy-chained `ST60` displays — Depth, Wind, Speed) |
| `ENG` | Engine Room (engine temperature probes, Racor fuel filter, alternator) |
| `BLG` | Bilge Area |

### 2.2 Device & Hardware Component IDs

Format: **`<ZONE>-<TYPE>-<NAME>`**

* **Type Codes (`<TYPE>`):**
  * `CVT` — Protocol Converter (e.g. `NAV-CVT-E22158`)
  * `GW` — Gateway / Microcontroller (e.g. `NAV-GW-HALMET`)
  * `HUB` — Distribution Block / WAGO Junction Hub (e.g. `NAV-HUB-ST1`,
    `BAT-HUB-WAGO`, `NST-HUB-WAGO`)
  * `TEE` — Backbone T-Piece (e.g. `POD-TEE-STNG`)
  * `TRM` — Bus Terminator (e.g. `NAV-TRM-STNG`, `POD-TRM-STNG`)
  * `MFD` — Multifunction Display (e.g. `POD-MFD-ES97`)
  * `INS` — Instrument Display (e.g. `CMP-INS-ST60`)
  * `CTL` — Control Head (e.g. `HLM-CTL-ST6001`)
  * `AP` — Autopilot Course Computer (e.g. `NAV-AP-S2G`)
  * `GPS` — GNSS / GPS Receiver (e.g. `NAV-GPS-RAY06`)
  * `SNS` — Sensor / Transducer (e.g. `BAT-SNS-WTR`, `NST-SNS-WTR`)
  * `PWR` — Dedicated Breaker / Fuse Feed (e.g. `NAV-PWR-STNG`)

### 2.3 Cable IDs

Format: **`CBL-<SYS>-<FROM>-<TO>`**

* **System / Bus Codes (`<SYS>`):**
  * `STNG` — SeaTalkng / NMEA 2000 backbone, spur, or bus power cable
  * `ST1` — Legacy Raymarine SeaTalk1 (3-wire: Red/Yellow/Screen)
  * `TNK` — Resistive Tank Level Sensor wiring
  * `1W` — 1-Wire Temperature Bus
  * `DIG` — Digital / Alarm / Bilge Sensing wiring
  * `I2C` — I2C / Qwiic short-run bus
* **Physical Labeling Rules:**
  1. Label **both ends** of every cable within 5 cm of the connector or
     terminal block.
  2. Print cable labels from the task's `*-labels.html` sheet in two formats:
     * **Inline (small font):** narrow strip laid along the length of the cable
       jacket.
     * **Perpendicular wrap / flag (larger font):** wrapped perpendicular
       around the cable like a sticker/flag for quick visual reading.
  3. On multi-conductor sensor hubs, label individual WAGO carriers with both
     the hub slot and signal name (e.g., `BAT-W1: T1+`, `BAT-W2: T1-`).
  4. Tag any intentionally disconnected/insulated conductor explicitly (e.g.,
     `NO +12V / ISOLATED`).

---

## 3. Electronics Evolution Log

This timeline captures how Seagram's onboard electronics evolve from legacy
baseline to the modernized NMEA 2000 / HALMET architecture.

| Stage | Milestone | Architecture State |
| :--- | :--- | :--- |
| **Baseline (Legacy)** | Original 2006 SeaTalk1 + NavPod E22158 | `E22158` sits behind `eS97` in helm NavPod converting ST1 last-mile; ST1 runs to NavPod; dual-power / ground-loop risk present. |
| **T01 (In Progress)** | Centralized SeaTalkng Backbone | `E22158` moved to `NAV` alongside `NAV-AP-S2G`; 9 m SeaTalkng backbone to `POD`; single 5 A fused power feed at `NAV`; S2G ST1-Out2 red wire isolated; `CMP` ST60 pod & `HLM` ST6001+ cleanly separated. |
| **T02 (In Progress)** | Water Tank Sensor Pre-Wiring | Port (`BAT`) & Starboard (`NST`) resistive tank senders installed via `BAT-HUB-WAGO` and `NST-HUB-WAGO`, routed via 4-core trunk to `NAV` ready for HALMET. |
| **Next (Planned)** | HALMET Commissioning at `NAV` | Mount `NAV-GW-HALMET` on SeaTalkng spur at `NAV`; terminate `CBL-TNK-NST-NAV` on `A1`/`A2` (10 mA CCS); add engine/bilge/I2C sensors. |

---

## 4. Adding a New Task

To add a new upgrade task (`tasks/NN-short-name.md`):
1. Assign the next sequential ID (`T03`, `T04`, ...) and add a row to Section 1
   above.
2. Include these sections in the task file:
   * Metadata block (ID, Status, Zones, Dependencies, References)
   * Objective & Context
   * Wiring Schema (Mermaid flowchart using the Section 2 naming convention)
   * Component & Cable Label Schedules (tables)
   * Execution & Verification Checklist (`- [ ]` checkboxes)
3. For any task that adds wiring or hardware components, generate a matching
   printable label sheet (`tasks/NN-short-name-labels.html`) with:
   * Consistent monospace font, monochrome B&W styling (use `⚠` instead of
     color for warning tags), and rectangular cut frames
   * IDs/names only on every label (no descriptions — refer to the `.md` task
     file for full details)
   * Multiple instances of each component, hub/slot, warning, and cable label
   * Two cable label formats: small-font inline (along cable) and large-font
     perpendicular wrap/flag stickers
4. Keep all markdown lines under 80 characters
   (`./scripts/format_markdown.py`).
5. Update the Evolution Log in Section 3 once a task reaches `Completed`.
