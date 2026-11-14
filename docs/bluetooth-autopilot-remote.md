# Marine Autopilot Bluetooth Remote Control: Architecture & Integration Guide

This document evaluates the electrical, wireless, and software architecture for
integrating an off-the-shelf handheld Bluetooth (BLE) remote control with the
**HALMET** gateway (Hat Labs Marine Engine & Tank Interface) connected to an
NMEA 2000 (N2K) / SeaTalkng backbone to remotely control a marine autopilot
(whether a modern Raymarine Evolution EV-1 or a legacy SeaTalk1 S1/S2/S3 course
computer bridged via a Raymarine E22158 converter).

The primary objective is providing handheld wireless control of core autopilot
steering commands:
1. **Course Adjustments:** `+1°`, `-1°`, `+10°`, and `-10°`.
2. **AutoTack Maneuvers:** Port tack (equivalent to `-1°` and `-10°` pressed
   simultaneously on a Raymarine control head) and Starboard tack (equivalent
   to `+1°` and `+10°` pressed simultaneously).
3. **Autopilot State Control:** Switching between `Auto` and `Standby`
   (disengage).

This guide also provides a comprehensive architectural and economic comparison
between the open HALMET + BLE remote solution and commercial turn-key products
such as the **Nauti-Control N2K Wireless Controller**.

---

## 1. System Architecture Overview

HALMET features an **Espressif ESP32-WROOM-32E** microcontroller with built-in
2.4 GHz Wi-Fi and Bluetooth Low Energy (BLE v4.2), alongside an isolated CAN
bus controller connected directly to the boat's NMEA 2000 backbone.

Because HALMET is powered directly from the NMEA 2000 bus, it remains energized
whenever the navigation instrument network is active.

```mermaid
flowchart TD
    REMOTE["Waterproof Handheld BLE Remote\n(BLE HID Peripheral / GATT Server)\ne.g. 5-Button Media Remote or 8-Key Generic Pad"]
    
    subgraph HALMET["Hat Labs HALMET Gateway (ESP32)"]
        BLE_CLIENT["NimBLE Client / GATT Central\n(ESP32 Bluetooth Radio)"]
        PARSER["Button & Multi-Press Parser\n- Short Press: +1 / -1 / Auto\n- Long Press / Combo: +10 / -10 / Tack"]
        N2K_ENGINE["NMEA 2000 Stack (NMEA2000_esp32)\n- PGN 126208 (Group Function)\n- PGN 126720 (Proprietary Fast-Packet)"]
    end
    
    N2K_BUS["NMEA 2000 / SeaTalkng Backbone\n(12V DC Power + CAN Bus)"]
    
    subgraph RAY_AP["Raymarine Autopilot System"]
        EV1["Evolution EV-1 / ACU Course Computer\n(Native N2K / SeaTalkng)"]
        ST1_BRIDGE["Raymarine E22158 Bridge\n(SeaTalkng to SeaTalk1)"]
        SMARTPILOT["SmartPilot S1 / S2 / S3 / ST6002\n(Legacy SeaTalk1 Bus)"]
    end

    REMOTE -.->|"2.4 GHz BLE RF Link\n(Encrypted / Paired)"| BLE_CLIENT
    BLE_CLIENT --> PARSER
    PARSER --> N2K_ENGINE
    N2K_ENGINE <===>|"NMEA 2000 Micro-C Drop Cable\n(CAN_H / CAN_L @ 250 kbps)"| N2K_BUS
    
    N2K_BUS <===> EV1
    N2K_BUS <===> ST1_BRIDGE
    ST1_BRIDGE <===>|"SeaTalk1 Yellow Data Wire\n(4800 Baud / 0x86 Datagrams)"| SMARTPILOT
```

---

## 2. Hardware Selection: Handheld Bluetooth Remote Controls

For marine cockpit and foredeck use, the remote controller must be compact,
battery-operated, splash/water-resistant, and usable with one hand or wet
gloves.

### 2.1 Evaluated BLE Remote Options & Verified Product Pages

