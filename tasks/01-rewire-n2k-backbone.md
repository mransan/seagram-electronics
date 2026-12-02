# T01: Re-wire SeaTalkng / NMEA 2000 Backbone

* **Task ID:** `T01`
* **Status:** `In Progress`
* **Zones:** `NAV` (Nav Station & S2G), `POD` (Helm NavPod), `HLM` (Helm
  Coaming), `CMP` (Companionway Pod)
* **Dependencies:** None
* **Printable Labels:** [`01-rewire-n2k-backbone-labels.html`](
  01-rewire-n2k-backbone-labels.html)
* **References:**
  * [Raymarine E22158 Converter Kit](../parts/E22158.md)
  * [SeaTalk1 Protocol & Ground-Loop Isolation](../docs/seatalk1.md)
  * [NMEA 2000 Protocol & Termination Rules](../docs/nmea2000.md)
  * [Execution Tracker & Naming Convention](README.md)

---

## 1. Objective & Context

Seagram currently runs a minimal SeaTalkng network consisting solely of the
[Raymarine E22158](../parts/E22158.md) converter tucked behind the **eS97**
chartplotter inside the helm NavPod (`POD`) as a last-mile SeaTalk1-to-
SeaTalkng bridge (since the eS97 reads SeaTalkng only). This legacy layout has
two major drawbacks:

1. **No Ground-Loop / Dual-Power Protection:** Both the SeaTalkng power cable
   at the NavPod and the S2G course computer's SeaTalk1 bus share power/return
   paths without single-point power isolation.
2. **No Room for Expansion:** The cramped helm NavPod has poor environmental
   protection and no room to mount future N2K devices (such as
   [HALMET](../parts/HALMET.md) or Wi-Fi/USB gateways).

### Upgrade Goals
1. Relocate `E22158` from the NavPod to the **Nav Station (`NAV`)** as the
   protected central network hub.
2. Replace the legacy SeaTalk1 run between `NAV` and `POD` with a **9 m
   SeaTalkng backbone cable** (Raymarine `A06068`).
3. Install a **SeaTalkng T-piece** (Raymarine `A06028`) inside the NavPod for
   the `eS97` spur and relocate one **blue backbone terminator** to that
   T-piece.
4. Move the **SeaTalkng 12 V power spur** from `POD` to `NAV` so it becomes the
   **single power source** for the combined SeaTalkng + Nav Station SeaTalk1
   network.
5. Bridge `E22158` into the existing **Nav Station SeaTalk1 distribution
   block** (`NAV-HUB-ST1`) and **disconnect the Red (+12V) conductor** on the
   S2G SeaTalk1 Output #2 cable to eliminate dual-power and ground-loop paths.

---

## 2. Wiring Architecture (Before vs. After)

### 2.1 Before (Legacy Layout)

```mermaid
flowchart LR
    subgraph NAV["NAV: Nav Station"]
        S2G["S2G Course Computer\n(ST1 Out1 + Out2 Powered)"]
        ST1_HUB["SeaTalk1 Dist. Block"]
        GPS["Raymarine GPS (2006)"]
        S2G -->|"ST1 Out2 (Red/Yel/Blk - Dual Power Risk)"| ST1_HUB
        GPS -->|"ST1"| ST1_HUB
    end

    subgraph CMP["CMP: Companionway Pod"]
        ST60["ST60 Depth/Wind/Speed\n(Daisy-Chained)"]
    end

    subgraph HLM["HLM: Helm Coaming (Stbd)"]
        ST6001_OLD["ST6001+ Control Head\n(by Engine Panel)"]
    end

    subgraph POD["POD: Helm NavPod"]
        E22158_OLD["E22158 Converter\n(2x Terminators + Power)"]
        ES97_OLD["Raymarine eS97 MFD"]
        E22158_OLD -->|"STng Spur"| ES97_OLD
    end

    S2G -->|"ST1 Out1 (Red/Yel/Blk)"| ST6001_OLD
    ST60 -->|"ST1"| ST1_HUB
    ST1_HUB -->|"Long Legacy ST1 Run"| E22158_OLD
```

### 2.2 After (Target Re-Wired Architecture with Labels)

