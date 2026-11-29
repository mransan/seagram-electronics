# Marine Autopilot Wireless Remote Control: BLE & RF Architecture Guide

This document evaluates the wireless, electrical, and software architecture for
integrating an off-the-shelf handheld remote control with the **HALMET**
gateway (Hat Labs Marine Engine & Tank Interface) connected to an NMEA 2000
(N2K) / SeaTalkng backbone to control a marine autopilot (whether a modern
Raymarine Evolution EV-1 or a legacy SeaTalk1 S1/S2/S3 course computer bridged
via a Raymarine E22158 converter).

The primary objective is providing handheld wireless control of core autopilot
steering commands:
1. **Course Adjustments:** `+1°`, `-1°`, `+10°`, and `-10°`.
2. **AutoTack Maneuvers:** Port tack (equivalent to `-1°` and `-10°` pressed
   simultaneously on a Raymarine control head) and Starboard tack (equivalent
   to `+1°` and `+10°` pressed simultaneously).
3. **Autopilot State Control:** Switching between `Auto` and `Standby`
   (disengage).

In addition to Bluetooth Low Energy (BLE), this guide provides a deep-dive
technological comparison between **2.4 GHz BLE** and **433.92 MHz sub-GHz RF**
(including how to wire an RF receiver module directly to HALMET), as well as an
evaluation against commercial turn-key gateways such as the **Nauti-Control N2K
Wireless Controller**.

---

## 1. System Architecture Overview

HALMET is built around an **Espressif ESP32-WROOM-32E** microcontroller with
built-in 2.4 GHz Wi-Fi and Bluetooth Low Energy (BLE v4.2), an onboard CAN
transceiver connected to the NMEA 2000 backbone, and a 2x10 GPIO expansion
header capable of hosting an optional external 433.92 MHz RF receiver.

Because HALMET is powered directly from the NMEA 2000 bus, it remains energized
whenever the navigation instrument network is active.

```mermaid
flowchart TD
    REMOTE_BLE["Handheld BLE Remote\n(BLE HID Peripheral or BTHome Beacon)"]
    REMOTE_RF["Optional 433.92 MHz RF Keyfob\n(Waterproof 6- or 8-Button EV1527)"]

    subgraph HALMET["Hat Labs HALMET Gateway (ESP32)"]
        BLE_CLIENT["NimBLE Central / Scanner\n(ESP32 2.4 GHz Radio)"]
        RF_RX["External 433 MHz Superhet RX\n(Wired to 2x10 GPIO Header + RMT)"]
        PARSER["Button & Multi-Function Parser\n- Direct 1-to-1 Keys or\n- Multi-Tap / Hold / Shift State Machine"]
        N2K_ENGINE["NMEA 2000 Stack (NMEA2000_esp32)\n- PGN 126208 (Group Function)\n- PGN 126720 (Proprietary Fast-Packet)"]
    end

    N2K_BUS["NMEA 2000 / SeaTalkng Backbone\n(12V DC Power + CAN Bus)"]

    subgraph RAY_AP["Raymarine Autopilot System"]
        EV1["Evolution EV-1 / ACU Course Computer\n(Native N2K / SeaTalkng)"]
        ST1_BRIDGE["Raymarine E22158 Bridge\n(SeaTalkng to SeaTalk1)"]
        SMARTPILOT["SmartPilot S1 / S2 / S3 / ST6002\n(Legacy SeaTalk1 Bus)"]
    end

    REMOTE_BLE -.->|"2.4 GHz BLE Link"| BLE_CLIENT
    REMOTE_RF -.->|"433.92 MHz OOK/ASK"| RF_RX
    BLE_CLIENT --> PARSER
    RF_RX --> PARSER
    PARSER --> N2K_ENGINE
    N2K_ENGINE <===>|"NMEA 2000 Micro-C Drop Cable\n(CAN_H / CAN_L @ 250 kbps)"| N2K_BUS

    N2K_BUS <===> EV1
    N2K_BUS <===> ST1_BRIDGE
    ST1_BRIDGE <===>|"SeaTalk1 Yellow Data Wire\n(4800 Baud / 0x86 Datagrams)"| SMARTPILOT
```

---

## 2. Handheld Bluetooth Remote Availability & Multi-Function Mapping

For marine cockpit and foredeck use, a remote controller ideally needs to be
compact, battery-operated, splash/water-resistant, and usable with one hand or
wet gloves.

### 2.1 Market Reality: Generic 8-Button BLE Remotes

> [!IMPORTANT] **Market Verification Finding:** After verifying actual product
> pages across European electronics and marine retailers, **a generic, compact,
> waterproof 8-button Bluetooth (BLE) handheld remote control does not exist as
> a standard off-the-shelf consumer product.**

The consumer wireless remote market is sharply split by radio technology:
* **Bluetooth (BLE) handhelds** are overwhelmingly **5-button HID Media /
  Shutter remotes** (`Vol+`, `Vol-`, `Next`, `Prev`, `Play/Pause`) engineered
  for smartphones, or non-waterproof mini keyboards / smart-home buttons.
  Automotive "steering wheel Bluetooth button clusters" sold on marketplaces
  are likewise media remotes (or proprietary 433 MHz RF transmitters paired to
  a dedicated car-stereo wire receiver, not standard BLE HID).
* **Generic 6-button and 8-button handheld keyfobs** (numbered or unlabeled
  buttons suitable for marine vinyl stickers) are almost universally **433.92
  MHz RF (EV1527 / PT2262)** devices—not Bluetooth. (See Section 7 for the full
  RF vs. BLE deep dive and HALMET integration.)

