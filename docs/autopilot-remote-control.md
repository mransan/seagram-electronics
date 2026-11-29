# Marine Autopilot Wireless Remote Control: Architecture & Integration Guide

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

Because the downstream NMEA 2000 physical connection and autopilot command
protocol are identical regardless of the wireless transport, **Section 1**
defines the shared HALMET / NMEA 2000 layer, followed by symmetric deep dives
into **Option 1: Bluetooth Low Energy (BLE)** (**Section 2**) and **Option 2:
Sub-GHz 433.92 MHz RF** (**Section 3**), a direct engineering comparison
(**Section 4**), and an evaluation against the commercial **Nauti-Control N2K
Wireless Controller** (**Section 5**).

---

## 1. Common Layer: HALMET Physical Bus & NMEA 2000 Autopilot Protocol

HALMET is built around an **Espressif ESP32-WROOM-32E** microcontroller with
built-in 2.4 GHz Wi-Fi and Bluetooth Low Energy (BLE v4.2), an onboard CAN
transceiver connected to the NMEA 2000 backbone, and a 2x10 GPIO expansion
header capable of hosting an external 433.92 MHz RF receiver.

### 1.1 High-Level System Architecture

```mermaid
flowchart TD
    REMOTE_BLE["Option 1: Handheld BLE Remote\n(BLE HID Peripheral or BTHome Beacon)"]
    REMOTE_RF["Option 2: 433.92 MHz RF Keyfob\n(Waterproof 4-, 6-, or 8-Button EV1527)"]

    subgraph HALMET["Hat Labs HALMET Gateway (ESP32)"]
        BLE_CLIENT["Option 1 Input:\nNimBLE Central / Scanner\n(ESP32 2.4 GHz Radio)"]
        RF_RX["Option 2 Input:\nExternal 433 MHz Superhet RX\n(2x10 GPIO Header + RMT)"]
        PARSER["Common Button & State Machine\n- Debounce & Refractory Guard\n- Direct Keys or Multi-Function Parser"]
        N2K_ENGINE["Common NMEA 2000 Stack (NMEA2000_esp32)\n- PGN 126208 (Group Function)\n- PGN 126720 (Proprietary Fast-Packet)"]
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

### 1.2 HALMET Physical & Electrical Connection to NMEA 2000

* **Bus Connection & Power:** HALMET connects directly to the boat's NMEA 2000
  / SeaTalkng backbone via its 4-pin Phoenix terminal block (NET-S
  $+12\,\text{V}$, NET-C $0\,\text{V}$, CAN_H, CAN_L). Because HALMET is
  powered from the N2K bus via its onboard buck regulator ($\approx
  70\text{–}90\,\text{mA}$, **LEN 2**), it remains energized whenever the
  navigation network is active.
* **Isolation & Pinout Reference:** For complete terminal block pinout
  mappings, reverse-polarity protection, and internal galvanic isolation
  specifications, refer to [`parts/HALMET.md`](../parts/HALMET.md).
* **Enclosure & Mounting Rules:** Install HALMET in an ABS or polycarbonate
  enclosure (such as Hat Labs' standard 100 x 68 x 50 mm IP67 box) mounted high
  behind the companionway or nav-station bulkhead. Never enclose HALMET inside
  a metal box unless an external antenna is routed outside the enclosure.

### 1.3 Autopilot Command Protocol & Network Agnosticism

A core advantage of injecting steering commands onto the NMEA 2000 backbone is
**network agnosticism**. HALMET emits a single common N2K command stream
without needing to know whether the downstream autopilot is a modern N2K
Evolution system (EV-1 / ACU-100) or a legacy SeaTalk1 computer (SmartPilot S1,
S2, S2G, S3) behind a converter.

```mermaid
flowchart LR
    subgraph HALMET["HALMET Gateway"]
        BUTTON["Normalized Steering Intent\n(+1, -1, +10, -10, Tack, Auto, Stby)"] --> N2K_GEN["Generate Common N2K\nAutopilot Command (PGN 126208 / 126720)"]
    end

    N2K_GEN ==>|"Single Common N2K Command Format"| N2K_BUS["NMEA 2000 / SeaTalkng Backbone"]

    N2K_BUS -->|"Scenario A: Modern Autopilot"| EV1["Raymarine Evolution EV-1\n(Consumes N2K natively)"]
    N2K_BUS -->|"Scenario B: Legacy Autopilot"| E22158["Raymarine E22158 Converter\n(Translates N2K -> ST1 0x86)"]
    E22158 -->|"SeaTalk1 Yellow Wire"| S2["SmartPilot S2 / S3\n(Receives legacy datagram)"]
```

#### Common NMEA 2000 Command Structures (Emitted by HALMET)

1. **Course & Mode Commands via PGN 126208 (NMEA Command Group Function):**
   - Targeted at Raymarine Manufacturer Code `0x073B` (decimal 1851) with
     Function Code `0x01` (Command) and Target PGN `0x1F112` (Pilot Mode &
     Locked Heading).
   - Incremental course changes compute the updated target heading as
     $(\text{Locked Heading} + \Delta) \pmod{360^\circ}$ in radians.
2. **Direct Keystroke Emulation via PGN 126720 (Raymarine Proprietary
   Fast-Packet):**
   - Encapsulates control-head button events (`+1`, `-1`, `+10`, `-10`, `Auto`,
     `Standby`, `Tack Port`, `Tack Starboard`) with Raymarine manufacturer
     bytes (`0x3B 0x07`).

#### Downstream Translation by the Raymarine E22158 Bridge

For vessels with a legacy SeaTalk1 autopilot (such as Seagram's Raymarine S2
SmartPilot):
* The [Raymarine E22158 Converter Kit](../parts/E22158.md) listens on SeaTalkng
  for PGN 126208 / PGN 126720 commands and transparently converts them into
  4800-baud **SeaTalk1 9-bit serial keystroke datagrams (Command `0x86`)** on
  the yellow SeaTalk1 wire.
* For example, an N2K AutoTack Starboard command is bridged by the E22158 into
  `0x86 0x11 0x22 0xDD`, which the S2 course computer executes identically to
  pressing `+1` and `+10` simultaneously on a physical ST6002 control head.
* **Firmware Requirement:** Ensure the E22158 converter is updated to firmware
  **v1.21 or v2.08** for full bidirectional autopilot command bridging.

### 1.4 Shared Software Pipeline & NMEA 2000 Command Dispatcher

Regardless of whether the input comes from BLE (Option 1) or 433.92 MHz RF
(Option 2), both input drivers feed the exact same command normalization,
safety guard, and CAN dispatch layer built on Timo Lappalainen's `NMEA2000`
library:

```mermaid
flowchart TD
    INPUT["Wireless Input Driver\n(Option 1: NimBLE HID / BTHome OR Option 2: 433 MHz RMT)"] --> DECODE["Event / Keycode Normalizer\n(HID Report, BTHome Event, or EV1527 24-bit Code)"]
    DECODE --> STATE_MGR["Button State Machine\n- Debounce & Refractory Guard\n- Direct 1-to-1 or Multi-Function Parser"]

    STATE_MGR -->|"+1° / +10°"| CMD_GEN["Raymarine Command Generator"]
    STATE_MGR -->|"-1° / -10°"| CMD_GEN
    STATE_MGR -->|"Tack Port / Stbd"| CMD_GEN
    STATE_MGR -->|"Auto / Standby"| CMD_GEN

    CMD_GEN --> PGN_FMT["N2K PGN Formatter\n(PGN 126208 / 126720)"]
    PGN_FMT --> CAN_SEND["NMEA2000.SendMsg(N2kMsg)"]
    CAN_SEND --> TWAI["ESP32 CAN Transceiver (GPIO 18/19)"]