```mermaid
flowchart TD
    subgraph POD["POD: Helm NavPod"]
        POD_TRM["POD-TRM-STNG\nBlue Terminator #2"]
        POD_TEE["POD-TEE-STNG\nRaymarine A06028 T-Piece"]
        POD_MFD["POD-MFD-ES97\nRaymarine eS97 MFD"]

        POD_TRM ---|"Blue Backbone"| POD_TEE
        POD_TEE -->|"CBL-STNG-POD-ES97\n(White Spur)"| POD_MFD
    end

    subgraph NAV["NAV: Nav Station (Central Hub)"]
        NAV_TRM["NAV-TRM-STNG\nBlue Terminator #1"]
        NAV_CVT["NAV-CVT-E22158\nRaymarine E22158 Converter\n(W2 Open for Future HALMET)"]
        NAV_PWR["NAV-PWR-STNG\n12V DC Panel (5A Fuse)\nSingle Network Power Source"]
        NAV_HUB["NAV-HUB-ST1\nSeaTalk1 Distribution Block"]
        NAV_GPS["NAV-GPS-RAY06\nRaymarine GPS (2006)"]
        NAV_AP["NAV-AP-S2G\nRaymarine SmartPilot S2G\n(ST1 Out1 & Out2)"]

        NAV_TRM ---|"Blue Backbone"| NAV_CVT
        NAV_PWR -->|"CBL-STNG-PWR-NAV\n(White Spur W1)"| NAV_CVT
        NAV_CVT <-->|"CBL-ST1-NAV-E22158\n(Yellow Spur: Red/Yel/Blk)"| NAV_HUB
        NAV_HUB <-->|"CBL-ST1-NAV-GPS\n(Red/Yel/Blk)"| NAV_GPS
        NAV_AP <-->|"CBL-ST1-S2G2-HUB\nST1 Out2: Yel + Blk ONLY\n(RED +12V DISCONNECTED)"| NAV_HUB
    end

    subgraph CMP["CMP: Companionway Pod"]
        CMP_INS["CMP-INS-ST60\nST60 Depth / Wind / Speed\n(Daisy-Chained)"]
    end

    subgraph HLM["HLM: Helm Coaming (Stbd)"]
        HLM_CTL["HLM-CTL-ST6001\nST6001+ Autopilot Head\n(by Engine Panel)"]
    end

    NAV_CVT ===|"CBL-STNG-NAV-POD\n9m STng Backbone (A06068)"| POD_TEE
    NAV_HUB <-->|"CBL-ST1-NAV-CMP\n(Red/Yel/Blk)"| CMP_INS
    NAV_AP <-->|"CBL-ST1-S2G1-HLM\nST1 Out1: Red + Yel + Blk\n(Powered by S2G)"| HLM_CTL
```

---

## 3. Component & Label Schedule

Print labels from [`01-rewire-n2k-backbone-labels.html`](
01-rewire-n2k-backbone-labels.html) and affix the **Label ID** to each
device/connector block:

| Label ID | Part / Model | Location | Role / Notes |
| :--- | :--- | :--- | :--- |
| `NAV-CVT-E22158` | Raymarine E22158 Converter | `NAV` | Relocated from `POD`. Ports: B1=`NAV-TRM-STNG`, B2=`CBL-STNG-NAV-POD`, W1=`CBL-STNG-PWR-NAV`, W2=Spare (blanking plug), Y1=`CBL-ST1-NAV-E22158`. |
| `NAV-TRM-STNG` | Raymarine SeaTalkng Terminator (Blue) | `NAV` | 120 Ω termination at Nav Station end of backbone (E22158 Port B1). |
| `NAV-PWR-STNG` | DC Panel Breaker + 5 A Fuse | `NAV` | Single 12 V power source for SeaTalkng + Nav Station SeaTalk1 bus. |
| `NAV-HUB-ST1` | Existing SeaTalk1 Distribution Block | `NAV` | Aggregates `CBL-ST1-NAV-E22158`, `CBL-ST1-NAV-CMP`, `CBL-ST1-NAV-GPS`, and `CBL-ST1-S2G2-HUB`. |
| `NAV-GPS-RAY06` | Raymarine GPS (2006) | `NAV` | Original boat GPS receiver wired into `NAV-HUB-ST1`. |
| `NAV-AP-S2G` | Raymarine SmartPilot S2G | `NAV` | Course computer located at Nav Station. ST1 Out1 keeps Red/Yel/Blk; ST1 Out2 disconnects Red (+12V). |
| `POD-TEE-STNG` | Raymarine `A06028` SeaTalkng T-Piece | `POD` | New T-connector in helm NavPod linking backbone, `eS97` spur, and terminator #2. |
| `POD-TRM-STNG` | Raymarine SeaTalkng Terminator (Blue) | `POD` | Relocated from E22158 to NavPod end of backbone (`POD-TEE-STNG`). |
| `POD-MFD-ES97` | Raymarine eS97 Chartplotter | `POD` | Connected via white SeaTalkng spur to `POD-TEE-STNG` (has its own separate MFD power feed). |
| `CMP-INS-ST60` | Raymarine ST60 Depth / Wind / Speed | `CMP` | Three daisy-chained displays in overhead companionway pod returning a single ST1 lead to `NAV-HUB-ST1`. |
| `HLM-CTL-ST6001` | Raymarine ST6001+ Control Head | `HLM` | Mounted on starboard cockpit coaming by helm/engine panel; wired on S2G ST1 Out1 keeping Red (+12V) from S2G. |