#### Closest Verified Off-the-Shelf BLE Alternatives

The table below lists the closest real, verified BLE options currently
available in Europe, along with their exact environmental trade-offs:

| BLE Remote Category | Protocol & Buttons | Waterproof? | Verified Product Pages | Marine Assessment |
| :--- | :--- | :--- | :--- | :--- |
| **5-Button Rugged BLE Media Remote** | BLE HID Consumer Control (5 keys: Vol+, Vol-, Next, Prev, Play) | Splash / rain resistant (not submersible) | [Chubby Buttons 2 Official Page](https://www.chubbybuttons.io/products/chubbybuttons) | Oversized glove-friendly buttons; requires multi-function mapping (Section 2.2) to cover 8 autopilot commands. |
| **4-Button BLE BTHome Smart Remote** | BLE 4.2 **BTHome** encrypted advertisements (4 keys, 16 click events) | **No** (indoor plastic housing; needs waterproof pouch) | [Shelly Europe Official](https://www.shelly.com/products/shelly-blu-rc-button-4)<br>[Shellyparts.de (DE)](https://shellyparts.de/products/shelly-blu-rc-button-4) | Zero connection-wake delay (connectionless advertisements), AES-CCM encryption, 2-year CR2032 life, hardware single/double/triple/long-press detection. |
| **Pocket Multi-Button BLE Keyboard (16 Keys)** | BLE HID **Keyboard Mode** (`K-mode`, 16 remappable keys) | **No** (needs clear waterproof TPU pouch on deck) | [8BitDo Micro Official](https://www.8bitdo.com/micro/)<br>[8BitDo Store](https://shop.8bitdo.com/products/8bitdo-micro-bluetooth-gamepad) | 24.8 g pocket size; allows dedicated 1-to-1 keys for all 8 commands (relabelable with stickers) with zero hold/double-tap complexity. |

If a **purpose-built, rugged 6- or 8-button handheld** without a waterproof
pouch is a strict requirement, switching the receiver layer to **433.92 MHz
RF** (Section 7) unlocks standard off-the-shelf waterproof multi-button fobs
such as [Nauti-Control's 6-Button Waterproof 433 MHz Remote][nc-6btn] or
[Nauti-Control's 8-Button 433 MHz Remote][nc-8btn].

[nc-6btn]:
https://nauti-control.com/product/6-button-waterproof-wireless-remote-custom-program-for-wireless-st/
[nc-8btn]:
https://nauti-control.com/product/8-button-433mhz-remote-custom-program-for-st-wireless/

---

### 2.2 Methodologies for Mapping One Button to Multiple Functions over BLE

When using a remote with fewer physical buttons than autopilot commands (e.g.,
4 or 5 buttons controlling 8 functions), the firmware must multiplex multiple
actions per button. Whether a given technique works depends on **how the BLE
remote reports button events**:

* **BLE HID Remotes (GATT Service `0x1812`, Report Characteristic `0x2A4D`):**
  Standard HID devices transmit a **Key-Down (Make)** notification when pressed
  and a **Key-Up (Break)** notification (`0x00`) when released. However,
  low-cost consumer media remotes frequently include internal firmware
  behaviors that alter or intercept raw Make/Break reports (such as firing a
  quick Make+Break pulse only on release, hijacking long holds for
  power-off/pairing or voice assistants, or encoding only one key at a time).
* **BLE BTHome Remotes (e.g., Shelly BLU RC Button 4):** Do not use GATT HID
  connections; instead, the remote's own microcontroller classifies single,
  double, triple, and long presses locally and broadcasts the classified event
  code inside an encrypted BLE advertisement packet.

The five primary multi-function methodologies compare as follows:

| Methodology | Detection Mechanism | Feasible over BLE? | Latency & Reliability Trade-Offs |
| :--- | :--- | :--- | :--- |
| **1. Short Press vs. Long Press (Hold Duration)** | Measure $\Delta t = t_{\text{up}} - t_{\text{down}}$ between HID Make/Break reports (or fire when hold timer exceeds threshold, e.g., $800\,\text{ms}$). | **Conditional.** Requires distinct Make and Break HID reports *and* no internal remote firmware interception (e.g., holding Play/Pause for 3 s often triggers sleep/re-pairing). Native on BTHome remotes. | Short-press action is delayed until button release; risk of triggering the remote's built-in pairing or power-off mode if held too long. |
| **2. Multi-Tap (Single / Double / Triple Tap)** | On release, start a short disambiguation window ($250\text{–}350\,\text{ms}$) and count consecutive taps of the same key before dispatching. | **Yes (High Compatibility).** Works even on remotes that emit only momentary Make+Break pulses or hijack long holds. Native on BTHome remotes. | Adds fixed $250\text{–}350\,\text{ms}$ latency to every single tap; if the BLE remote was asleep, wake-up latency can drop the first tap of a double-tap. |
| **3. Simultaneous Multi-Key Chords (Key A + Key B)** | Detect two keys held simultaneously (mirrors Raymarine's native `-1` + `-10` AutoTack chord). | **Hardware-Dependent.** Works *only* if the remote's HID Report Descriptor supports bitmask Consumer Control or multi-key Keyboard rollover. Many 1-byte media fobs ignore a second key while one is held. | Zero added latency on primary taps and strong protection against accidental activation, but must be verified per remote model. |
| **4. Sequential Prefix / Modal Shift (Modifier $\to$ Key)** | Pressing a designated Shift/Mode key arms a timed secondary state on HALMET (e.g., 2–3 s window); the *next* single press runs the alternate command, then automatically disarms. | **Yes (100% Universal).** Works on every BLE HID and BTHome remote regardless of Make/Break quirks, long-press hijacking, or rollover limits. | Zero latency on primary commands; provides an intentional two-step safety barrier for high-impact maneuvers (e.g., AutoTack). Best paired with audible feedback (buzzer). |
| **5. Hold-to-Repeat (Continuous Stepping)** | Emit repeated course steps at a fixed cadence while Key-Down remains asserted. | **Conditional & Risky.** Requires clean Make/Break reporting; vulnerable to a **"stuck key"** hazard if RF fade or a BLE disconnect drops the Key-Up packet. | **Not recommended** without a strict server-side hold watchdog timeout and automatic abort on BLE disconnect. |

#### Architectural Recommendation for Multi-Function Mapping
* **Safest Universal Combination for BLE HID Remotes:** Use **direct single
  presses** for primary course adjustments and emergency Standby, combined with
  **Sequential Prefix / Modal Shift** (or **Double Tap**) for secondary
  commands and AutoTack. Avoid relying on long presses on cheap media remotes
  until bench-testing confirms the remote does not hijack held buttons for
  Bluetooth re-pairing or power-off.
* **Best Low-Effort Multi-Click Hardware:** A **BTHome** remote (like the
  Shelly BLU RC Button 4) offloads short/double/triple/long-press timing to the
  remote's own firmware, eliminating BLE wake-up timing distortion completely.

---

## 3. BLE Implementation & Device Pairing Workflow

### 3.1 Roles and Verified Technical Stack

In Bluetooth Low Energy (for standard HID remotes):
* The **handheld remote** acts as a **GATT Server / Peripheral**, advertising
  the Human Interface Device (HID) service UUID `0x1812` and exposing Input
  Report characteristics (`0x2A4D`).
* The **HALMET ESP32** acts as a **GATT Client / Central** using
  [**NimBLE-Arduino**](https://github.com/h2zero/NimBLE-Arduino) (see the
  [NimBLE-Arduino New User Guide][nimble-guide] and the working HID central
  reference implementation [`esp32beans/BLE_HID_Client`][ble-hid-client]).

[nimble-guide]:
https://github.com/h2zero/NimBLE-Arduino/blob/master/docs/New_user_guide.md
[ble-hid-client]: https://github.com/esp32beans/BLE_HID_Client

> [!NOTE] **Important Clarification on SensESP Capabilities:** Stock
> **SensESP** does **not** include a built-in *"Bluetooth Remote Settings"* tab
> or BLE scanning UI. As documented in the official [SensESP Concepts
> Documentation](https://signalk.org/SensESP/pages/concepts/), SensESP provides
> a generic `ConfigItem()` framework that persists settings to flash and
> exposes form fields in its web configuration UI, plus an extensible web
> server. All BLE scanning, pairing, bonding, and HID report parsing must be
> implemented in **custom application firmware** running on HALMET.

### 3.2 First-Time Recognition, Bonding, and Reconnection

Because HALMET has no screen or keyboard, initial recognition between HALMET
and a BLE HID remote relies on ESP32 NimBLE's **Security Bonding + NVS
(Non-Volatile Storage)** mechanism, as demonstrated in the official
[`NimBLE_Secure_Client.ino`][nimble-secure] example:

[nimble-secure]:
https://github.com/h2zero/NimBLE-Arduino/blob/master/examples/NimBLE_Secure_Client/NimBLE_Secure_Client.ino

1. **Security & NVS Persistence in NimBLE:**
   - Firmware configures bonding via `NimBLEDevice::setSecurityAuth(true,
     false, true)` (bonding enabled, *Just Works* / LE Secure Connections
     without passkey entry) and
     `NimBLEDevice::setSecurityIOCap(BLE_HS_IO_NO_INPUT_OUTPUT)`.
   - After connecting (`pClient->connect(...)`), calling
     `pClient->secureConnection()` performs key exchange. As explicitly noted
     in `NimBLE_Secure_Client.ino`, **the ESP32 NimBLE stack automatically
     stores bonding credentials (Long Term Key / peer identity) in ESP32 NVS
     flash memory**.
2. **How the Operator Triggers First-Time Pairing (Three Practical Options):**
   - **Option A — Physical Pairing Button on HALMET (Recommended, Zero Web UI
     Code):** Per the official [Hat Labs HALMET Hardware
     Documentation](https://docs.hatlabs.fi/halmet/hardware/#status-leds),
     HALMET's onboard **Boot button (GPIO 0)** is usable as a regular user
     input after startup, and the **blue LED (GPIO 2)** is user-programmable.
     Holding GPIO 0 for 3 seconds triggers a 30-second pairing window in
     firmware: HALMET scans for peripherals advertising HID Service `0x1812`,
     connects and bonds with the first remote in pairing mode, saves its MAC
     address to NVS, and flashes the blue LED to confirm.
   - **Option B — SensESP `ConfigItem` MAC Entry:** Find the remote's BLE MAC
     address once using a smartphone BLE scanner (e.g., nRF Connect) or
     HALMET's USB serial monitor, enter that MAC string into a custom SensESP
     `ConfigItem` field in the web UI, put the remote into pairing mode, and
     reboot HALMET to bond automatically.
   - **Option C — Custom HTTP Discovery Endpoint:** Implement a custom HTTP
     handler on HALMET's web server wrapping `NimBLEScan` to list discovered
     `0x1812` devices and trigger `connect()` / `secureConnection()` on demand
     (custom firmware development).

```mermaid
sequenceDiagram
    autonumber
    participant User as Boat Operator
    participant HALMET as HALMET ESP32 (Custom NimBLE Central)
    participant NVS as ESP32 NVS Flash
    participant Remote as BLE HID Remote (Peripheral 0x1812)

    Note over User,Remote: One-Time Initial Pairing (Option A: GPIO 0 Button)
    User->>Remote: Enter Pairing Mode (Fast Advertising, UUID 0x1812)
    User->>HALMET: Hold Onboard Boot Button (GPIO 0) for 3 s
    HALMET->>HALMET: NimBLEScan starts 30 s scan filtering UUID 0x1812
    Remote-->>HALMET: Advertisement Packet (MAC + Service 0x1812)
    HALMET->>Remote: pClient->connect() + pClient->secureConnection()
    Remote-->>HALMET: BLE Bonding Key Exchange (Just Works / LTK)
    HALMET->>NVS: Persist Peer MAC & NimBLE Bond Keys (LTK)
    HALMET->>Remote: Discover Service 0x1812 -> Subscribe Report 0x2A4D
    HALMET-->>User: Blink Blue LED (GPIO 2) = Paired

    Note over HALMET,Remote: Daily Operation (After Reboot or Remote Sleep)
    User->>Remote: Press Button (Wakes Remote from Sleep)
    Remote-->>HALMET: Directed / Fast Advertisement
    HALMET->>NVS: Load Bonded MAC & LTK
    HALMET->>Remote: Reconnect + Re-Encrypt Link + Re-Subscribe 0x2A4D
    Remote->>HALMET: GATT Notification (HID Key Report)
```

### 3.3 BLE Sleep/Wake Latency & Wi-Fi Coexistence Caveats

Two verified ESP32 / BLE engineering constraints must be accounted for in
firmware design:

1. **Sleep-to-Reconnect Latency:** Coin-cell BLE HID remotes disconnect and
   enter deep sleep after 1–10 minutes of inactivity. When the skipper presses
   a button on deck, the remote must wake, advertise, establish a BLE
   connection, and re-encrypt with the stored LTK before sending the HID
   report. In practice, this takes **$200\,\text{ms}$ to
   $2+\,\text{seconds}$**, and many consumer BLE HID remotes **consume (drop)
   the very first button press** as a wake-up trigger. *(Advertisement-based
   BTHome remotes like Shelly BLU avoid connection setup altogether and
   transmit immediately on the first click.)*
2. **ESP32 2.4 GHz RF Coexistence & RAM:** Per the official [Espressif ESP-IDF
   RF Coexistence Guide][esp-coexist], the ESP32 has only **one 2.4 GHz ISM RF
   module**, shared via time-division multiplexing between Wi-Fi (SensESP /
   Signal K) and BLE. Running continuous BLE scanning alongside active Wi-Fi
   degrades both radios. Using **NimBLE-Arduino** (rather than Bluedroid) cuts
   RAM usage roughly in half (saving >50 KB DRAM), and configuring conservative
   BLE scan duty cycles (e.g., window $30\,\text{ms}$ / interval
   $100\,\text{ms}$) keeps Wi-Fi telemetry responsive.

[esp-coexist]:
https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-guides/coexist.html

---

## 4. Autopilot Command Generation & Network Agnosticism

A key architectural advantage of injecting commands via HALMET onto the NMEA
2000 backbone is **network agnosticism**.

HALMET generates standardized NMEA 2000 / SeaTalkng command datagrams onto the
CAN bus. The remote software running on HALMET does not need to know whether
the autopilot actuator on the boat is a modern N2K Evolution system (EV-1 /
ACU-100) or a legacy SeaTalk1 computer (SmartPilot S1, S2, S2G, S3). The
SeaTalkng-to- SeaTalk1 converter ([Raymarine E22158](../parts/E22158.md))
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
   - The [Raymarine E22158 Converter Kit](../parts/E22158.md) listens on the
     SeaTalkng backbone for PGN 126208 and PGN 126720 autopilot commands.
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

## 5. Electrical Connection & RF Placement Guidelines

### 5.1 Bus Connection and Power
HALMET connects directly to the boat's NMEA 2000 / SeaTalkng backbone via its
standard 4-pin Phoenix terminal block (NET-S $+12\,\text{V}$, NET-C
$0\,\text{V}$, CAN_H, CAN_L) and draws its operating power directly from the
bus buck regulator, consuming $\approx 70\text{–}90\,\text{mA}$ (**LEN 2**).

*(For complete pinout mappings, reverse-polarity protection specs, and internal
power domain isolation diagrams, refer to
[`parts/HALMET.md`](../parts/HALMET.md)).*

### 5.2 RF Placement in the Vessel
* **Enclosure Material:** Install HALMET in an ABS, polycarbonate, or plastic
  junction box (such as Hat Labs standard enclosure). Do not use an aluminum or
  steel enclosure, which attenuates wireless signals.
* **Line of Sight to Cockpit:** Mount HALMET high up behind the companionway or
  navigation station bulkhead. 2.4 GHz BLE signals penetrate dry fiberglass
  (GRP) deck laminates and wooden cabin joinery over a ~10-meter radius, though
  heavy spray, wet sails, and aluminum spar shadows attenuate 2.4 GHz far more
  strongly than 433.92 MHz sub-GHz RF (see Section 7).

---

## 6. Software Architecture & Command Dispatcher

HALMET integrates either `NimBLE-Arduino` (for BLE remotes) or ESP32's hardware
RMT / `rc-switch` decoder (for 433 MHz RF remotes) with Timo Lappalainen's
`NMEA2000` library.

### 6.1 Firmware Block Diagram

```mermaid
flowchart TD
    INPUT["Wireless Input Layer\n(NimBLE HID / BTHome OR 433 MHz RMT Decoder)"] --> DECODE["Event / Keycode Normalizer\n(HID Report, BTHome Event, or EV1527 24-bit Code)"]
    DECODE --> STATE_MGR["Button State Machine\n- Debounce & Refractory Guard\n- Multi-Tap / Hold / Shift Mode"]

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

## 7. Technology Deep Dive: Sub-GHz 433 MHz RF vs. 2.4 GHz BLE on HALMET

Commercial marine remotes (including the Nauti-Control controller and legacy
Raymarine S100/SmartController) overwhelmingly rely on **sub-GHz RF (433.92 MHz
/ 868 MHz)** rather than Bluetooth. Understanding the underlying physics,
protocol behavior, and ESP32 resource constraints explains why RF is often the
more reliable engineering choice for cockpit autopilot control—and how to
integrate it cleanly with HALMET.

### 7.1 Technical Comparison: 433.92 MHz RF vs. 2.4 GHz BLE

| Engineering Dimension | 433.92 MHz Sub-GHz RF (OOK/ASK, EV1527) | 2.4 GHz Bluetooth Low Energy (BLE HID / BTHome) |
| :--- | :--- | :--- |
| **RF Propagation & Marine Range** | **Superior.** Wavelength $\lambda \approx 69\,\text{cm}$. By the Friis equation, free-space path loss is **$14.9\,\text{dB}$ lower** than 2.4 GHz ($20\log_{10}(2400/433.92)$). Diffracts cleanly around aluminum masts, winches, wet GRP bulkheads, and human bodies; reliable 30–50 m on deck. | **Moderate.** Wavelength $\lambda \approx 12.5\,\text{cm}$. Absorbed strongly by water (salt spray, wet sails, bodies) and blocked by metal bulkheads; typically 8–15 m reliable cockpit radius. |
| **Connection Model & First-Click Latency** | **Connectionless (Instant).** No pairing handshake or connection state. Pressing a button immediately powers the RF oscillator and transmits repeated 24-bit frames within **$50\text{–}100\,\text{ms}$** on the very first press. | **Connection-Oriented (HID):** Deep-sleep wake + reconnect + re-encryption adds **$200\,\text{ms}\text{–}2+\,\text{s}$** and frequently drops the first press. *(Exception: Connectionless BTHome beacons transmit immediately.)* |
| **ESP32 Radio Coexistence & RAM** | **Zero 2.4 GHz RF Contention & Zero BLE RAM.** Dedicated external receiver leaves the ESP32's single 2.4 GHz radio 100% free for SensESP Wi-Fi and saves ~35–50 KB DRAM. | **Shared 2.4 GHz Radio.** Per [Espressif RF Coexistence Docs](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-guides/coexist.html), Wi-Fi and BLE time-share one RF front-end, reducing throughput and increasing latency under load. |
| **Remote Battery Life** | **Multi-Year (2–5+ years).** Mechanical switch disconnects the battery completely when idle ($0\,\mu\text{A}$ quiescent draw). | **6–24 months.** MCU remains powered in sleep/advertising states ($\sim 1\text{–}20\,\mu\text{A}$). |
| **Security & Interference Immunity** | **Unencrypted Fixed Code (EV1527):** 20-bit address ($1{,}048{,}576$ unique IDs) + 4-bit key code. Whitelisting your fob's 20-bit ID eliminates accidental collisions with nearby boats, though vulnerable to intentional RF replay or strong in-band 433 MHz noise. | **High Security:** AES-128 CCM encryption, CRC-24 error checks, and 37-channel Adaptive Frequency Hopping (AFH) protect against both noise and replay attacks. |
| **Feedback & Reliability** | **Unidirectional (Open-Loop).** No link-layer ACK; relies on rapid frame repetition while held + optional piezo buzzer on HALMET for audible confirmation. | **Bidirectional (HID).** Supports link-layer ACKs, battery reporting (`0x180F`), and disconnect detection. |
| **Waterproof Multi-Button Remotes** | **Abundant.** Off-the-shelf IP65–IP67 4-, 6-, and 8-button EV1527 keyfobs widely available (€8–€35). | **Scarce.** No generic waterproof 8-button handheld exists; limited to 5-button media fobs or non-waterproof controllers in pouches. |

### 7.2 Critical Real-World Engineering Caveat: 433 MHz RF + ESP32 Wi-Fi

Community deployments such as
[`AK-Homberger/ESP32-Evo-Remote-Pilot-NMEA2000`][ak-evo] explicitly document a
critical pitfall: **running software-interrupt 433 MHz decoding (`rc-switch`)
on an ESP32 with active Wi-Fi can cause missed keystrokes** due to two distinct
mechanisms:

[ak-evo]: https://github.com/AK-Homberger/ESP32-Evo-Remote-Pilot-NMEA2000

1. **Software Interrupt Jitter:** ESP32's Wi-Fi stack executes high-priority
   interrupts on Core 0, introducing microsecond timing jitter that corrupts
   `rc-switch`'s GPIO ISR pulse-width decoding.
2. **RF & Power-Rail Noise:** Wi-Fi 2.4 GHz transmit bursts ($\sim
   250\,\text{mA}$ spikes) inject supply ripple and near-field noise into
   unshielded 433 MHz receiver front-ends mounted millimeters from the ESP32
   antenna.

**How to Solve This Cleanly on HALMET:**
* **Use Hardware RMT Peripheral Instead of Software ISR:** The ESP32 includes a
  dedicated hardware **RMT (Remote Control Transceiver)** peripheral that
  timestamps incoming OOK pulse widths directly into hardware RAM buffers with
  microsecond precision—completely immune to Wi-Fi CPU interrupt latency.
* **Use a Superheterodyne Receiver + Decoupling:** Never use ultra-cheap
  superregenerative (`XY-MK-5V`) boards. Use a **superheterodyne** receiver
  ($\le -109\,\text{dBm}$ sensitivity), place $100\,\text{nF} +
  10\,\mu\text{F}$ decoupling capacitors across its VCC/GND pins, and route a
  **$17.3\,\text{cm}$ quarter-wave whip antenna** ($\lambda/4$ at 433.92 MHz)
  or external SMA pigtail away from the ESP32 PCB antenna.
* **Alternative (Hardware EV1527 Decoder):** Use a receiver module with an
  onboard hardware EV1527/PT2272 decoder MCU that outputs clean latched or
  momentary logic levels, eliminating all timing-sensitive pulse decoding on
  the ESP32 entirely.

### 7.3 Integrating a 433.92 MHz RF Receiver Module with HALMET

HALMET makes RF integration straightforward without violating NMEA 2000
isolation rules. Per the official [Hat Labs HALMET Hardware & GPIO
Reference](https://docs.hatlabs.fi/halmet/hardware/#gpio-reference):

* **Expansion Header:** HALMET provides a **2x10 pin 2.54 mm GPIO header**
  breaking out 13 unused ESP32 GPIOs (core ESP32 domain, alongside 3.3 V and
  GND).
* **Recommended Free GPIOs:** Use clean, non-strapping, interrupt/RMT-capable
  pins such as **GPIO 16, GPIO 17, GPIO 32, or GPIO 33** (or input-only **GPIO
  34, 35, 36, 39** for RF DATA). Avoid strapping pins (GPIO 0, 2, 12, 15) and
  already-allocated peripherals (CAN 18/19, I2C 21/22, 1-Wire 4, Digital Inputs
  D1–D4 on 23/25/26/27).
* **NMEA 2000 Isolation Compliance:** Because the RF receiver module sits
  inside the HALMET enclosure and communicates via an RF air gap (sharing
  **no** external ground wire with any other boat circuit), powering it from
  HALMET's core 3.3 V rail remains **100% NMEA 2000 compliant**.
* **Logic Voltage Safety:** Prefer **3.3 V-native** receiver modules so DATA
  connects directly to the ESP32 GPIO. If using a 5 V-only receiver module,
  insert a resistor voltage divider ($10\,\text{k}\Omega$ series +
  $20\,\text{k}\Omega$ to GND) on the DATA line to step 5 V down to $\approx
  3.3\,\text{V}$.

```mermaid
flowchart LR
    ANT["17.3 cm Quarter-Wave Whip\n(or External SMA Antenna)"] --> RX["433.92 MHz Superheterodyne RX\n(e.g., Whadda WPI469 / RXB6 / M5Stack RF433R)"]

    subgraph HALMET["HALMET 2x10 GPIO Header (Core ESP32 Domain)"]
        V33["3.3 V Rail\n(+ 100 nF & 10 uF Decoupling)"]
        GND["Core GND"]
        GPIO16["GPIO 16 (RMT Hardware RX)"]
        GPIO32["GPIO 32 (Optional Piezo Buzzer)"]
    end

    V33 -->|"VCC (3.3 V)"| RX
    GND -->|"GND"| RX
    RX -->|"DATA (3.3 V OOK Pulse Stream)"| GPIO16
    GPIO32 --> BUZZ["Piezo Buzzer\n(Audible Helm Confirmation)"]
```

#### Verified 433.92 MHz Receiver Modules Compatible with HALMET

| Module / IC | Supply & Logic | Sensitivity | European Sourcing (Verified) | Integration Notes |
| :--- | :--- | :--- | :--- | :--- |
| **Whadda WPI469 (433.92 MHz ASK/OOK Kit)** | **3.3–5 V native** | $-110\,\text{dBm}$ | [GoTronic France (Ref 40212)](https://www.gotronic.fr/art-module-rf-433mhz-e-r-40212.htm) | Direct 3.3 V wiring to HALMET 2x10 header (2.54 mm pins); includes matching TX module if you want to program clone fobs. |
| **HopeRF RFM210LCF-433D-A (Superhet)** | 4.5–5.5 V | $-114\,\text{dBm}$ | [GoTronic France (Ref 36679)](https://www.gotronic.fr/art-recepteur-am-ask-ook-433-92-rfm210lcf-36679.htm) | Ultra-low cost (€2.07 TTC), high sensitivity, compact; requires 5 V supply + $10\,\text{k}\Omega/20\,\text{k}\Omega$ resistor divider on DATA for 3.3 V ESP32 GPIO. |
| **M5Stack Unit RF433R (SYN531R)** | 5 V Grove (3.3 V-safe RX check) | $-109\,\text{dBm}$ | [M5Stack Official Docs](https://docs.m5stack.com/en/unit/Unit_RF433R) (Mouser France `170-U113`) | Enclosed plastic housing with integrated PCB antenna; clean mechanical mounting inside HALMET box. |
| **RXB6 (SYN470R / SYN480R Superhet)** | **3.0–5.5 V native** | $-116\,\text{dBm}$ | Widely stocked on EU maker shops & marketplaces (used in [AK-Homberger project](https://github.com/AK-Homberger/ESP32-Evo-Remote-Pilot-NMEA2000)) | Community reference superheterodyne board; direct 3.3 V operation; pair with $17.3\,\text{cm}$ wire antenna. |
| **DFRobot Gravity TEL0142 (EV1527 Decoder)** | **3.3–5 V native** | 15 m indoor | [GoTronic France (Ref 34382)](https://www.gotronic.fr/art-recepteur-sans-fil-gravity-tel0142-34382.htm) | Illustrates hardware-decoded EV1527 receivers (no timing-sensitive ESP32 ISR required; single-channel output). |

### 7.4 Technology Verdict: RF vs. BLE for HALMET

* **Choose 433.92 MHz Superheterodyne RF (Recommended for Dedicated Marine
  Autopilot Control):** If you want instant first-press steering response,
  superior wet-deck range, zero ESP32 Wi-Fi coexistence impact, multi-year fob
  battery life, and genuine off-the-shelf waterproof 6- or 8-button handheld
  keyfobs. The only added effort is connecting 3 wires (3.3 V, GND, DATA) from
  a $€2\text{–}€10$ receiver module to HALMET's 2x10 GPIO header and decoding
  via the ESP32 hardware RMT peripheral.
* **Choose BLE:** Only if you strictly want **zero extra hardware** soldered or
  wired to HALMET and accept either a 5-button media remote (with sequential
  shift / multi-tap) or a non-waterproof controller (e.g., 8BitDo Micro or
  Shelly BLU RC Button 4) kept inside a waterproof pouch.

---

## 8. Comparative Evaluation: HALMET DIY vs. Nauti-Control N2K

The [Nauti-Control N2K Wireless
Controller](https://nauti-control.com/product/n2k-wireless-controller/) is a
dedicated commercial turn-key product designed specifically for wireless marine
autopilot control and NMEA 2000 Wi-Fi streaming. Notably, it uses **433 MHz
RF** for its physical handheld remotes while using **Bluetooth / Wi-Fi** for
smartwatches and phones.

| Evaluation Dimension | HALMET + BLE or 433 MHz RF (DIY) | Nauti-Control N2K Wireless Controller |
| :--- | :--- | :--- |
| **Product Type & Ecosystem** | Open-source marine gateway platform (Hat Labs HALMET / ESP32 running SensESP / Arduino C++). | Proprietary turn-key marine wireless gateway and companion app ecosystem. |
| **Retail Price (Base Unit)** | **€40.16 EUR** (HALMET) + **€15–€35 EUR** (BLE remote or 433 MHz RX + waterproof fob) $\approx$ **€55–€75 EUR total**. | **£149.00–£187.00 GBP** ($\approx$ **€175–€220 EUR**) including 1 remote and spur cable. |
| **Autopilot Protocol Support** | Raymarine Evolution (EV-1) native + SeaTalk1 (S1/S2/S3) via E22158 bridge. Fully customizable in C++. | Raymarine Evolution (EV-100–400), SPX (v3.05+), Simrad (TP22/TP32, NAC, AC), B&G (Triton, H5000). |
| **Physical Handheld Control** | Choice of 433.92 MHz waterproof 6/8-button EV1527 keyfob (recommended) or BLE HID / BTHome remote. | Included 6-button 433 MHz fixed-random-code RF remote (4-, 6-button waterproof, or 8-button non-waterproof remotes available). |
| **Mobile & Wearable Support** | Native Signal K / WilhelmSK integration; OpenPlotter compatibility (requires custom/community dashboards). | Dedicated iOS & Android apps; dedicated Apple Watch (watchOS), Wear OS, and Garmin smartwatch apps. |
| **Multi-Function Expansion** | **Extensive:** 4x isolated 16-bit analog tank inputs, 4x isolated digital RPM/bilge inputs, I2C Qwiic, 1-Wire, 13 free GPIOs. | Dedicated strictly to autopilot control and N2K Wi-Fi/BT data streaming (no external sensor inputs). |
| **N2K Bus Connection** | 4-pin Phoenix pluggable screw terminal block (Micro-C spur cable wired to bare leads). | Molded M12 5-pin DeviceNet Micro-C male connector or SeaTalkng spur cable option. |
| **Software Flexibility** | **100% Open-Source:** Operator owns firmware, button timing, safety watchdogs, and Signal K paths. | Closed commercial firmware; configurable via internal web UI, but firmware logic cannot be modified. |

### Verdict
1. **Choose Nauti-Control N2K** if you want an **out-of-the-box,
   zero-programming solution** with polished Apple Watch / Garmin / phone apps
   and a pre-paired 433 MHz handheld remote.
2. **Choose HALMET (Recommended for Seagram)** if you are already deploying
   HALMET for freshwater tanks, bilge pump monitoring, and engine temperatures:
   at roughly one-third the cost, you consolidate autopilot remote control into
   the same gateway without adding another black box to the N2K backbone.

---

## 9. Safety, Failsafe & Operational Guardrails

When interfacing an external wireless controller with a vessel's steering gear,
rigorous safety engineering is critical:

1. **Dedicated Physical Standby Override:**
   * A wireless remote must never be the *sole* means of disengaging the
     autopilot. The physical **Standby** button on the helm-mounted Raymarine
     control head (e.g., ST6002 or p70) must remain operational at all times.
2. **Connection Loss / Signal Fade Failsafe:**
   * If the handheld remote drops out of RF or BLE range (e.g., crew member
     going overboard), the system **must never** alter course or leave a
     steering command latched. The autopilot holds its last commanded heading
     until human intervention.
3. **Accidental Multi-Click & Repeat Guard (Debouncing):**
   * Firmware enforces a refractory period ($\approx
     150\text{–}250\,\text{ms}$) between incremental course adjustment commands
     so burst repetitions (on 433 MHz RF) or pocket-presses cannot command
     runaway rudder deflections.
4. **AutoTack Confirmation Barrier:**
   * Tack commands should require an intentional sequence (e.g., dedicated
     protected button, sequential shift prefix, or simultaneous chord) to
     prevent accidental tacking while trimming sails.
5. **Audible Helm Feedback:**
   * Wiring a small 3.3 V piezo buzzer to a spare HALMET GPIO (e.g., GPIO 32)
     gives immediate acoustic confirmation (1 beep = $\pm 1^\circ$, 2 beeps =
     $\pm 10^\circ$, long beep = AutoTack/Standby) without needing to look at
     the helm display.

---

## 10. Verified Sourcing & Technical References

### Hardware Components (All Links Verified)

| Component | Function / Role | Verified Source / Product Page |
| :--- | :--- | :--- |
| **HALMET Gateway** | ESP32 NMEA 2000 CAN Gateway | [Hat Labs HALMET](https://shop.hatlabs.fi/products/halmet) |
| **433 MHz RF Receiver (3.3 V Native)** | Direct 3.3 V wiring to HALMET 2x10 header | [GoTronic — Whadda WPI469 (Ref 40212)](https://www.gotronic.fr/art-module-rf-433mhz-e-r-40212.htm) |
| **433 MHz Superhet Receiver (5 V)** | High-sensitivity ($-114\,\text{dBm}$) compact RX | [GoTronic — HopeRF RFM210LCF (Ref 36679)](https://www.gotronic.fr/art-recepteur-am-ask-ook-433-92-rfm210lcf-36679.htm) |
| **433 MHz Enclosed Receiver** | SYN531R receiver in plastic housing | [M5Stack Unit RF433R Docs](https://docs.m5stack.com/en/unit/Unit_RF433R) (Mouser `170-U113`) |
| **Waterproof 6-Button 433 MHz Fob** | Rugged marine EV1527 handheld remote | [Nauti-Control 6-Button Waterproof RF Remote](https://nauti-control.com/product/6-button-waterproof-wireless-remote-custom-program-for-wireless-st/) |
| **8-Button 433 MHz Fob** | Non-waterproof 8-button RF handheld | [Nauti-Control 8-Button 433 MHz Remote](https://nauti-control.com/product/8-button-433mhz-remote-custom-program-for-st-wireless/) |
| **BLE 4-Button BTHome Remote** | Connectionless encrypted BLE remote (needs pouch) | [Shelly Europe](https://www.shelly.com/products/shelly-blu-rc-button-4) / [Shellyparts.de](https://shellyparts.de/products/shelly-blu-rc-button-4) |
| **BLE 16-Button Pocket Keyboard** | Remappable BLE HID `K-mode` controller (needs pouch) | [8BitDo Micro Official](https://www.8bitdo.com/micro/) / [8BitDo Store](https://shop.8bitdo.com/products/8bitdo-micro-bluetooth-gamepad) |
| **BLE 5-Button Splash-Resistant Remote** | Glove-friendly 5-button BLE HID media remote | [Chubby Buttons 2](https://www.chubbybuttons.io/products/chubbybuttons) |
| **Turn-Key Commercial Alternative** | All-in-one N2K RF + Watch/Phone gateway | [Nauti-Control N2K Wireless Controller](https://nauti-control.com/product/n2k-wireless-controller/) |
| **SeaTalk1 Converter** | Bridges legacy Raymarine S1/S2/S3 course computers | [Raymarine E22158 Converter Kit](../parts/E22158.md) |

### Technical Documentation References (Verified)

* [Hat Labs HALMET Hardware & GPIO Reference](
  https://docs.hatlabs.fi/halmet/hardware/#gpio-reference)
* [SensESP Concepts & Configuration UI (`ConfigItem`)](
  https://signalk.org/SensESP/pages/concepts/)
* [NimBLE-Arduino New User Guide](
  https://github.com/h2zero/NimBLE-Arduino/blob/master/docs/New_user_guide.md)
* [NimBLE-Arduino Secure Client & NVS Bonding Example](
  https://github.com/h2zero/NimBLE-Arduino/blob/master/examples/NimBLE_Secure_Client/NimBLE_Secure_Client.ino)
* [ESP32 NimBLE HID Client Reference (`esp32beans/BLE_HID_Client`)](
  https://github.com/esp32beans/BLE_HID_Client)
* [Espressif ESP-IDF RF Coexistence Guide (Wi-Fi + BLE)](
  https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-guides/coexist.html)
* [AK-Homberger ESP32 Evolution Remote Pilot (433 MHz RXB6 + Wi-Fi Caveats)](
  https://github.com/AK-Homberger/ESP32-Evo-Remote-Pilot-NMEA2000)