```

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

## 2. Option 1: Bluetooth Low Energy (BLE)

Option 1 uses the ESP32-WROOM-32E's integrated 2.4 GHz Bluetooth Low Energy
radio on HALMET to communicate with an off-the-shelf BLE handheld remote—with
zero external receiver hardware wired to the board.

### 2.1 Hardware Integration with HALMET

* **Zero Additional Components:** Uses the onboard PCB trace antenna and BLE
  v4.2 controller inside HALMET's ESP32-WROOM-32E module.
* **No External Wiring or GPIO Consumption:** All 13 free GPIOs on HALMET's
  2x10 expansion header remain untouched. (Optionally, a 3.3 V piezo buzzer can
  still be wired to a spare GPIO such as GPIO 32 for audible helm
  confirmation.)
* **RF Propagation Constraints:** 2.4 GHz BLE ($\lambda \approx
  12.5\,\text{cm}$) penetrates dry fiberglass (GRP) deck laminates and wood
  bulkheads over an $\sim 8\text{–}15\,\text{m}$ cockpit radius, but is
  attenuated strongly by saltwater spray, wet sails, human bodies, and metal
  cabin bulkheads.

### 2.2 Handheld BLE Remote Availability & Market Reality

> [!IMPORTANT] **Market Verification Finding:** After verifying actual product
> pages across European electronics and marine retailers, **a generic, compact,
> waterproof 8-button Bluetooth (BLE) handheld remote control does not exist as
> a standard off-the-shelf consumer product.**

Consumer BLE handhelds are dominated by **5-button HID Media / Shutter
remotes** (`Vol+`, `Vol-`, `Next`, `Prev`, `Play/Pause`) built for smartphones,
or non-waterproof smart-home buttons and pocket keyboards. Automotive "steering
wheel Bluetooth button clusters" listed on marketplaces are likewise media
remotes (or proprietary 433 MHz transmitters paired to car-stereo receivers,
not standard BLE HID).

The table below lists the closest real, content-verified BLE options available
in Europe:

| BLE Remote Category | Protocol & Buttons | Waterproof? | Verified Product Pages | Marine Assessment |
| :--- | :--- | :--- | :--- | :--- |
| **5-Button Rugged BLE Media Remote** | BLE HID Consumer Control (5 keys: Vol+, Vol-, Next, Prev, Play) | Splash / rain resistant (not submersible) | [Chubby Buttons 2 Official Page](https://www.chubbybuttons.io/products/chubbybuttons) | Oversized glove-friendly buttons; requires multi-function mapping (Section 2.4) to cover 8 autopilot commands. |
| **4-Button BLE BTHome Smart Remote** | BLE 4.2 **BTHome** encrypted advertisements (4 keys, 16 click events) | **No** (indoor plastic housing; needs waterproof pouch) | [Shelly Europe Official](https://www.shelly.com/products/shelly-blu-rc-button-4)<br>[Shellyparts.de (DE)](https://shellyparts.de/products/shelly-blu-rc-button-4) | Zero connection-wake delay (connectionless advertisements), AES-CCM encryption, 2-year CR2032 life, hardware single/double/triple/long-press detection. |
| **Pocket Multi-Button BLE Keyboard (16 Keys)** | BLE HID **Keyboard Mode** (`K-mode`, 16 remappable keys) | **No** (needs clear waterproof TPU pouch on deck) | [8BitDo Micro Official](https://www.8bitdo.com/micro/)<br>[8BitDo Store](https://shop.8bitdo.com/products/8bitdo-micro-bluetooth-gamepad) | 24.8 g pocket size; allows dedicated 1-to-1 keys for all 8 commands (relabelable with stickers) with zero hold/double-tap complexity. |

### 2.3 Protocol, Pairing, Bonding & Reconnection Architecture

Two distinct BLE transport patterns apply depending on the remote selected:
* **BLE HID over GATT (HOGP):** Standard media remotes and pocket keyboards act
  as **GATT Servers / Peripherals**, advertising HID Service UUID `0x1812` and
  sending keypresses via Input Report characteristic `0x2A4D`. HALMET acts as a
  **GATT Client / Central** using
  [**NimBLE-Arduino**](https://github.com/h2zero/NimBLE-Arduino) (see the
  [NimBLE-Arduino New User Guide][nimble-guide] and the working HID central
  reference [`esp32beans/BLE_HID_Client`][ble-hid-client]).
* **BLE BTHome Advertisements (e.g., Shelly BLU RC Button 4):** Connectionless
  broadcast packets encrypted with AES-CCM; HALMET runs a passive BLE scanner,
  matches the remote's whitelisted MAC address, decrypts the payload with the
  remote's bind key, and immediately reads the classified click event without
  establishing a GATT connection.

[nimble-guide]:
https://github.com/h2zero/NimBLE-Arduino/blob/master/docs/New_user_guide.md
[ble-hid-client]: https://github.com/esp32beans/BLE_HID_Client

> [!NOTE] **Important Clarification on SensESP Capabilities:** Stock
> **SensESP** does **not** include a built-in *"Bluetooth Remote Settings"* tab
> or BLE scanning UI. As documented in the official [SensESP Concepts
> Documentation](https://signalk.org/SensESP/pages/concepts/), SensESP provides
> a generic `ConfigItem()` framework that persists settings to flash and
> exposes form fields in its web configuration UI, plus an extensible web
> server. All BLE scanning, pairing, bonding, and HID/BTHome parsing must be
> implemented in **custom application firmware** running on HALMET.

#### First-Time Recognition & Bonding on HALMET (BLE HID)

Because HALMET has no screen or keyboard, initial recognition relies on ESP32
NimBLE's **Security Bonding + NVS (Non-Volatile Storage)** mechanism, as
demonstrated in the official [`NimBLE_Secure_Client.ino`][nimble-secure]
example:

[nimble-secure]:
https://github.com/h2zero/NimBLE-Arduino/blob/master/examples/NimBLE_Secure_Client/NimBLE_Secure_Client.ino

1. **NimBLE Bonding & NVS Storage:** Firmware calls
   `NimBLEDevice::setSecurityAuth(true, false, true)` (bonding enabled, *Just
   Works* / LE Secure Connections) and
   `NimBLEDevice::setSecurityIOCap(BLE_HS_IO_NO_INPUT_OUTPUT)`. Calling
   `pClient->secureConnection()` after `connect()` exchanges keys and
   **automatically persists bonding credentials (Long Term Key / peer identity)
   in ESP32 NVS flash memory**.
2. **Triggering First-Time Pairing (Three Practical Options):**
   - **Method A — Physical Pairing Button on HALMET (Recommended, Zero Web UI
     Code):** Per the official [Hat Labs HALMET Hardware
     Documentation](https://docs.hatlabs.fi/halmet/hardware/#status-leds),
     HALMET's onboard **Boot button (GPIO 0)** works as a regular user button
     after startup, and the **blue LED (GPIO 2)** is user-programmable. Holding
     GPIO 0 for 3 s opens a 30-second pairing scan for HID Service `0x1812`,
     bonds with the first remote in pairing mode, stores its MAC in NVS, and
     blinks GPIO 2 to confirm.
   - **Method B — SensESP `ConfigItem` MAC Entry:** Discover the remote's BLE
     MAC once (using a phone BLE scanner app or HALMET serial monitor), paste
     it into a custom SensESP `ConfigItem` text field, put the remote in
     pairing mode, and reboot HALMET to bond automatically.
   - **Method C — Custom HTTP Discovery Endpoint:** Add a custom HTTP handler
     on HALMET's web server wrapping `NimBLEScan` to list `0x1812` peripherals
     and trigger bonding on demand (custom firmware development).

```mermaid
sequenceDiagram
    autonumber
    participant User as Boat Operator
    participant HALMET as HALMET ESP32 (Custom NimBLE Central)
    participant NVS as ESP32 NVS Flash
    participant Remote as BLE HID Remote (Peripheral 0x1812)

    Note over User,Remote: One-Time Initial Pairing (Method A: GPIO 0 Button)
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