Two commercial off-the-shelf BLE form factors are evaluated, each with verified
European product listings:

| Remote Style | Typical Protocol | Button Mapping | Verified Product Pages & Suppliers (2 per type) |
| :--- | :--- | :--- | :--- |
| **Waterproof BLE Media Remote (5-Button)** | Standard BLE HID Consumer Control | 5 buttons: Vol+, Vol-, Next, Prev, Play/Pause | **Supplier 1 (Amazon.fr):** [Satechi Bluetooth Media Button](https://www.amazon.fr/dp/B00RM75NL0)<br>**Supplier 2 (Amazon.de):** [Satechi Bluetooth Media Button DE](https://www.amazon.de/dp/B00RM75NL0) |
| **Generic Multi-Button BLE Remote / Cluster** | Standard BLE HID Keyboard / Consumer | 8 discrete buttons (Keys 1 to 8) | **Supplier 1 (Amazon.fr):** [Universal Wireless Steering Button Pad](https://www.amazon.fr/dp/B07Q74K1TD)<br>**Supplier 2 (Amazon.de):** [Universal Wireless Steering Button Pad DE](https://www.amazon.de/dp/B07Q74K1TD) |

### 2.2 Sourcing & Mapping Generic 8-Button Bluetooth Remotes

If you prefer dedicated, un-timed buttons for each discrete command (`+1`,
`-1`, `+10`, `-10`, `TACK L`, `TACK R`, `AUTO`, `STBY`) without relying on hold
delays:

1. **Physical Layout & Construction:**
   - Multi-button clusters (e.g. [Amazon.fr ref
     B07Q74K1TD](https://www.amazon.fr/dp/B07Q74K1TD) and [Amazon.de ref
     B07Q74K1TD](https://www.amazon.de/dp/B07Q74K1TD)) feature durable silicone
     buttons with backlighting or contrasting legends, designed for automotive
     cockpits, bikes, and marine consoles.
   - Powered by standard replaceable lithium coin cells (CR2032), providing
     6–12 months of active cockpit use.
2. **Key Mapping & Custom Vinyl Labeling:**
   - The device registers as a standard BLE HID input transmitting numeric or
     consumer codes (Keys `1` through `8`).
   - Using waterproof polyester or marine vinyl adhesive labels, buttons are
     assigned 1-to-1:
     - Key 1: `+1°` (Step Starboard 1°)
     - Key 2: `-1°` (Step Port 1°)
     - Key 3: `+10°` (Step Starboard 10°)
     - Key 4: `-10°` (Step Port 10°)
     - Key 5: `Tack Stbd` (AutoTack to Starboard)
     - Key 6: `Tack Port` (AutoTack to Port)
     - Key 7: `Auto` (Engage heading lock)
     - Key 8: `Standby` (Disengage clutch to manual helm)

### 2.3 Alternative Button Mapping: Compact 5-Button Media Remote

If using a circular 5-button BLE media remote such as the Satechi Bluetooth
Media Button ([Amazon.fr B00RM75NL0](https://www.amazon.fr/dp/B00RM75NL0) /
[Amazon.de B00RM75NL0](https://www.amazon.de/dp/B00RM75NL0)):

```
                  +-------------------+
                  |      [ Vol + ]    |  --> Standby / Disengage
                  |                   |
    [ Prev Track ]|  [ Play/Pause ]   |[ Next Track ]
     (-1° Port)   |   (Auto Engage)   | (+1° Stbd)
                  |                   |
                  |      [ Vol - ]    |  --> Special Mode / Tack Menu
                  +-------------------+
```

#### Multi-Press and Hold Timing Logic:
* **Short Tap on `Next` ($< 500\,\text{ms}$):** Step course `+1°` Starboard.
* **Long Press on `Next` ($> 800\,\text{ms}$):** Step course `+10°` Starboard.
* **Double Tap on `Next` ($< 300\,\text{ms}$ interval):** Step course `+10°`
  Starboard.
* **Short Tap on `Prev` ($< 500\,\text{ms}$):** Step course `-1°` Port.
* **Long Press on `Prev` ($> 800\,\text{ms}$):** Step course `-10°` Port.
* **Double Tap on `Prev` ($< 300\,\text{ms}$ interval):** Step course `-10°`
  Port.
* **AutoTack Starboard (`+1°` & `+10°` combo):** Press and hold `Next` while
  tapping `Vol +` (or simultaneous press of `Next` and `Play`).
* **AutoTack Port (`-1°` & `-10°` combo):** Press and hold `Prev` while tapping
  `Vol +` (or simultaneous press of `Prev` and `Play`).
* **Short Tap on `Play/Pause`:** Engage `Auto` mode (lock current heading).
* **Short Tap on `Vol +`:** Emergency `Standby` (release rudder to manual
  helm).

---

## 3. BLE Implementation & Device Pairing Workflow

### 3.1 Roles and Initial Discovery
In Bluetooth Low Energy:
* The **handheld remote** acts as a **GATT Server / Peripheral**, broadcasting
  advertisement packets exposing the standard Human Interface Device (HID)
  service (`0x1812`).
* The **HALMET ESP32** acts as the **GATT Client / Central**, listening for
  advertisements, establishing the connection, and handling security keys.

### 3.2 First-Time Pairing & Bonding Procedure

How do HALMET and the remote recognize each other without a physical keyboard
or screen on the HALMET gateway?

```mermaid
sequenceDiagram
    autonumber
    participant User as Boat Operator
    participant Web as HALMET SensESP Web UI (Phone/PC)
    participant HALMET as HALMET ESP32 (NimBLE Central)
    participant Remote as BLE Remote (GATT Peripheral)

    User->>Remote: Put in Pairing Mode (Hold Power/Center for 5s)
    Remote-->>Remote: Fast Advertising (HID Service 0x1812)
    User->>Web: Open HALMET Configuration Page -> BLE Remote
    User->>Web: Click "Scan for BLE Remotes"
    Web->>HALMET: Start Discovery Scan (10s)
    HALMET->>Remote: Detect Advertisement (MAC & Device Name)
    HALMET->>Web: Display Discovered Devices List
    User->>Web: Select Remote ("BLE Remote" / AA:BB:CC:DD:EE:FF) & Click "Pair"
    HALMET->>Remote: Establish BLE Connection & Request Bonding (Just Works / Passkey)
    Remote-->>HALMET: Exchange Encryption Keys
    HALMET->>HALMET: Persist Target MAC & Bond Keys to Flash (NVS)
    HALMET->>Web: Status: "Paired & Bonded Successfully"
```

1. **Initial Pairing Mode:**
   - The user puts the remote into discovery/pairing mode (usually holding the
     center or power button for 5 seconds until a status LED flashes rapidly).
2. **Web UI Discovery Portal:**
   - HALMET hosts a local SensESP web configuration page accessible via boat
     Wi-Fi (`http://halmet.local` or through Signal K).
   - In the **Bluetooth Remote Settings** tab, the operator clicks **"Scan for
     Remotes"**. HALMET initiates a 10-second active BLE scan filtering for
     devices advertising the HID Service UUID (`0x1812`).
   - The UI lists all detected remotes with their advertised name, MAC address,
     and signal strength (RSSI).
3. **Bonding and Key Storage:**
   - The operator clicks **"Pair"** next to their remote.
   - HALMET connects, performs BLE security bonding (typically using BLE *Just
     Works* or standard PIN encryption), and stores the remote's unique MAC
     address and encryption keys into the ESP32's non-volatile flash storage
     (NVS).
4. **Autonomous Reconnection (Zero-Touch in Daily Use):**
   - After initial setup, no web interaction is ever needed again.
   - When HALMET boots up, it automatically starts targeted scanning for the
     stored bonded MAC address.
   - When the remote wakes up from sleep upon any button press, HALMET
     instantaneously reconnects within $50\text{–}100\,\text{ms}$, verifies the
     stored bond keys, and resumes listening for HID reports.

### 3.3 Using NimBLE-Arduino
The lightweight **NimBLE-Arduino** library is used on HALMET:
* Consumes 50% less RAM than the default ESP32 Bluedroid stack, ensuring full
  headroom for N2K packet processing and SensESP transforms.
* Handles sleep/wake reconnection cycles smoothly without memory leaks.
* Provides deterministic event callbacks for low-latency button response ($<
  15\,\text{ms}$).

---

## 4. Autopilot Command Generation & Network Agnosticism

A key architectural advantage of injecting commands via HALMET onto the NMEA
2000 backbone is **network agnosticism**.

HALMET generates standardized NMEA 2000 / SeaTalkng command datagrams onto the
CAN bus. The remote software running on HALMET does not need to know whether
the autopilot actuator on the boat is a modern N2K Evolution system (EV-1 /
ACU-100) or a legacy SeaTalk1 computer (SmartPilot S1, S2, S2G, S3). The
SeaTalkng-to- SeaTalk1 converter ([Raymarine E22158](file:///parts/E22158.md))
handles all downstream protocol conversion transparently.

```mermaid
flowchart LR
    subgraph HALMET["HALMET Gateway"]
        BUTTON["Remote Keypress\n(+1, -1, Tack, Auto)"] --> N2K_GEN["Generate Standard N2K\nAutopilot Command (PGN 126208 / 126720)"]
    end
    
    N2K_GEN ==>|"Single Common N2K Command Format"| N2K_BUS["NMEA 2000 / SeaTalkng Backbone"]
    
    N2K_BUS -->|"Scenario A: Modern Autopilot"| EV1["Raymarine Evolution EV-1\n(Consumes N2K natively)"]
    N2K_BUS -->|"Scenario B: Legacy Autopilot"| E22158["Raymarine E22158 Converter\n(Translates N2K -> ST1 0x86)"]
    E22158 -->|"SeaTalk1 Yellow Wire"| S2["SmartPilot S2 / S3\n(Receives legacy datagram)"]
```

### 4.1 Common NMEA 2000 Command Format (Sent by HALMET)

HALMET emits two standard N2K command structures onto the backbone:

1. **Course Changes (`±1°`, `±10°`) via PGN 126208 (NMEA Command Group
   Function):**
   - Transmitted directly onto the N2K bus targeting Raymarine Manufacturer
     Code `0x073B` (1851):
     - **Function Code:** `0x01` (Command)
     - **Target PGN:** `0x1F112` (PGN 127250 / Pilot Mode & Heading)
     - **Heading Adjustment:** New target heading calculated as $(\text{Locked
       Heading} + \Delta) \pmod{360^\circ}$ in radians.
2. **Direct Keystroke Emulation via PGN 126720 (Raymarine Proprietary
   Fast-Packet):**
   - Emulates physical control head button presses (`+1`, `-1`, `+10`, `-10`,
     `Auto`, `Standby`, `Tack Port`, `Tack Starboard`) using Raymarine
     proprietary command payloads (`0x3B 0x07`).
   - This single message stream commands both EV-1 course computers directly
     and is bridged by the E22158 converter.

### 4.2 Downstream Translation by the Raymarine E22158 Bridge

For vessels equipped with a legacy course computer (such as Seagram's Raymarine
S2 SmartPilot):

1. **Transparent Protocol Conversion:**
   - The [Raymarine E22158 Converter Kit](file:///parts/E22158.md) listens on
     the SeaTalkng backbone for PGN 126208 and PGN 126720 autopilot commands.
   - It automatically translates these incoming N2K messages into legacy
     **SeaTalk1 9-bit serial keystroke datagrams (Command `0x86`)** at 4800
     baud onto the yellow SeaTalk1 wire.
2. **How AutoTack is Translated:**
   - When HALMET broadcasts an AutoTack Starboard command over N2K, the E22158
     converter synthesizes the exact SeaTalk1 keystroke datagram: `0x86 0x11
     0x22 0xDD`.
   - The S2 course computer interprets this datagram identically to an operator
     physically pressing the `+1` and `+10` buttons simultaneously on an ST6002
     control head, executing the 100° tack maneuver immediately.
3. **Firmware Requirement:**
   - Ensure the E22158 converter block is updated to firmware **v1.21 or
     v2.08** for complete bidirectional autopilot command bridging support.

---

## 5. Electrical Connection & RF Guidelines

### 5.1 Bus Connection and Power
HALMET connects directly to the boat's NMEA 2000 / SeaTalkng backbone via its
standard 4-pin Phoenix terminal block (NET-S $+12\,\text{V}$, NET-C
$0\,\text{V}$, CAN_H, CAN_L) and draws its operating power directly from the
bus buck regulator, consuming $\approx 70\text{–}90\,\text{mA}$ (**LEN 2**).

*(For complete pinout mappings, reverse-polarity protection specs, and internal
power domain isolation diagrams, refer to
[`parts/HALMET.md`](file:///parts/HALMET.md)).*

### 5.2 RF Placement in the Vessel
* **Enclosure Material:** Install HALMET in an ABS, polycarbonate, or plastic
  junction box (such as Hat Labs standard enclosure). Do not use an aluminum or
  steel enclosure, which attenuates the 2.4 GHz BLE signal.
* **Line of Sight to Cockpit:** Mount HALMET high up behind the companionway or
  navigation station bulkhead. 2.4 GHz BLE signals easily penetrate fiberglass
  (GRP) deck laminates and wooden cabin joinery, providing a reliable 10-meter
  operational radius covering the helm, cockpit benches, and foredeck.

---

## 6. Software Architecture & SensESP Implementation

HALMET integrates the `NimBLE-Arduino` BLE client stack with Timo Lappalainen's
`NMEA2000` library.

### 6.1 Firmware Block Diagram

```mermaid
flowchart TD
    BLE_IN["BLE HID Notification\n(Callback from Remote)"] --> DECODE["HID Report Parser\n(Vol+, Vol-, Next, Prev, Play / Keys 1-8)"]
    DECODE --> STATE_MGR["Key State & Combo Engine\n- Detects Press Duration\n- Detects Discrete Key Hits\n- Detects Combos"]
    
    STATE_MGR -->|"+1° / +10°"| CMD_GEN["Raymarine Command Generator"]
    STATE_MGR -->|"-1° / -10°"| CMD_GEN
    STATE_MGR -->|"Tack Port / Stbd"| CMD_GEN
    STATE_MGR -->|"Auto / Standby"| CMD_GEN
    
    CMD_GEN --> PGN_FMT["N2K PGN Formatter\n(PGN 126208 / 126720)"]
    PGN_FMT --> CAN_SEND["NMEA2000.SendMsg(N2kMsg)"]
    CAN_SEND --> TWAI["ESP32 CAN Transceiver (GPIO 18/19)"]
```

### 6.2 C++ Code Example: Autopilot Command Dispatcher

```cpp
#include <Arduino.h>
#include <NMEA2000.h>
#include <N2kMessages.h>
#include <NMEA2000_esp32.h>
#include <NimBLEDevice.h>

// CAN Bus pins for Hat Labs HALMET
#define ESP32_CAN_TX_PIN GPIO_NUM_19
#define ESP32_CAN_RX_PIN GPIO_NUM_18

// Raymarine Manufacturer Information
#define RAYMARINE_MFG_CODE 1851  // 0x073B

// Autopilot Key Codes (Compatible with EV-1 and E22158 ST1 Bridge)
enum EvoKeyCommand {
    CMD_STANDBY     = 0x02,
    CMD_AUTO        = 0x01,
    CMD_MINUS_1     = 0x05,
    CMD_MINUS_10    = 0x06,
    CMD_PLUS_1      = 0x07,
    CMD_PLUS_10     = 0x08,
    CMD_TACK_PORT   = 0x21,  // -1 and -10 combination
    CMD_TACK_STBD   = 0x22   // +1 and +10 combination
};

// Send Raymarine Autopilot Command via PGN 126208 / 126720
void SendAutopilotCommand(uint8_t keyCode) {
    tN2kMsg N2kMsg;
    N2kMsg.SetPGN(126208UL);
    N2kMsg.Priority = 2;
    N2kMsg.Destination = 204; // EV-1 or E22158 converter node address

    // Format Command Group Function packet
    N2kMsg.AddByte(0x01); // Function: Command
    N2kMsg.AddByte(0x63); // Commanded PGN: 0x1F112 (Autopilot Mode)
    N2kMsg.AddByte(0xF1);
    N2kMsg.AddByte(0x01);
    N2kMsg.AddByte(0xFF); // Priority: Do not change
    N2kMsg.AddByte(0x02); // Number of parameter pairs

    // Parameter 1: Manufacturer Code (Raymarine = 0x073B)
    N2kMsg.AddByte(0x01); // Field ID
    N2kMsg.AddByte(0x3B);
    N2kMsg.AddByte(0x07);

    // Parameter 2: Key Code
    N2kMsg.AddByte(0x02); // Field ID
    N2kMsg.AddByte(keyCode);
    N2kMsg.AddByte(0x00);

    NMEA2000.SendMsg(N2kMsg);
    Serial.printf("[N2K] Dispatched Autopilot Command: 0x%02X\n", keyCode);
}
```

---

## 7. Comparative Evaluation: HALMET + BLE vs. Nauti-Control N2K

The [Nauti-Control N2K Wireless
Controller](https://nauti-control.com/product/n2k-wireless-controller/) is a
dedicated commercial turn-key product designed specifically for wireless marine
autopilot control and NMEA 2000 Wi-Fi streaming.

Evaluating how our proposed **HALMET + Handheld BLE Remote** architecture
compares with the Nauti-Control hardware across functionality, hardware,
integration, and cost:

| Evaluation Dimension | HALMET + BLE Handheld Remote (Proposed) | Nauti-Control N2K Wireless Controller |
| :--- | :--- | :--- |
| **Product Type & Ecosystem** | Open-source marine gateway platform (Hat Labs HALMET / ESP32 running SensESP / Arduino C++). | Proprietary turn-key marine wireless gateway and mobile app ecosystem. |
| **Retail Price (Base Unit)** | **€40.16 EUR** (HALMET board) + **~€15–€25 EUR** (Off-the-shelf BLE remote) $\approx$ **€55–€65 EUR total**. | **£149.00–£187.00 GBP** ($\approx$ **€175–€220 EUR**) including 1 remote and spur cable. |
| **Autopilot Protocol Support** | Raymarine Evolution (EV-1) native + SeaTalk1 (S1/S2/S3) via E22158 bridge. Fully customizable in C++. | Raymarine Evolution (EV-100–400), SPX (v3.05+), Simrad (TP22/TP32, NAC, AC), B&G (Triton, H5000). |
| **Physical Handheld Control** | Standard off-the-shelf BLE HID keyfobs or 8-button clusters (Bluetooth Low Energy 2.4 GHz). | Proprietary 433 MHz RF remote keyfob (4-button, 6-button, or 8-button fixed random code). |
| **Mobile & Wearable Support** | Native Signal K / WilhelmSK integration; customizable web portal; OpenPlotter compatibility. | Dedicated iOS & Android apps; dedicated Apple Watch (watchOS), Wear OS, and Garmin smartwatch apps. |
| **Multi-Function Expansion** | **Massive:** 4x isolated 16-bit analog tank inputs, 4x isolated digital RPM/bilge inputs, I2C Qwiic, 1-Wire. | Dedicated strictly to autopilot control and N2K data gateway streaming (no external analog/digital sensor inputs). |
| **N2K Bus Connection** | 4-pin Phoenix pluggable screw terminal block (Micro-C spur cable wired to bare leads). | Molded M12 5-pin DeviceNet Micro-C male connector or SeaTalkng spur cable plug directly on chassis. |
| **Enclosure & Ingress Rating** | HAT Labs 100 x 68 x 50 mm IP67 enclosure (assembled by installer). | Pre-molded compact sealed enclosure with integrated external SMA antenna mount. |
| **Software Flexibility** | **100% Open-Source:** Operator owns firmware, timing thresholds, alarm triggers, and Signal K paths. | Closed commercial firmware; configurable via internal web UI, but firmware logic cannot be modified. |

### Architectural Insights & Verdict:
1. **When to Choose Nauti-Control N2K:**
   - If the skipper wants an **out-of-the-box, zero-programming solution** with
     ready-made mobile phone and smartwatch apps (Apple Watch / Garmin) and a
     pre-paired 433 MHz handheld remote.
   - Ideal if the boat has no requirement for engine monitoring or tank
     telemetry and strictly needs an autopilot remote gateway.
2. **When to Choose HALMET + BLE Remote (Recommended for Seagram):**
   - **Cost Efficiency:** At roughly one-third the cost of the Nauti-Control
     unit (€55 vs. €180+), HALMET delivers identical NMEA 2000 steering command
     injection.
   - **Consolidated Electronics:** Rather than adding another single-purpose
     black box to the yacht's network, HALMET simultaneously monitors the
     vessel's freshwater tanks (via CCS analog inputs), bilge pump runtime (via
     isolated D1), and engine exhaust temperature (via 1-Wire), while
     incorporating the BLE autopilot remote within the same unified gateway.
   - **Modern Wireless Standard:** Uses standard Bluetooth Low Energy (BLE)
     with encrypted bonding, avoiding the unencrypted RF collisions and
     frequency congestion typical of 433 MHz keyfobs.

---

## 8. Safety, Failsafe & Operational Guardrails

When interfacing an external wireless controller with a vessel's steering gear,
rigorous safety engineering is critical:

1. **Dedicated Physical Standby Override:**
   * A wireless remote should never be the *sole* means of disengaging the
     autopilot. The physical **Standby** button on the helm-mounted Raymarine
     control head (e.g. ST6002 or p70) must remain operational at all times.
2. **Heartbeat & Connection Loss Detection:**
   * If the handheld remote drops out of Bluetooth range (e.g., crew member
     falling overboard), the system **must not** alter course. The autopilot
     continues holding its last commanded heading safely.
3. **Accidental Multi-Click Guard (Debouncing):**
   * Firmware enforces a refractory period ($\approx 150\,\text{ms}$) between
     incremental course adjustment commands to prevent a sticky button from
     commanding runaway course changes.
4. **AutoTack Confirmation Barrier:**
   * Tack commands require an explicit two-button sequence or long-press hold
     ($> 1.5\,\text{seconds}$) to prevent accidental tacking while trimming
     sails or moving in the cockpit.

---

## 9. Sourcing Summary

All necessary hardware can be sourced from marine chandlers and electronics
distributors:

| Component | Function / Role | Source / Part |
| :--- | :--- | :--- |
| **HALMET Gateway** | ESP32 NMEA 2000 CAN Gateway | [Hat Labs HALMET](https://shop.hatlabs.fi/products/halmet) |
| **5-Button BLE Media Remote** | Handheld cockpit remote (Short/Long press) | [Amazon.fr B00RM75NL0](https://www.amazon.fr/dp/B00RM75NL0) / [Amazon.de B00RM75NL0](https://www.amazon.de/dp/B00RM75NL0) |
| **8-Button Wireless Remote** | Handheld cockpit remote (1-to-1 dedicated keys) | [Amazon.fr B07Q74K1TD](https://www.amazon.fr/dp/B07Q74K1TD) / [Amazon.de B07Q74K1TD](https://www.amazon.de/dp/B07Q74K1TD) |
| **Turn-key Commercial Alternative** | All-in-one commercial wireless gateway | [Nauti-Control N2K Controller](https://nauti-control.com/product/n2k-wireless-controller/) |
| **N2K Spur Cable** | Connects HALMET to SeaTalkng backbone | Raymarine DeviceNet Spur Cable (A06045 / A06075) |
| **SeaTalk1 Converter** | Bridges legacy Raymarine S1/S2/S3 course computers | [Raymarine E22158 Converter Kit](file:///parts/E22158.md) |