---

## 4. Cable & Label Schedule

Label **both ends** of every cable with its `Cable ID` using either the small
inline label or perpendicular wrap/flag sticker from
[`01-rewire-n2k-backbone-labels.html`](01-rewire-n2k-backbone-labels.html):

| Cable ID | Cable Type / Part | From -> To | Power / Conductor Rules |
| :--- | :--- | :--- | :--- |
| `CBL-STNG-NAV-POD` | 9 m SeaTalkng Backbone (`A06068`, Blue) | `NAV-CVT-E22158` (B2) -> `POD-TEE-STNG` | Replaces old Nav-to-NavPod ST1 cable. Carries CAN_H/L, +12V, 0V, Shield. |
| `CBL-STNG-PWR-NAV` | SeaTalkng Power Spur (Red/Black + Shield) | `NAV-PWR-STNG` (5 A) -> `NAV-CVT-E22158` (W1) | Relocated from `POD`. Sole +12V feed for STng + `NAV-HUB-ST1`. |
| `CBL-STNG-POD-ES97` | SeaTalkng White Spur Cable | `POD-TEE-STNG` -> `POD-MFD-ES97` | Standard N2K spur (< 6 m). |
| `CBL-ST1-NAV-E22158` | E22158 Yellow ST1 Spur (400 mm `A06047`) | `NAV-CVT-E22158` (Y1) -> `NAV-HUB-ST1` | All 3 wires connected (Red supplies +12V to `NAV-HUB-ST1`). |
| `CBL-ST1-NAV-CMP` | Legacy 3-core SeaTalk1 Cable | `NAV-HUB-ST1` -> `CMP-INS-ST60` | All 3 wires connected (powered from `NAV-CVT-E22158`). |
| `CBL-ST1-NAV-GPS` | Legacy 3-core SeaTalk1 Cable | `NAV-HUB-ST1` -> `NAV-GPS-RAY06` | All 3 wires connected (powered from `NAV-CVT-E22158`). |
| `CBL-ST1-S2G2-HUB` | Legacy 3-core SeaTalk1 Cable | `NAV-AP-S2G` (ST1 Out2) -> `NAV-HUB-ST1` | **RED (+12V) DISCONNECTED & INSULATED** at `NAV-AP-S2G` Out2 terminal. Keep **Yellow (Data)** & **Screen/Black (0V)** connected. Tag wire `NO +12V / ISOLATED`. |
| `CBL-ST1-S2G1-HLM` | Legacy 3-core SeaTalk1 Cable | `NAV-AP-S2G` (ST1 Out1) -> `HLM-CTL-ST6001` | Unchanged: all 3 wires connected (ST6001+ at helm coaming remains powered by S2G). |

---

## 5. Electrical Safety & Power Budget Checks

> [!IMPORTANT] **Single Power Source & S2G Red-Wire Isolation:** Disconnecting
> the Red (+12V) conductor on `CBL-ST1-S2G2-HUB` at the S2G ST1 Output #2
> terminal ensures `NAV-PWR-STNG` is the sole +12V power source for the
> SeaTalkng backbone and `NAV-HUB-ST1` devices (`CMP-INS-ST60` displays + `2006
> GPS`), while `HLM-CTL-ST6001` on S2G ST1 Output #1 stays independently
> powered by the S2G. Keep Yellow (Data) and Black/Screen (Ground) connected on
> `CBL-ST1-S2G2-HUB` so heading, rudder, and autopilot datagrams bridge cleanly
> across `NAV-CVT-E22158`.