### 2.4 Multi-Function Single-Button Methodologies over BLE

When using a 4- or 5-button BLE remote to control 8 autopilot functions,
available multiplexing techniques depend on how the remote reports button
events:
* **BLE HID (`0x2A4D`):** Standard HID transmits a **Key-Down (Make)** report
  on press and a **Key-Up (Break)** report (`0x00`) on release. However, cheap
  consumer media fobs frequently alter raw Make/Break events in internal
  firmware (emitting a quick pulse only on release, hijacking 2–5 s holds for
  power-off/re-pairing/voice assistants, or supporting only one key at a time).
* **BLE BTHome (e.g., Shelly BLU):** Classifies single, double, triple, and
  long presses inside the remote's own MCU and broadcasts the event code
  directly.

| Methodology | Detection Mechanism | Feasible over BLE? | Latency & Reliability Trade-Offs |
| :--- | :--- | :--- | :--- |
| **1. Short Press vs. Long Press (Hold Duration)** | Measure $\Delta t = t_{\text{up}} - t_{\text{down}}$ between HID Make/Break reports (or fire on timer expiration, e.g., $> 800\,\text{ms}$). | **Conditional.** Requires distinct Make/Break reports *and* no remote firmware hold hijacking (e.g., power-off/re-pairing). Native on BTHome remotes. | Short-press action waits for release; risk of triggering remote pairing/sleep if held too long on media fobs. |
| **2. Multi-Tap (Single / Double / Triple Tap)** | On release, start a short disambiguation window ($250\text{–}350\,\text{ms}$) counting consecutive taps before dispatching. | **Yes (High Compatibility).** Works even on remotes that emit momentary Make+Break pulses or hijack long holds. Native on BTHome remotes. | Adds fixed $250\text{–}350\,\text{ms}$ latency to single taps; BLE sleep-wake delay can drop the first tap of a double-tap. |
| **3. Simultaneous Multi-Key Chords (Key A + Key B)** | Detect two keys held concurrently (mirrors Raymarine's native `-1` + `-10` AutoTack chord). | **Hardware-Dependent.** Requires bitmask Consumer Control or multi-key Keyboard rollover. Many 1-byte media fobs silently ignore a second key. | Zero added latency on primary taps and strong accidental-trigger protection, but must be bench-tested per remote. |
| **4. Sequential Prefix / Modal Shift (Modifier $\to$ Key)** | Pressing a Shift/Mode key arms a timed secondary state on HALMET (e.g., 2–3 s window); the *next* press executes the secondary command and disarms. | **Yes (100% Universal).** Works on every BLE HID and BTHome remote regardless of Make/Break quirks, long-press hijacking, or rollover limits. | Zero latency on primary commands; strong two-step safety barrier for AutoTack. Best paired with audible buzzer feedback. |
| **5. Hold-to-Repeat (Continuous Stepping)** | Emit repeated course steps at a fixed cadence while Key-Down remains asserted. | **Conditional & Risky.** Vulnerable to a **"stuck key"** hazard if RF fade or a BLE disconnect drops the Key-Up packet. | **Not recommended** without a strict server-side hold watchdog timeout and automatic abort on BLE disconnect. |

### 2.5 BLE Constraints: Sleep/Wake Latency & ESP32 Wi-Fi Coexistence

1. **Sleep-to-Reconnect Latency (HID Remotes):** Coin-cell BLE HID remotes
   disconnect and enter deep sleep after 1–10 minutes of inactivity. Waking,
   advertising, reconnecting, and re-encrypting with the stored LTK typically
   takes **$200\,\text{ms}$ to $2+\,\text{seconds}$**, and many consumer BLE
   HID remotes **drop the first keypress** used to wake them. *(Connectionless
   BTHome remotes like Shelly BLU eliminate this handshake delay.)*
2. **ESP32 2.4 GHz RF Coexistence & RAM:** Per the official [Espressif ESP-IDF
   RF Coexistence Guide][esp-coexist], the ESP32 has only **one 2.4 GHz ISM RF
   module**, shared via time-division multiplexing between Wi-Fi (SensESP /
   Signal K) and BLE. Running continuous BLE scanning alongside active Wi-Fi
   reduces throughput and adds latency. Using **NimBLE-Arduino** (instead of
   Bluedroid) cuts BLE RAM consumption roughly in half (saving >50 KB DRAM),
   and conservative scan duty cycles (e.g., window $30\,\text{ms}$ / interval
   $100\,\text{ms}$) preserve Wi-Fi stability.

[esp-coexist]:
https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-guides/coexist.html

---

## 3. Option 2: Sub-GHz 433.92 MHz RF

Option 2 adds a small, inexpensive 433.92 MHz superheterodyne RF receiver
module inside HALMET's enclosure wired to its 2x10 GPIO expansion header—the
same core radio technology used by commercial marine autopilot remotes (such as
Nauti-Control and Raymarine's legacy S100/SmartController).

### 3.1 Hardware Integration with HALMET

Per the official [Hat Labs HALMET Hardware & GPIO
Reference](https://docs.hatlabs.fi/halmet/hardware/#gpio-reference):

* **Expansion Header:** HALMET breaks out 13 unused ESP32 GPIOs plus core 3.3 V
  and GND onto its **2x10 pin 2.54 mm GPIO header**.
* **Recommended Free GPIOs:** Connect the RF receiver DATA output to a clean,
  non-strapping, RMT/interrupt-capable pin such as **GPIO 16, GPIO 17, GPIO 32,
  or GPIO 33** (or input-only **GPIO 34, 35, 36, 39**). Avoid strapping pins
  (GPIO 0, 2, 12, 15) and allocated peripherals (CAN 18/19, I2C 21/22, 1-Wire
  4, DI1–DI4 on 23/25/26/27).
* **NMEA 2000 Isolation Compliance:** Because the RF receiver resides inside
  HALMET's enclosure and communicates over an RF air gap (sharing **no** wired
  ground with any external boat circuit), powering it from HALMET's core 3.3 V
  rail remains **100% NMEA 2000 compliant**.
* **Logic Voltage & Antenna:** Prefer **3.3 V-native** receivers so DATA wires
  directly to the ESP32 GPIO. If using a 5 V-only receiver, insert a resistor
  voltage divider ($10\,\text{k}\Omega$ series + $20\,\text{k}\Omega$ to GND)
  on DATA to step 5 V down to $5\,\text{V} \times \frac{20}{10 + 20} \approx
  3.33\,\text{V}$ (safely under the ESP32's $3.6\,\text{V}$ GPIO limit). Attach
  a **$17.3\,\text{cm}$ quarter-wave whip antenna** ($\lambda / 4$ at 433.92
  MHz, straight 22 AWG insulated wire) or an external SMA pigtail routed away
  from HALMET's ESP32 PCB trace antenna.

#### Wiring Schematic & VCC Decoupling (100 nF + 10 µF)

When HALMET's ESP32 transmits Wi-Fi packets (SensESP / Signal K), it draws
abrupt $\sim 250\,\text{mA}$ current bursts from the 3.3 V power rail, causing
brief voltage dips and high-frequency switching noise that can desensitize a
nearby 433 MHz RF amplifier.

**VCC decoupling** simply means wiring **two small capacitors in parallel
directly across the RF receiver's `VCC` and `GND` pins** (physically within
$5\text{–}10\,\text{mm}$ of the receiver PCB—for example, soldered directly
across the receiver's `VCC`/`GND` header pins or on a small perfboard adapter
plugged into HALMET's 2x10 header):
* **$100\,\text{nF}$ ($0.1\,\mu\text{F}$) Ceramic Capacitor (non-polarized,
  X7R/MLCC):** Exhibits very low inductance and shunts **high-frequency RF and
  digital switching noise** (MHz range) straight to ground.
* **$10\,\mu\text{F}$ Electrolytic Capacitor (polarized: `+` lead to `VCC`, `-`
  stripe lead to `GND`, rated $\ge 10\,\text{V}$):** Acts as a local **bulk
  energy reservoir** that smooths millisecond voltage sags during Wi-Fi
  transmit bursts.

```
   Option A: 3.3 V-Native RF Receiver (e.g., Whadda WPI469 / RXB6)
   ===============================================================

   HALMET 2x10 GPIO Header                         433.92 MHz RX Module
   +----------------------+                        +-------------------+
   |                  3V3 +-------+--------+------>+ VCC               |
   |                      |       |        |       |                   |
   |                      |     [10uF]  [100nF]    |   (Mount caps     |
   |                      |    (+ top) (ceramic)   |    within 10 mm   |
   |                      |       |        |       |    of RX pins)    |
   |                  GND +-------+--------+------>+ GND               |
   |                      |                        |                   |
   |     GPIO 16 (RMT RX) +<-----------------------+ DATA              |
   |                      |                        |                   |
   |    GPIO 32 (Optional)+--->[ Piezo Buzzer ]    | ANT o~~~ 17.3 cm  |
   +----------------------+          |             +-------------------+
                                    GND

   Option B: 5 V-Only RF Receiver DATA Level Shifter (e.g., HopeRF RFM210LCF)
   ==========================================================================

   RF Module DATA (0-5 V) ----[ 10 kOhm ]----+----> HALMET GPIO 16 (0-3.33 V)
                                             |
                                        [ 20 kOhm ]
                                             |
                                         HALMET GND
```

#### Verified 433.92 MHz Receiver Modules Compatible with HALMET

Avoid ultra-cheap superregenerative modules (`XY-MK-5V`), which suffer from
poor selectivity and RF drift; always use a **superheterodyne** front-end. The
table below explicitly classifies each part by its **processing level** and
whether it **mitigates ESP32 Wi-Fi ISR jitter onboard** (detailed in Section
3.5):

| Module / IC | Receiver Class & Wire Data Format | Built-In Wi-Fi ISR Mitigation? | Supply & Sensitivity | Verified Source | Integration Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Whadda WPI469 (ASK/OOK Kit)** | **Class A** — Raw 1-wire OOK pulses + static noise | **No** (use ESP32 Hardware RMT + VCC decoupling) | **3.3–5 V native**, $-110\,\text{dBm}$ | [GoTronic France (Ref 40212)](https://www.gotronic.fr/art-module-rf-433mhz-e-r-40212.htm) | Direct 3.3 V wiring to HALMET 2x10 header (2.54 mm pins); includes TX board for clone fobs. |
| **HopeRF RFM210LCF-433D-A** | **Class A** — Raw 1-wire OOK pulses + static noise | **No** (use ESP32 Hardware RMT + VCC decoupling) | 4.5–5.5 V, $-114\,\text{dBm}$ | [GoTronic France (Ref 36679)](https://www.gotronic.fr/art-recepteur-am-ask-ook-433-92-rfm210lcf-36679.htm) | Very low cost (€2.07 TTC), high sensitivity; needs 5 V + $10\,\text{k}\Omega / 20\,\text{k}\Omega$ divider on DATA. |
| **M5Stack Unit RF433R (SYN531R)** | **Class A** — Raw 1-wire OOK pulses + static noise | **No** (use ESP32 Hardware RMT + VCC decoupling) | 5 V Grove, $-109\,\text{dBm}$ | [M5Stack Unit RF433R Docs](https://docs.m5stack.com/en/unit/Unit_RF433R) (Mouser `170-U113`) | Enclosed plastic housing with PCB antenna; clean mounting inside HALMET box. |
| **RXB6 (SYN470R / SYN480R)** | **Class A** — Raw 1-wire OOK pulses + static noise | **No** (use ESP32 Hardware RMT + VCC decoupling) | **3.0–5.5 V native**, $-116\,\text{dBm}$ | Widely stocked on EU maker shops (used in [`AK-Homberger`][ak-evo]) | Community reference superheterodyne board; direct 3.3 V operation; add $17.3\,\text{cm}$ whip. |
| **DFRobot Gravity TEL0142** | **Class B** — Hardware EV1527 decoder (1 clean HIGH/LOW pin) | **Yes** (onboard MCU decodes pulses; still decouple VCC) | **3.3–5 V native**, 15 m indoor | [GoTronic France (Ref 34382)](https://www.gotronic.fr/art-recepteur-sans-fil-gravity-tel0142-34382.htm) | **1-channel only** (cannot distinguish multiple autopilot buttons; illustrates Class B architecture). |
| **4-Ch EV1527 Decoder (e.g., RX480E-4)** | **Class B** — Hardware EV1527 decoder (4 clean HIGH/LOW pins `D0–D3`) | **Yes** (onboard MCU decodes pulses; still decouple VCC) | **3.3–5 V native**, $-108\,\text{dBm}$ | Widely stocked generic EV1527 learning receiver boards | Zero ESP32 timing code; uses 4 HALMET GPIOs (or isolated DI1–DI4); limited to 4 channels unless multiplexed. |
| **TI CC1101 / EV1527-to-UART Bridge** | **Class C** — Structured binary bytes over SPI FIFO or UART RX | **Yes** (hardware SPI/UART FIFO buffers bytes) | **3.3 V native** (CC1101), $-116\,\text{dBm}$ | [TI CC1101 Product Page](https://www.ti.com/product/CC1101) | Supports arbitrary 4/6/8-button fobs with zero ESP32 pulse timing; higher SPI register setup effort (CC1101). |

### 3.2 Handheld 433.92 MHz Remote Availability

Unlike Bluetooth, **rugged multi-button 433.92 MHz EV1527/PT2262 handheld
keyfobs** are ubiquitous across marine, automotive, crane, and access-control
suppliers (€8–€35):

| RF Remote Category | Protocol & Buttons | Waterproof? | Verified Product Pages | Marine Assessment |
| :--- | :--- | :--- | :--- | :--- |
| **6-Button Waterproof 433 MHz Marine Fob** | 433.92 MHz fixed random code (EV1527, 6 keys) | **Yes** (sealed waterproof marine housing) | [Nauti-Control 6-Button Waterproof RF Remote][nc-6btn] | Dedicated tactile keys for `+1`, `-1`, `+10`, `-10`, `Auto`, `Standby` (with AutoTack via combo/shift). |
| **8-Button 433 MHz Multi-Function Fob** | 433.92 MHz fixed random code (EV1527, 8 keys) | **No** (splash-prone; use pouch if exposed) | [Nauti-Control 8-Button 433 MHz Remote][nc-8btn] | Full 1-to-1 dedicated mapping for all 8 commands (`+1`, `-1`, `+10`, `-10`, `Tack L`, `Tack R`, `Auto`, `Standby`) via vinyl stickers. |
| **4-Button Waterproof EV1527 Keyfob** | 433.92 MHz EV1527 / cloneable 4-key fob | **Yes** (IP65–IP67 silicone-sealed variants) | Widely stocked at EU hardware/maker shops (used in [`AK-Homberger`][ak-evo]) | Compact pocket/lanyard fob; uses multi-function methods (Section 3.4) to cover all 8 commands. |

[nc-6btn]:
https://nauti-control.com/product/6-button-waterproof-wireless-remote-custom-program-for-wireless-st/
[nc-8btn]:
https://nauti-control.com/product/8-button-433mhz-remote-custom-program-for-st-wireless/
[ak-evo]: https://github.com/AK-Homberger/ESP32-Evo-Remote-Pilot-NMEA2000

### 3.3 Protocol, Code Learning & Security Architecture

Standard 433.92 MHz keyfobs use **On-Off Keying (OOK / ASK)** with the **EV1527
(or PT2262)** framing standard:
* **Frame Structure (24 bits):** A sync preamble followed by a **20-bit fixed
  factory-random transmitter address** ($2^{20} = 1{,}048{,}576$ unique IDs)
  and a **4-bit button code** (supporting up to 15 discrete button/chord
  states).
* **Connectionless Burst Transmission:** Pressing a button mechanically
  connects the battery directly to the transmitter IC (meaning
  **$0\,\mu\text{A}$ idle drain** and 2–5+ year battery life) and immediately
  transmits repeated 24-bit frames every $\sim 30\text{–}50\,\text{ms}$ for as
  long as the key is held. Response latency on the very first press is
  **$50\text{–}100\,\text{ms}$**.
* **First-Time Code Learning & Whitelisting on HALMET:**
  - Just like BLE Option A, holding HALMET's onboard **Boot button (GPIO 0)**
    for 3 seconds puts firmware into a 30-second **RF Learn Mode** (or the
    20-bit address can be entered into a SensESP `ConfigItem` field).
  - Pressing any button on the keyfob captures its unique 20-bit transmitter ID
    and saves it to ESP32 NVS flash.
  - During normal operation, HALMET silently rejects all 433 MHz traffic whose
    20-bit address does not match the whitelisted ID—preventing accidental
    triggers from neighboring boats, marina gates, or car fobs.
* **Security Limitation:** EV1527 frames are **unencrypted fixed codes**. While
  a 1-in-a-million address prevents accidental collisions, it is vulnerable to
  intentional RF replay capture (unlike BLE's AES-128 CCM encryption) and
  strong local 433 MHz ISM interference. *(Note: Rolling-code KeeLoq or FSK
  packet transceivers like CC1101/RFM69 exist, but standard waterproof
  off-the-shelf keyfobs are almost universally EV1527.)*

```mermaid
sequenceDiagram
    autonumber
    participant User as Boat Operator
    participant HALMET as HALMET ESP32 (RMT Decoder + Whitelist)
    participant NVS as ESP32 NVS Flash
    participant Fob as 433.92 MHz EV1527 Keyfob

    Note over User,Fob: One-Time Keyfob Learning (GPIO 0 Button)
    User->>HALMET: Hold Onboard Boot Button (GPIO 0) for 3 s
    HALMET->>HALMET: Enter 30 s RF Learn Mode (RMT Capturing)
    User->>Fob: Press Button 1
    Fob-->>HALMET: 433.92 MHz OOK Burst (20-bit ID + 4-bit Key)
    HALMET->>NVS: Save Whitelisted 20-bit Fob Address
    HALMET-->>User: Blink Blue LED (GPIO 2) + Buzzer Beep = Learned

    Note over HALMET,Fob: Daily Operation (Instant First-Press, Zero Wake Lag)
    User->>Fob: Press Any Button (0 uA Idle -> Instant TX)
    Fob-->>HALMET: Repeated 24-bit EV1527 Frames (~30-50 ms cadence)
    HALMET->>HALMET: Hardware RMT Decode -> Verify 20-bit ID in NVS
    HALMET->>HALMET: Dispatch N2K PGN 126208 / 126720 (50-100 ms total)
```

### 3.4 Multi-Function Button Methodologies over 433.92 MHz RF

* **Dedicated 1-to-1 Mapping (6- or 8-Button Fobs):** With an 8-button RF fob,
  every command (`+1`, `-1`, `+10`, `-10`, `Tack L`, `Tack R`, `Auto`,
  `Standby`) gets its own physical key—eliminating multi-click complexity.
* **Multiplexing on Compact 4- or 6-Button Fobs:** Because EV1527 transmits
  continuous frame bursts while a button is held and stops immediately upon
  release (with zero sleep-wake lag), HALMET detects press release via a simple
  inter-frame timeout ($\approx 100\text{–}120\,\text{ms}$ without a repeated
  frame):
  1. **Short Press vs. Long Press:** Works cleanly and reliably on every EV1527
     fob because the fob has no internal smart firmware to hijack held keys
     (unlike BLE media remotes).
  2. **Multi-Tap (Single / Double Tap):** Works reliably with **zero dropped
     first-click wake delay**.
  3. **Sequential Prefix / Modal Shift:** 100% universal across all RF fobs;
     ideal two-step safety barrier for AutoTack on 4- or 6-button fobs.
  4. **Simultaneous Multi-Key Chords:** Works *only* if the fob's EV1527 PCB
     routes separate buttons to distinct bits of the 4-bit data nibble (so two
     held buttons produce a bitwise OR value); must be bench-tested per fob.
  5. **Hold-to-Repeat:** Naturally bounded by RF frame timeout—if the user
     walks out of range, frames stop arriving within $\sim 120\,\text{ms}$,
     inherently preventing the BLE "stuck Key-Down" hazard.

### 3.5 RF Receiver Processing Levels, Wire Data Formats & Wi-Fi Mitigation

Not all 433.92 MHz receiver modules perform the same level of processing.
Selecting the right hardware—and understanding why ESP32 Wi-Fi can disrupt
naive RF decoding—depends on **where the processing boundary sits** between the
RF receiver module and HALMET's ESP32, and **what exact signal format travels
over the wire(s) between them**.

```mermaid
flowchart TD
    subgraph T1["Class A: Raw OOK/ASK Demodulator (RF-Only)"]
        direction LR
        A1["RF Module\n(Whadda WPI469, HopeRF RFM210LCF,\nM5Stack RF433R, RXB6)"] -->|"1-Wire Raw Baseband Pulses\n(3.3V HIGH/LOW ~300us-1.2ms\n+ Continuous AGC Static Noise)"| A2["ESP32 on HALMET\n- Pulse-Width Capture (ISR or Hardware RMT)\n- Static Rejection & EV1527 24-Bit Decode\n- 20-Bit ID Whitelist Check"]
    end

    subgraph T2["Class B: Hardware-Decoded EV1527 Receiver (RF + Decoder MCU)"]
        direction LR
        B1["RF + Onboard Decoder Module\n(DFRobot TEL0142 [1-Ch],\nRX480E-4 [4-Ch])"] -->|"N Parallel Digital Lines (D0..D3)\n(Clean 3.3V Logic HIGH while held,\nLOW when idle — zero pulse timing)"| B2["ESP32 on HALMET\n- Simple digitalRead() / Debounce\n- Zero Pulse Timing / Zero RF Noise"]
    end

    subgraph T3["Class C: Serial / Packet RF Transceiver (SPI or UART)"]
        direction LR
        C1["Smart RF Transceiver / Bridge\n(TI CC1101 SPI or\nEV1527-to-UART Bridge)"] -->|"Structured Binary Bytes\n(SPI FIFO Registers or\n9600-Baud UART 3-Byte Packet)"| C2["ESP32 on HALMET\n- Hardware SPI / UART Read\n- Direct Byte Lookup (Zero Pulse Timing)"]
    end
```

#### Processing Split & Wire Data Formats Across the Three Classes

1. **Class A — Raw OOK/ASK Demodulator (Whadda WPI469, HopeRF RFM210LCF,
   M5Stack RF433R, RXB6):**
   - **What the RF receiver does:** Analog RF front-end *only*. It tunes to
     433.92 MHz, down-converts and filters via a superheterodyne stage, detects
     the carrier envelope (OOK/ASK), and feeds an internal comparator/slicer.
     It has **zero awareness** of EV1527, addresses, or buttons.
   - **Data format on the wire (`1 wire: DATA`):** A continuous raw digital
     baseband square wave (3.3 V or 5 V). When **idle** (no keyfob pressed),
     Automatic Gain Control (AGC) maximizes receiver gain so `DATA` outputs
     **continuous random static noise** (thousands of spurious edges/sec). When
     an EV1527 button is **pressed**, the carrier quiets the noise and produces
     a pulse-width-modulated (PWM) bit stream ($T \approx
     300\text{–}400\,\mu\text{s}$):
     - Sync preamble: `HIGH` $1T$, `LOW` $31T$ ($\approx
       9\text{–}12\,\text{ms}$).
     - Logic `0`: `HIGH` $1T$, `LOW` $3T$; Logic `1`: `HIGH` $3T$, `LOW` $1T$.
     - 24 bits total (20-bit transmitter ID + 4-bit key) repeated every
       $30\text{–}50\,\text{ms}$.
   - **What HALMET's ESP32 does:** Continuously measures the microsecond width
     of every `HIGH`/`LOW` pulse, rejects AGC static noise, locks onto the
     $31T$ sync gap, decodes all 24 bits, verifies the 20-bit ID against NVS,
     and maps the 4-bit key code (supporting 4-, 6-, 8-, or 15-button fobs on a
     single GPIO).
2. **Class B — Hardware-Decoded EV1527 Receiver (DFRobot TEL0142, RX480E-4):**
   - **What the RF receiver does:** Combines a 433.92 MHz RF front-end **plus a
     dedicated onboard decoder MCU** on the receiver PCB. The module itself
     handles keyfob learning (via a tactile Learn button on the RF PCB),
     rejects static noise, decodes EV1527 frames, verifies the learned 20-bit
     address in its own EEPROM, and drives discrete output pins.
   - **Data format on the wire (`N parallel wires: D0..Dn`):** Clean, slow 3.3
     V DC logic levels—steady `HIGH` while the matching fob button is held,
     `LOW` when released—identical to mechanical push-button switches.
   - **What HALMET's ESP32 does:** Runs simple `digitalRead()` / debounce logic
     with zero microsecond timing or RF protocol parsing.
   - **Limitation:** Consumes 1 HALMET GPIO per button channel. Note that
     DFRobot TEL0142 exposes only **1 output channel**, so a 4-channel board
     such as RX480E-4 is required for multi-button autopilot control (using 4
     GPIOs on the 2x10 header, or HALMET's isolated DI1–DI4).
3. **Class C — Serial / Packet RF Transceiver (TI CC1101 SPI or EV1527-to-UART
   Bridge):**
   - **What the RF receiver does:** Either a programmable sub-GHz transceiver
     IC ([TI CC1101][ti-cc1101]) with hardware sync/packet FIFO over SPI, or an
     RF receiver paired with a tiny onboard MCU that decodes EV1527 frames and
     emits framed serial bytes over UART.
   - **Data format on the wire (`SPI` or `1-wire UART RX`):** Structured binary
     bytes—e.g., a clean 3-byte UART packet `[ID_H, ID_M, ID_L | Key]` at 9600
     baud, or buffered SPI FIFO bytes—completely free of raw static noise and
     microsecond edge timing.
   - **What HALMET's ESP32 does:** Reads buffered bytes from hardware `Serial2`
     (on HALMET's free GPIO 16/17) or hardware SPI and looks up the 20-bit ID
     and button code directly.

[ti-cc1101]: https://www.ti.com/product/CC1101

#### What Is `rc-switch` (and Why ESP32 Hardware RMT Replaces It)

[**`rc-switch`** (`sui77/rc-switch`)][rc-switch] is the standard open-source
Arduino C++ library for decoding and transmitting 433 MHz / 315 MHz OOK/ASK
fixed-code protocols such as **EV1527**, **PT2262**, and **SC2262** (used in
community projects like
[`AK-Homberger/ESP32-Evo-Remote-Pilot-NMEA2000`][ak-evo]).

* **How `rc-switch` works:** It attaches a software GPIO Interrupt Service
  Routine (`attachInterrupt()`) to the receiver's `DATA` pin. Every rising and
  falling voltage edge interrupts the CPU, reads `micros()` to measure the
  duration since the previous edge, and buffers timings until it matches the
  EV1527 $1T/31T$ sync preamble and 24 data bits.
* **Why `rc-switch` drops keystrokes on an ESP32 running Wi-Fi:**
  1. Because a Class A receiver's AGC emits thousands of random noise edges per
     second while idle, `rc-switch` triggers its software ISR continuously.
  2. On ESP32, the Wi-Fi driver runs higher-priority interrupts on Core 0 (and
     briefly pauses flash-cached ISRs during NVS/Wi-Fi tasks). Delaying
     `rc-switch`'s ISR by even $100\text{–}200\,\mu\text{s}$ skews its
     `micros()` pulse measurements outside EV1527's $1T:3T$ tolerance window,
     causing valid frames to be discarded.
* **Why ESP32 Hardware RMT solves it:** Instead of waking the CPU on every pin
  edge, ESP32's dedicated [**RMT (Remote Control Transceiver)**][esp-rmt]
  hardware silicon timestamps incoming pulse widths autonomously into a
  hardware ring buffer and notifies the CPU only after a complete burst (or
  idle gap) finishes—eliminating Wi-Fi ISR jitter completely while still
  decoding standard EV1527 frames.

[rc-switch]: https://github.com/sui77/rc-switch

#### ESP32 Wi-Fi Interference Root Causes & Mitigation Accountability

As documented in [`AK-Homberger/ESP32-Evo-Remote-Pilot-NMEA2000`][ak-evo],
running a 433 MHz receiver alongside active ESP32 Wi-Fi (SensESP) faces **two
separate physical/software interference mechanisms**, each requiring its own
mitigation:

1. **Software CPU Interrupt Jitter (Affects Class A + `rc-switch` Only):**
   Wi-Fi interrupts on Core 0 corrupt `rc-switch`'s software `micros()` edge
   timing. Solved either in firmware (ESP32 Hardware RMT) or in hardware (Class
   B / Class C receivers).
2. **2.4 GHz RF & Power-Rail Supply Noise (Affects ALL Classes A, B, and C):**
   ESP32 Wi-Fi transmit bursts draw $\sim 250\,\text{mA}$ spikes, injecting
   ripple onto the 3.3 V rail and near-field RF noise into any 433 MHz receiver
   front-end placed near the ESP32 PCB antenna. Solved via the
   **$100\,\text{nF}
   + 10\,\mu\text{F}$ VCC decoupling capacitors** and antenna separation shown
     in Section 3.1.

The table below clarifies **whether each suggested module in Section 3.1
implements these mitigations onboard, or whether HALMET firmware / wiring must
provide them**:

| Suggested Module (from Section 3.1) | Class | Mitigates Wi-Fi CPU ISR Jitter Onboard? | Required HALMET Firmware / Wiring Mitigations |
| :--- | :--- | :--- | :--- |
| **Whadda WPI469**, **HopeRF RFM210LCF**, **M5Stack RF433R**, **RXB6** | **Class A** (Raw OOK) | **No.** All four output raw timing-sensitive OOK pulses. | **Firmware:** Decode via ESP32's hardware [**RMT peripheral**][esp-rmt] (captures pulse widths directly in hardware RAM buffers with zero CPU ISR jitter) instead of software `rc-switch`.<br>**Wiring:** Add $100\,\text{nF} + 10\,\mu\text{F}$ VCC decoupling + route $17.3\,\text{cm}$ whip away from ESP32 antenna. |
| **DFRobot TEL0142** (1-Ch), **RX480E-4** (4-Ch) | **Class B** (HW Decoder) | **Yes.** Dedicated onboard decoder MCU handles all pulse timing off the ESP32. | **Firmware:** Standard GPIO `digitalRead()` only (no RMT needed).<br>**Wiring:** Still add $100\,\text{nF} + 10\,\mu\text{F}$ VCC decoupling + separate antenna from ESP32 Wi-Fi trace. |
| **TI CC1101** (SPI) / **EV1527-to-UART Bridge** | **Class C** (SPI / UART) | **Yes.** Hardware SPI/UART FIFO buffers structured bytes independently of Wi-Fi ISRs. | **Firmware:** Standard hardware `SPI` or `Serial2` reads.<br>**Wiring:** Still add VCC decoupling + separate 433 MHz antenna from ESP32 Wi-Fi trace. |

[esp-rmt]:
https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/peripherals/rmt.html

---

## 4. Comparison: Option 1 (BLE) vs. Option 2 (433.92 MHz RF)

| Engineering Dimension | Option 1: 2.4 GHz BLE (HID / BTHome) | Option 2: 433.92 MHz Sub-GHz RF (EV1527) |
| :--- | :--- | :--- |
| **HALMET Hardware Effort** | **Zero external hardware.** Uses onboard ESP32 BLE radio. | **Low.** Wire 3 pins (3.3 V, GND, DATA) + $17.3\,\text{cm}$ wire antenna on HALMET's 2x10 GPIO header (€2–€10). |
| **RF Propagation & Marine Range** | **Moderate (8–15 m).** $\lambda \approx 12.5\,\text{cm}$; heavily absorbed by water spray, wet sails, bodies, and metal bulkheads. | **Superior (30–50 m).** $\lambda \approx 69\,\text{cm}$; **$14.9\,\text{dB}$ lower free-space path loss** per Friis ($20\log_{10}(2400/433.92)$) and far better mast/bulkhead diffraction. |
| **First-Click Wake Latency** | **HID:** $200\,\text{ms}\text{–}2+\,\text{s}$ wake/re-bond lag; often drops first click.<br>**BTHome:** Instant ($< 100\,\text{ms}$). | **Instant ($50\text{–}100\,\text{ms}$).** Connectionless burst transmission on every press; zero wake-up lag. |
| **ESP32 Wi-Fi Coexistence & RAM** | **Shared 2.4 GHz Radio + RAM Cost.** Time-division multiplexing with SensESP Wi-Fi; NimBLE uses ~35–50 KB DRAM. | **Zero 2.4 GHz Radio Conflict & Zero BLE RAM.** Requires hardware **RMT** decoding + VCC decoupling to avoid Wi-Fi ISR jitter/noise. |
| **Waterproof Multi-Button Remotes** | **Scarce.** No generic waterproof 8-button handheld exists; limited to 5-button splash-resistant media fobs or non-waterproof controllers in pouches. | **Abundant.** Off-the-shelf IP65–IP67 4-, 6-, and 8-button EV1527 keyfobs widely available (€8–€35). |
| **Multi-Function Mapping Reliability** | Short/long press often hijacked by cheap media-fob firmware; BTHome handles multi-click natively; Sequential Shift is safest. | Clean Short/Long Press, Multi-Tap, and Sequential Shift with zero wake-lag; 6/8-button fobs allow 1-to-1 keys with no multiplexing. |
| **Remote Battery Life** | **6–24 months** (MCU sleeps at $1\text{–}20\,\mu\text{A}$). | **2–5+ years** ($0\,\mu\text{A}$ quiescent draw—switch disconnects battery when idle). |
| **Security & Interference Immunity** | **High.** AES-128 CCM encryption, CRC-24, and 37-channel Adaptive Frequency Hopping (AFH). | **Moderate.** 20-bit whitelisted ID ($1{,}048{,}576$ codes) stops accidental collisions, but unencrypted fixed codes are susceptible to intentional replay and local 433 MHz noise. |
| **Link Feedback & Stuck-Key Safety** | **Bidirectional (HID):** Link-layer ACKs & battery telemetry, but dropped Key-Up packet risks a "stuck key" if hold-to-repeat is used. | **Unidirectional:** No link-layer ACK (mitigated by frame bursts + piezo buzzer on HALMET); inherently safe against stuck keys via ~120 ms frame timeout. |

### Engineering Verdict: Which Option Should You Choose?

* **Choose Option 2 — 433.92 MHz Superheterodyne RF (Recommended for Dedicated
  Cockpit / Foredeck Autopilot Control):** RF wins on every core marine
  usability metric—instant first-press steering response, superior wet-deck
  range around aluminum spars, zero ESP32 2.4 GHz Wi-Fi radio contention, zero
  BLE DRAM overhead, multi-year fob battery life, and true off-the-shelf
  waterproof 6- and 8-button handheld keyfobs. The modest trade-off is wiring a
  $€2\text{–}€10$ superheterodyne receiver to HALMET's 2x10 GPIO header and
  using ESP32's hardware RMT peripheral for jitter-free decoding.
* **Choose Option 1 — Bluetooth Low Energy (BLE):** Best if you strictly want
  **zero extra receiver hardware** attached to HALMET or require
  **cryptographic replay protection (AES-CCM)**, and are comfortable using
  either a 5-button media remote (with sequential shift / multi-tap) or a
  non-waterproof remote (Shelly BLU RC Button 4 or 8BitDo Micro) kept inside a
  clear waterproof pouch. Between BLE sub-options, **BTHome (Shelly BLU)**
  avoids HID wake-up lag, while **8BitDo Micro (`K-mode`)** gives dedicated
  1-to-1 keys.

---

## 5. Commercial Turn-Key Comparison: HALMET DIY vs. Nauti-Control N2K

The [Nauti-Control N2K Wireless
Controller](https://nauti-control.com/product/n2k-wireless-controller/) is a
commercial turn-key marine autopilot remote gateway. Notably, Nauti-Control
itself validates the hybrid architecture above: it uses **433 MHz RF** for its
physical handheld remotes and **Bluetooth / Wi-Fi** for smartwatches and
phones.

| Evaluation Dimension | HALMET DIY (Option 1 BLE or Option 2 RF) | Nauti-Control N2K Wireless Controller |
| :--- | :--- | :--- |
| **Product Type & Ecosystem** | Open-source marine gateway (Hat Labs HALMET / ESP32 running SensESP / Arduino C++). | Proprietary turn-key marine wireless gateway and mobile/watch app ecosystem. |
| **Retail Price (Base Unit)** | **€40.16 EUR** (HALMET) + **€15–€35 EUR** (BLE remote or 433 MHz RX + waterproof fob) $\approx$ **€55–€75 EUR total**. | **£149.00–£187.00 GBP** ($\approx$ **€175–€220 EUR**) including 1 remote and spur cable. |
| **Autopilot Protocol Support** | Raymarine Evolution (EV-1) native + SeaTalk1 (S1/S2/S3) via E22158 bridge. Fully customizable in C++. | Raymarine Evolution (EV-100–400), SPX (v3.05+), Simrad (TP22/TP32, NAC, AC), B&G (Triton, H5000). |
| **Physical Handheld Control** | Choice of 433.92 MHz waterproof 6/8-button EV1527 fob (recommended) or BLE HID / BTHome remote. | Included 6-button 433 MHz fixed-random-code RF remote (4-, 6-button waterproof, or 8-button non-waterproof fobs available). |
| **Mobile & Wearable Support** | Signal K / WilhelmSK / OpenPlotter integration (requires custom/community dashboards). | Dedicated iOS & Android apps; dedicated Apple Watch (watchOS), Wear OS, and Garmin smartwatch apps. |
| **Multi-Function Expansion** | **Extensive:** 4x isolated 16-bit analog tank inputs, 4x isolated digital RPM/bilge inputs, I2C Qwiic, 1-Wire, 13 free GPIOs. | Dedicated strictly to autopilot control and N2K Wi-Fi/BT streaming (no external sensor inputs). |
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

## 6. Safety, Failsafe & Operational Guardrails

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

## 7. Verified Sourcing & Technical References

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
* [Espressif ESP-IDF Remote Control Transceiver (RMT) Peripheral](
  https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/peripherals/rmt.html)
* [Texas Instruments CC1101 Sub-1 GHz RF Transceiver](
  https://www.ti.com/product/CC1101)
* [rc-switch Arduino 433 MHz OOK/EV1527 Library (`sui77/rc-switch`)](
  https://github.com/sui77/rc-switch)
* [AK-Homberger ESP32 Evolution Remote Pilot (433 MHz RXB6 + Wi-Fi Caveats)](
  https://github.com/AK-Homberger/ESP32-Evo-Remote-Pilot-NMEA2000)