### E22158 Yellow Spur Current Pass-Through Budget
Per [parts/E22158.md](../parts/E22158.md), the E22158 yellow SeaTalk1 port is
rated for a **maximum of 950 mA** pass-through current:
* 3x ST60 displays (`CMP-INS-ST60`: Depth, Wind, Speed): ~45–150 mA each
  (backlights max) = **~450 mA peak**
* Raymarine 2006 GPS receiver: **~50–100 mA**
* S2G Output #2 (Red disconnected): **0 mA** (data reference only)
* **Estimated Total:** **~500–550 mA peak**, safely under the **950 mA** limit.

---

## 6. Execution & Verification Checklist

### Mechanical & Cabling
- [ ] De-energize instruments, chartplotter, and autopilot breakers at the DC
  panel.
- [ ] Disconnect `E22158`, power spur, and terminators inside the helm NavPod
  (`POD`).
- [ ] Mount `NAV-CVT-E22158` securely at the Nav Station (`NAV`) adjacent to
  `NAV-HUB-ST1` with clearance for future SeaTalkng/HALMET expansion.
- [ ] Remove legacy Nav-to-NavPod SeaTalk1 cable and pull the 9 m SeaTalkng
  backbone (`CBL-STNG-NAV-POD`, `A06068`) between `NAV` and `POD`.
- [ ] Install `POD-TEE-STNG` (`A06028`) in the NavPod; attach
  `CBL-STNG-NAV-POD`, `CBL-STNG-POD-ES97` (to `POD-MFD-ES97`), and
  `POD-TRM-STNG`.
- [ ] Attach `NAV-TRM-STNG` (Port B1), `CBL-STNG-NAV-POD` (Port B2), and a
  black blanking plug on unused Port W2 of `NAV-CVT-E22158`.
- [ ] Wire `CBL-STNG-PWR-NAV` to a dedicated 5 A fused circuit (`NAV-PWR-STNG`)
  at the Nav Station DC panel and plug into `NAV-CVT-E22158` (Port W1).
- [ ] Plug `CBL-ST1-NAV-E22158` into `NAV-CVT-E22158` (Port Y1) and terminate
  at `NAV-HUB-ST1`.
- [ ] At `NAV-AP-S2G` SeaTalk1 Output #2 (`CBL-ST1-S2G2-HUB`), remove the **Red
  (+12V)** wire from the screw terminal, insulate with adhesive heat-shrink,
  label `NO +12V / ISOLATED`, and verify Yellow + Screen remain tight.
- [ ] Confirm `CBL-ST1-S2G1-HLM` on S2G ST1 Output #1 retains Red, Yellow, and
  Screen connected to `HLM-CTL-ST6001`.
- [ ] Print [`01-rewire-n2k-backbone-labels.html`](
  01-rewire-n2k-backbone-labels.html) and label both ends of all cables and all
  component blocks per Sections 3 & 4.

### Power-Off & Power-On Verification
- [ ] **CAN Termination Check (Power OFF):** Measure resistance between `CAN_H`
  and `CAN_L` on the SeaTalkng backbone; confirm **~60 Ω** (two 120 Ω
  terminators in parallel).
- [ ] **Red-Wire Isolation Check (Power OFF):** Confirm open circuit (no
  continuity) between S2G ST1 Out2 `+12V` terminal and `NAV-HUB-ST1` Red rail.
- [ ] **Single-Power Isolation Test:** Turn ON `NAV-PWR-STNG` (leave S2G
  breaker OFF). Confirm `NAV-CVT-E22158` LED illuminates, `CMP-INS-ST60`
  displays and `NAV-GPS-RAY06` power up, and `HLM-CTL-ST6001` stays OFF.
- [ ] **Autopilot Power Test:** Turn ON S2G breaker (leave `NAV-PWR-STNG` OFF).
  Confirm `HLM-CTL-ST6001` powers up while `CMP-INS-ST60` and `NAV-CVT-E22158`
  remain OFF (proving zero back-feed).
- [ ] **Full Network Data Test:** Turn ON all breakers (`NAV-PWR-STNG`, S2G,
  `eS97`). Verify on `POD-MFD-ES97`:
  - [ ] Depth, Wind, and Speed readings from `CMP-INS-ST60`
  - [ ] GPS fix from `NAV-GPS-RAY06`
  - [ ] Heading / Rudder / Autopilot status from `NAV-AP-S2G`
  - [ ] No `STLINK FAIL` or `NO DATA` alarms on `ST60` or `ST6001+`
- [ ] Update status in [`tasks/README.md`](README.md) to `Completed`.
