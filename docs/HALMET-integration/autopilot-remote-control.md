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
  specifications, refer to [`parts/HALMET.md`](../../parts/HALMET.md).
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
* The [Raymarine E22158 Converter Kit](../../parts/E22158.md) listens on
  SeaTalkng for PGN 126208 / PGN 126720 commands and transparently converts
  them into 4800-baud **SeaTalk1 9-bit serial keystroke datagrams (Command
  `0x86`)** on the yellow SeaTalk1 wire.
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

Option 2 adds a compact 433.92 MHz RF receiver module inside HALMET's enclosure
wired to its 2x10 GPIO expansion header—the same core radio technology used by
commercial marine autopilot remotes (such as Nauti-Control and Raymarine's
legacy S100/SmartController).

### 3.1 RF Technology, Data Format & EV1527 Protocol

Standard low-cost 433.92 MHz handheld keyfobs operate in the license-free
sub-GHz ISM band ($\lambda \approx 69\,\text{cm}$) using [**On-Off Keying (OOK
/ ASK)**](#ask-and-ook) modulation—turning the 433.92 MHz carrier ON and OFF to
encode digital bits—typically framed by an [**EV1527**](#ev1527) (or compatible
**PT2262 / HX2262**) encoder chip inside the remote:

* **What the Remote Sends Over the Air (24-Bit EV1527 Frame):** As documented
  in the [`flo90/ESP32-RCSWITCH`][flo90-rmt] signal specification, each frame
  consists of a sync preamble followed by 24 [**pulse-width-modulated (PWM)
  bits**](#pwm-bit) (with base clock tick $T \approx
  300\text{–}400\,\mu\text{s}$):
  - **Sync Preamble:** Carrier `ON` (`HIGH`) for $1T$, then `OFF` (`LOW`) for
    $31T$ ($\approx 9\text{–}12\,\text{ms}$) to mark frame start.
  - **Bit Encoding:** Logic `0` = `HIGH` $1T$ + `LOW` $3T$; Logic `1` = `HIGH`
    $3T$ + `LOW` $1T$.
  - **20-Bit Transmitter Address (`C0–C19`):** Factory-programmed random ID
    giving $2^{20} = 1{,}048{,}576$ unique transmitter addresses.
  - **4-Bit Key / Button Code (`D0–D3`):** Encodes up to **15 discrete non-zero
    key or chord codes** (`0x1` through `0xF`)—easily covering 4-, 6-, or
    8-button autopilot remotes.
* **Connectionless Burst Transmission:** Pressing a button mechanically powers
  the transmitter [**Integrated Circuit (IC)**](#ic-integrated-circuit) and
  immediately transmits repeated 24-bit frames every $\sim
  30\text{–}50\,\text{ms}$ for as long as the button is held. First-press
  response latency is **$50\text{–}100\,\text{ms}$** with zero pairing
  handshake or wake-up lag.
* **Keyfob 20-Bit ID Whitelisting on HALMET:** The goal is to store your
  keyfob's 20-bit transmitter ID in a SensESP `ConfigItem` (persisted in ESP32
  NVS flash) so HALMET accepts commands only from your remote and ignores all
  other 433 MHz traffic. There are **two ways** to populate this `ConfigItem`:
  1. **Known / Manufacturer-Provided ID:** Enter the 20-bit ID directly via the
     SensESP configuration web UI if it is printed on the fob or provided by
     the vendor.
  2. **Learned ID:** Have HALMET learn and save the 20-bit ID automatically
     from a received button press.
  - **External Tools to Detect an Unknown 20-Bit ID:** Standard iOS/Android
    smartphones **cannot** detect a 433.92 MHz ID on their own because phones
    do not contain a 433 MHz sub-GHz radio (only Wi-Fi, BLE, NFC, and
    cellular). If the ID is not printed on the fob and you want to read it
    externally before pasting it into SensESP, practical options include:
    - **HALMET Serial / Web Debug Log:** Temporarily log decoded 24-bit codes
      from the attached 433 MHz receiver over USB serial (or SensESP debug
      output), press a button, and copy the 20-bit ID into the `ConfigItem`.
    - **USB RTL-SDR Dongle + `rtl_433`:** Plug an inexpensive (~€25) RTL-SDR
      dongle into a laptop, Raspberry Pi / OpenPlotter, or an Android phone via
      USB-OTG to sniff and print the EV1527 20-bit ID.
    - **Dedicated Sub-GHz Analyzer:** A handheld sub-GHz tool such as a
      **Flipper Zero** or standalone 433 MHz code reader can display the EV1527
      code directly on screen.
* **Security Model:** EV1527 frames are **unencrypted fixed codes**; the
  probability of an accidental 20-bit address collision with another
  transmitter is $1 / 2^{20} \approx 1\text{ in }1{,}048{,}576$ ($\approx
  0.0001\%$).

```mermaid
sequenceDiagram
    autonumber
    participant User as Boat Operator
    participant HALMET as HALMET ESP32 (RF Decoder + Whitelist)
    participant NVS as SensESP ConfigItem (NVS Flash)
    participant Fob as 433.92 MHz EV1527 Keyfob

    Note over User,Fob: One-Time Setup (Enter Known ID or Learn ID)
    User->>NVS: Store Keyfob 20-Bit ID in SensESP ConfigItem (manual or learned)

    Note over HALMET,Fob: Daily Operation (Instant First-Press, Zero Wake Lag)
    User->>Fob: Press Any Button
    Fob-->>HALMET: Repeated 24-bit EV1527 Frames (~30-50 ms cadence)
    HALMET->>NVS: Decode 24 Bits -> Match 20-Bit ID Against ConfigItem
    HALMET->>HALMET: Dispatch N2K PGN 126208 / 126720 (50-100 ms total)
```

### 3.2 Receiver Architectures: Processing Split & Wire Data Formats

Not all 433.92 MHz receiver modules perform the same level of processing.
Before choosing a specific board, it is essential to distinguish the **three
architectural classes of RF receivers** by **where the signal-processing
boundary sits** between the RF module and HALMET's ESP32, and **what exact data
format travels over the wire(s) between them**:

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

1. **Class A — Raw OOK/ASK Demodulator (RF Front-End Only):**
   - **What the RF receiver does:** Analog RF reception *only*. It tunes to
     433.92 MHz, filters via a [superheterodyne](#superheterodyne-receiver)
     (preferred) or superregenerative (avoid) stage, detects carrier amplitude
     (OOK/ASK), and feeds a comparator. It has **zero awareness** of EV1527,
     addresses, or buttons.
   - **Data format on the wire (`1 wire: DATA`):** A continuous raw digital
     baseband square wave (3.3 V or 5 V). When **idle**, Automatic Gain Control
     (AGC) maximizes gain so `DATA` spits out **continuous random static
     noise** (thousands of spurious edges/sec). When a fob button is
     **pressed**, the carrier quiets the noise and outputs the raw EV1527 PWM
     pulse train.
   - **What HALMET's ESP32 does:** Measures microsecond pulse widths on `DATA`,
     filters AGC static, locks onto the $31T$ sync gap, decodes all 24 bits,
     checks the 20-bit ID against NVS, and maps the 4-bit key code (supporting
     4-, 6-, 8-, or 15-button fobs on a single GPIO).
2. **Class B — Hardware-Decoded EV1527 Receiver (RF + Dedicated Decoder MCU):**
   - **What the RF receiver does:** Combines a 433.92 MHz RF front-end **plus a
     dedicated onboard decoder MCU** on the receiver PCB. The module itself
     handles keyfob learning (via a tactile button on the RF PCB), filters
     noise, decodes EV1527 frames, checks the learned 20-bit ID in its own
     EEPROM, and drives discrete output pins.
   - **Data format on the wire (`N parallel wires: D0..Dn`):** Clean, slow 3.3
     V DC logic levels—steady `HIGH` while the matching fob button is held,
     `LOW` when idle—identical to mechanical switches.
   - **What HALMET's ESP32 does:** Simple `digitalRead()` + debounce with zero
     pulse timing or protocol parsing.
   - **Limitation:** Consumes 1 HALMET GPIO per channel (e.g., 4 pins for a
     4-channel board; cannot directly decode 8 discrete buttons without an
     8-channel decoder board).
3. **Class C — Serial / Packet RF Transceiver (SPI or UART):**
   - **What the RF receiver does:** Either a programmable sub-GHz transceiver
     IC ([TI CC1101][ti-cc1101]) with hardware sync/packet FIFO over SPI, or an
     RF receiver paired with an onboard bridge MCU that decodes EV1527 and
     outputs framed serial bytes over UART.
   - **Data format on the wire (`SPI` or `1-wire UART RX`):** Clean structured
     binary bytes (e.g., 3-byte UART packet `[ID_H, ID_M, ID_L | Key]` at 9600
     baud, or buffered SPI FIFO registers)—zero static noise or pulse timing.
   - **What HALMET's ESP32 does:** Reads buffered bytes via hardware `Serial2`
     (GPIO 16/17) or hardware SPI and maps the 20-bit ID and button code.

[ti-cc1101]: https://www.ti.com/product/CC1101

### 3.3 Open-Source Survey & Software Layer Options (ISR vs. RMT)

Surveying existing open-source ESP32 + 433 MHz projects reveals two well-known
real-world failure modes—and points directly to the best software and hardware
stack for HALMET.

#### 1. Real-World Field Issue: Software `rc-switch` Fails With ESP32 Wi-Fi

* **Marine Reference Project
  ([`AK-Homberger/ESP32-Evo-Remote-Pilot-NMEA2000`][ak-evo]):** This proven
  open-source Raymarine Evolution N2K autopilot remote uses an ESP32, an `RXB6`
  (Class A) receiver, and the classic Arduino
  [**`sui77/rc-switch`**][rc-switch] library. Its README explicitly warns that
  integrating the receiver into an ESP32 project with active **Wi-Fi (WLAN)**
  causes missed keystrokes due to two distinct mechanisms:
  1. **Software CPU Interrupt Jitter:** Classic `sui77/rc-switch` calls
     `attachInterrupt()` on the receiver `DATA` pin so every rising and falling
     edge interrupts the CPU and calls `micros()`. Because a Class A receiver's
     idle AGC generates thousands of noise edges/sec, and ESP32's Wi-Fi stack
     preempts Core 0 with higher-priority ISRs (and briefly stalls flash-cached
     interrupts during Wi-Fi/NVS tasks), even $100\text{–}200\,\mu\text{s}$ of
     ISR delay skews pulse widths outside EV1527's $1T:3T$ tolerance window and
     silently drops valid frames.
  2. **2.4 GHz RF & Power-Rail Supply Noise:** ESP32 Wi-Fi transmit bursts draw
     $\sim 250\,\text{mA}$ current spikes, injecting voltage ripple onto the
     3.3 V rail and near-field RF noise into nearby 433 MHz receiver
     front-ends.

#### 2. Two Distinct Layers: Pulse Capture vs. Protocol Decoding

A frequent source of confusion in ESP32 433 MHz documentation is treating
[`rc-switch`](#rc-switch) and [**RMT**](#rmt-remote-control-transceiver) as
mutually exclusive—even though projects like ESPHome use **both** RMT and an
`rc_switch` decoder. Reading a Class A receiver actually splits cleanly into
**two independent layers**:

1. **Layer 1 — Pulse Capture (How raw microsecond edges are recorded from
   `DATA`):**
   - *Software GPIO [**ISR**](#isr-interrupt-service-routine)
     (`attachInterrupt()` + `micros()`):* Used by the classic
     [`sui77/rc-switch`][rc-switch] Arduino library; vulnerable to ESP32 Wi-Fi
     CPU jitter.
   - *ESP32 Hardware [**RMT**][esp-rmt]:* Uses dedicated silicon counters, a
     hardware glitch filter, and a RAM ring buffer to timestamp pulse durations
     independently of the CPU, waking firmware only once a full burst (or idle
     gap) finishes—completely immune to Wi-Fi ISR jitter.
2. **Layer 2 — Protocol Decoding (How captured pulse timings become a 24-bit
   code):**
   - Matches the recorded pulse-width ratios (e.g., EV1527 $1T/31T$ sync +
     $1T:3T$ PWM bits, PT2262, HX2262) against timing tables to extract the
     20-bit ID and 4-bit key.
   - Because `sui77/rc-switch` popularized these timing tables, frameworks such
     as **ESPHome (`remote_receiver`)** name their Layer 2 decoder
     **`rc_switch`**. Thus, ESPHome combines **Hardware RMT** (Layer 1 capture)
     with an **`rc_switch` protocol decoder** (Layer 2 parsing)—it does *not*
     use the software-ISR `sui77/rc-switch` library.

| Open-Source Project / Reference | Layer 1 (Capture) + Layer 2 (Decoder) | How It Mitigates ESP32 Wi-Fi & RF Issues |
| :--- | :--- | :--- |
| [**`AK-Homberger/ESP32-Evo-Remote-Pilot-NMEA2000`**][ak-evo] | Software GPIO ISR + `sui77/rc-switch` (Class A `RXB6`) | Documents Wi-Fi + software `rc-switch` missed-key problem; avoids Wi-Fi on the remote node entirely. |
| [**ESPHome `remote_receiver`**][esphome-rmt] | ESP32 Hardware **RMT** + built-in `rc_switch` protocol decoder | Runs reliably alongside active ESP32 Wi-Fi using RMT capture + `filter: 250us` hardware glitch rejection. |
| [**`Upartech/RCSwitchRmt`**][uparu-rmt] | ESP32 Hardware **RMT** ([ESP-IDF](#esp-idf-espressif-iot-development-framework) v5+ / Arduino-ESP32 ≥ 3.0) + `rc-switch` protocol family | Multitasking [FreeRTOS](#freertos-free-real-time-operating-system) C++ library with 32-frame RX buffer for non-blocking 433 MHz OOK RX/TX on any Class A ASK/OOK receiver. |
| [**`flo90/ESP32-RCSWITCH`**][flo90-rmt] | ESP32 Hardware **RMT** (legacy ESP-IDF `driver/rmt.h`) + XX1527 / HX2262 decoder | Pure ESP-IDF component (`make menuconfig`); explicitly highlights *"No realtime issues due to the use of the RMT Module."* |
| [**OpenMQTTGateway RF Guide**][omg-rf] | Superheterodyne (`SRX882` / `CC1101`) | Recommends high-selectivity superheterodyne receivers over cheap superregenerative modules for reliable ESP32 gateways. |

> [!NOTE] **Whadda WPI469 Compatibility Confirmed:** **Yes—Whadda WPI469 works
> out of the box** with `Upartech/RCSwitchRmt`, `flo90/ESP32-RCSWITCH`, ESPHome
> `remote_receiver`, and raw ESP-IDF RMT. WPI469 is a standard Class A 433.92
> MHz ASK/OOK receiver ($-110\,\text{dBm}$, 3.3–5 V logic `DATA` pin), and
> Whadda's own official example repository
> ([`WhaddaMakers/Long-range-433MHz-RF-wireless-module-set`][whadda-git])
> decodes its `DATA` pin directly with `rc-switch`. All of these RMT/OOK
> decoders are **receiver-module agnostic**—they simply measure standard 3.3 V
> OOK HIGH/LOW pulse durations on a GPIO; the module names listed in
> `RCSwitchRmt`'s README (`RX470`, `RX531`, `RXB8`, `WL101`, *"among others"*)
> are illustrative examples, not an exclusive allowlist.

#### 3. Software Layer Options for Class A Receivers on ESP32 (HALMET)

Because HALMET runs **SensESP v3.1+** on PlatformIO via `pioarduino`
(Arduino-ESP32 ≥ 3.0 / ESP-IDF ≥ 5.0), firmware developers have four software
abstraction tiers for reading a Class A receiver like **Whadda WPI469** on a
single GPIO:

| Software Layer Option | Layer 1 Capture | Layer 2 EV1527 Decode | Idle AGC CPU Load | Active SensESP Wi-Fi Behavior | Fit for HALMET / SensESP v3 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1. Software ISR Library** ([`sui77/rc-switch`][rc-switch], no RMT) | `attachInterrupt()` + `micros()` | Built-in (`rc-switch` protocols) | **High** (thousands of CPU ISRs/sec) | **Fragile** — Core 0 Wi-Fi interrupts jitter `micros()` and drop frames. | **Not recommended** when SensESP Wi-Fi is active. |
| **2. Low-Level ESP-IDF RMT API** (`driver/rmt_rx.h` + custom decoder) | ESP32 Hardware **RMT** silicon + glitch filter | Custom C++ (~40–60 lines for $1T/31T$ + 24 PWM bits) | **Near-Zero** (hardware buffers bursts) | **Robust** — hardware timestamps are immune to Wi-Fi CPU load. | **Strong option** if you want zero third-party RF dependencies and full control. |
| **3a. High-Level RMT Library (Modern):** [`Upartech/RCSwitchRmt`][uparu-rmt] | ESP32 Hardware **RMT** (IDF v5+ / Arduino 3.x) | Built-in EV1527 / PT2262 / `rc-switch` protocols | **Near-Zero** (FreeRTOS task + 32-frame RX queue) | **Robust** — non-blocking buffered RX survives heavy Wi-Fi traffic. | **Recommended First Choice** — drop-in PlatformIO `lib_deps` for SensESP v3 + WPI469. |
| **3b. High-Level RMT Library (Legacy IDF):** [`flo90/ESP32-RCSWITCH`][flo90-rmt] | ESP32 Hardware **RMT** (legacy `driver/rmt.h`) | Built-in XX1527 / HX2262 decoder | **Near-Zero** (hardware RMT ring buffer) | **Robust** on older ESP-IDF v3/v4 builds. | **Reference only** — uses legacy `driver/rmt.h` + `menuconfig`; needs porting for IDF v5 / SensESP v3. |
| **4. Full-Framework Component** ([ESPHome `remote_receiver`][esphome-rmt]) | ESP32 Hardware **RMT** (`filter: 250us`) | Built-in `rc_switch` YAML decoder | **Near-Zero** (hardware filtered) | **Robust** — proven across thousands of Wi-Fi ESP32 nodes. | **Architectural reference** (not directly used inside SensESP / Signal K C++ firmware). |

* **Practical Recommendation for HALMET:** Start with **Option 3a
  ([`Upartech/RCSwitchRmt`][uparu-rmt])** in `platformio.ini` (`lib_deps`),
  explicitly configuring EV1527 (protocol 1) and buffered RX mode so Wi-Fi or
  NMEA 2000 tasks never drop a button press. If you prefer zero external RF
  library dependencies, **Option 2** (calling ESP-IDF v5's native
  `driver/rmt_rx.h` with a ~50-line EV1527 decoder) achieves identical hardware
  immunity with minimal code.

#### 4. Power-Rail VCC Decoupling: When Is It Actually Needed?

ESP32 Wi-Fi transmit bursts do draw sharp current spikes (up to
$240\,\text{mA}$ during 802.11b TX and $\sim 380\,\text{mA}$ during RF
calibration), which is why hardware references prescribe parallel
**$10\,\mu\text{F}$ bulk + $100\,\text{nF}$ ($0.1\,\mu\text{F}$) ceramic**
decoupling capacitors on chip power rails:
* [**Espressif ESP32 Hardware Design Guidelines (PCB Layout)**][esp-hw]:
  Specifies adding *"a 10 µF capacitor before the power trace enters the chip"*
  together with *"a 0.1 µF or 1 µF capacitor in parallel"* close to power pins.
* [**SparkFun Capacitors Guide (Decoupling / Bypass Applications)**][sfe-cap]
  and [**TI Application Note SCAA048 (Bypass Capacitor
  Selection)**][ti-scaa048]: Explain how pairing a low-inductance
  $100\,\text{nF}$ ceramic capacitor with a $10\,\mu\text{F}$ bulk capacitor
  filters both MHz switching noise and millisecond current dips.

> [!TIP] **Practical Reality on HALMET — Start Without External Capacitors:**
> Most ESP32 "3.3 V brownout / Wi-Fi voltage sag" horror stories come from
> low-cost DevKits powered through thin USB cables and weak 500 mA LDOs. By
> contrast, **HALMET has an onboard 2 A switching regulator with proper PCB
> decoupling**, and pre-built receiver boards (such as **Whadda WPI469** and
> **RXB6**) **already include onboard SMD bypass capacitors** next to their
> receiver IC. In real-world open-source deployments (ESPHome, OpenMQTTGateway,
> `RCSwitchRmt`), switching from software `rc-switch` to **ESP32 Hardware RMT**
> is what solves missed keystrokes—direct 3-wire hookup works out of the box.
> Treat external $100\,\text{nF} + 10\,\mu\text{F}$ decoupling as an **optional
> range-hardening step**, needed only if your 3.3 V jumper wires are long ($>
> 15\text{–}20\,\text{cm}$) or deck testing shows noticeably shorter range when
> Wi-Fi is actively streaming.

#### 5. Architectural Conclusion & Mitigation Accountability

Combining these open-source findings yields a clear first-choice design for
HALMET: **a Class A superheterodyne receiver wired directly via 3 short wires
to HALMET's 2x10 header and decoded by ESP32 Hardware RMT** (with optional
$100\,\text{nF} + 10\,\mu\text{F}$ VCC decoupling only if field testing shows
Wi-Fi range degradation). It requires only **1 HALMET GPIO**, supports **any
4-, 6-, 8-, or 15-button EV1527 fob**, keeps 20-bit ID whitelisting in HALMET
software/NVS, eliminates Wi-Fi ISR jitter via RMT silicon, and costs only
$€2\text{–}€10$.

The matrix below summarizes which mitigations live inside each receiver class
vs. HALMET firmware and physical wiring:

| Receiver Class | Mitigates Wi-Fi CPU ISR Jitter Onboard? | Required HALMET Firmware / Wiring Mitigations |
| :--- | :--- | :--- |
| **Class A** (Raw OOK Superhet — **Recommended First Choice**) | **No.** Outputs raw timing-sensitive OOK pulses. | **Firmware (Required):** Use ESP32 Hardware [**RMT**][esp-rmt] (`RCSwitchRmt` / ESP-IDF RMT) instead of software `rc-switch`.<br>**Wiring:** Keep leads short ($< 10\,\text{cm}$) and separate antenna from ESP32 Wi-Fi trace; $100\,\text{nF} + 10\,\mu\text{F}$ VCC decoupling is **optional** (add only if Wi-Fi reduces range). |
| **Class B** (HW EV1527 Decoder, e.g., TEL0142 / RX480E-4) | **Yes.** Dedicated onboard decoder MCU handles all pulse timing off the ESP32. | **Firmware:** Standard `digitalRead()` only (no RMT needed).<br>**Wiring:** Separate antenna from ESP32 Wi-Fi trace; external VCC decoupling is **optional**. |
| **Class C** (SPI / UART, e.g., TI CC1101 / UART Bridge) | **Yes.** Hardware SPI/UART FIFO buffers structured bytes independently of Wi-Fi ISRs. | **Firmware:** Standard hardware `SPI` or `Serial2` reads.<br>**Wiring:** Separate 433 MHz antenna from ESP32 Wi-Fi trace; external VCC decoupling is **optional**. |

[ak-evo]: https://github.com/AK-Homberger/ESP32-Evo-Remote-Pilot-NMEA2000

[rc-switch]: https://github.com/sui77/rc-switch

[esp-rmt]:
https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/peripherals/rmt.html

[esphome-rmt]: https://esphome.io/components/remote_receiver/

[uparu-rmt]: https://github.com/Upartech/RCSwitchRmt

[flo90-rmt]: https://github.com/flo90/ESP32-RCSWITCH

[omg-rf]: https://docs.openmqttgateway.com/setitup/rf.html

[whadda-git]:
https://github.com/WhaddaMakers/Long-range-433MHz-RF-wireless-module-set

[esp-hw]:
https://docs.espressif.com/projects/esp-hardware-design-guidelines/en/latest/esp32/pcb-layout-design.html

[sfe-cap]: https://learn.sparkfun.com/tutorials/capacitors/application-examples

[ti-scaa048]: https://www.ti.com/lit/an/scaa048/scaa048.pdf

### 3.4 Wiring Details for the Chosen Solution (Class A + HALMET)

Per the official [Hat Labs HALMET Hardware & GPIO
Reference](https://docs.hatlabs.fi/halmet/hardware/#gpio-reference):

* **Expansion Header (Ships Unpopulated):** HALMET breaks out 13 unused ESP32
  GPIOs plus core `3V3` and `GND` onto an **unpopulated 2x10 pin 2.54 mm
  through-hole footprint** (bare plated holes on the PCB—no male header pins
  are soldered at the factory). On this footprint, **`3V3`, `GND`, and `GPIO
  17` sit directly adjacent to each other**, making `GPIO 17` the cleanest
  default RMT RX pin.
* **Recommended Free GPIOs:** Connect the Class A receiver `DATA` output to a
  clean, non-strapping, RMT-capable pin—preferably **GPIO 17** (adjacent to
  `3V3` and `GND`), or **GPIO 16, GPIO 32, or GPIO 33** (or input-only **GPIO
  34, 35, 36, 39**). Avoid strapping pins (GPIO 0, 2, 12, 15) and allocated
  peripherals (CAN 18/19, I2C 21/22, 1-Wire 4, DI1–DI4 on 23/25/26/27).
* **NMEA 2000 Isolation Compliance:** Because the RF receiver sits inside
  HALMET's enclosure and communicates over an RF air gap (sharing **no** wired
  ground with any external boat circuit), powering it from HALMET's core 3.3 V
  rail remains **100% NMEA 2000 compliant**.
* **Logic Voltage & Antenna:** Prefer **3.3 V-native** receivers so `DATA`
  wires directly to the ESP32 GPIO. If using a 5 V-only receiver, insert a
  resistor voltage divider ($10\,\text{k}\Omega$ series + $20\,\text{k}\Omega$
  to GND) on `DATA` to step 5 V down to $5\,\text{V} \times \frac{20}{10 + 20}
  \approx 3.33\,\text{V}$ (safely below the ESP32's $3.6\,\text{V}$ GPIO max).
  Solder a **$17.3\,\text{cm}$ quarter-wave whip antenna** ($\lambda / 4$ at
  433.92 MHz, straight 22 AWG insulated wire) or external SMA pigtail routed
  away from HALMET's ESP32 PCB trace antenna.
* **Recommended Day-1 Baseline (Direct 3-Wire Hookup, No External Caps):**
  Because HALMET's 2x10 GPIO header consists of bare plated through-holes, a
  female-to-female jumper cable **cannot** plug directly into HALMET by itself
  (and pushing bare male pins loosely into unsoldered holes is unreliable under
  marine vibration). Terminate the HALMET side in one of two ways (keeping
  total wire length $< 10\,\text{cm}$):
  1. **Solder a 2.54 mm Male Pin Header onto HALMET (Most Serviceable):**
     Solder a standard 2.54 mm male pin header (either a full 2x10 strip or
     just a small 3-pin/2x2 header across the adjacent `3V3`, `GND`, and `GPIO
     17` holes), then connect to the receiver's male pins with a short keyed
     **3-pin female-to-female 2.54 mm jumper cable**.
  2. **Solder a 3-Wire Female Pigtail Directly into HALMET's Through-Holes
     (Lowest Profile):** Cut one end off a 3-pin female 2.54 mm jumper cable,
     solder the 3 stripped leads directly into HALMET's `3V3`, `GND`, and `GPIO
     17` through-holes, and plug the intact 3-pin female housing onto the
     receiver's male header.
  - **Pin-Order Check:** On **Whadda WPI469**, the male header pins are ordered
    `VCC | DATA | GND`, whereas HALMET's adjacent holes are `3V3` / `GND` /
    `GPIO 17`—verify and swap the `DATA` and `GND` leads in the connector
    housing rather than using a straight-through ribbon. Keep the receiver away
    from HALMET's ESP32 PCB trace antenna and deck-test with SensESP Wi-Fi
    actively streaming.
* **Optional VCC Decoupling ($100\,\text{nF} + 10\,\mu\text{F}$):** Only needed
  if your jumper leads exceed $15\text{–}20\,\text{cm}$ or deck testing reveals
  shorter range while Wi-Fi is active. When added, wire both capacitors **in
  parallel across the RF module's `VCC` and `GND` pins** (within
  $5\text{–}10\,\text{mm}$ of the receiver PCB):
  - **$100\,\text{nF}$ ($0.1\,\mu\text{F}$) ceramic capacitor** (non-polarized,
    X7R/MLCC): shunts MHz switching/RF noise straight to ground.
  - **$10\,\mu\text{F}$ electrolytic capacitor** (polarized: `+` lead to `VCC`,
    `-` stripe lead to `GND`, rated $\ge 10\,\text{V}$): buffers millisecond
    voltage sags during ESP32 Wi-Fi bursts.

```
   Option A: 3.3 V-Native Class A Receiver (e.g., Whadda WPI469 / RXB6)
   ====================================================================

   HALMET 2x10 GPIO Pads                           433.92 MHz RX Module
   (Solder header or pigtail)                      (3-pin male header)
   +----------------------+                        +-------------------+
   |                  3V3 +-------+--------+------>+ VCC               |
   |                      |       :        :       |                   |
   |                      |    [10uF]  [100nF]     |  (Caps optional;  |
   |                      |   (opt +)   (opt)      |   mount <= 10 mm  |
   |                      |       :        :       |   if needed)      |
   |                  GND +-------+--------+------>+ GND               |
   |                      |                        |                   |
   |     GPIO 17 (RMT RX) +<-----------------------+ DATA              |
   |                      |                        |                   |
   |    GPIO 32 (Optional)+--->[ Piezo Buzzer ]    | ANT o~~~ 17.3 cm  |
   +----------------------+          |             +-------------------+
                                    GND

   Option B: 5 V-Only Class A Receiver DATA Level Shifter (e.g., RFM210LCF)
   ========================================================================

   RF Module DATA (0-5 V) ----[ 10 kOhm ]----+----> HALMET GPIO 17 (0-3.33 V)
                                             |
                                        [ 20 kOhm ]
                                             |
                                         HALMET GND
```

#### Physical Integration Example: Whadda WPI469 (Direct or With Optional Caps)

The **Whadda WPI469** receiver module ($37 \times 25\,\text{mm}$ including its
3-pin 2.54 mm male header: `VCC`, `DATA`, `GND`) already includes an integrated
PCB antenna (no separate wire whip required inside an ABS enclosure), onboard
SMD bypass capacitors, and native 3.3 V operation.

* **Default (No External Capacitors):** Either solder a **2.54 mm male pin
  header** into HALMET's adjacent `3V3`, `GND`, and `GPIO 17` through-holes and
  connect a short ($< 10\,\text{cm}$) **3-pin female-to-female 2.54 mm jumper
  cable** (matching `VCC`/`DATA`/`GND` pin order), **or** solder a 3-wire
  female pigtail directly into those three HALMET holes and plug its female
  housing onto the WPI469's male header. Secure the WPI469 flat inside the ABS
  enclosure lid/sidewall with **3M VHB foam tape** away from HALMET's ESP32
  antenna.
* **If Deck Testing Shows Wi-Fi Range Loss (Adding Optional Decoupling):** Use
  one of three clean, vibration-resistant methods to attach $100\,\text{nF} +
  10\,\mu\text{F}$:

1. **Method 1 — Mini 2.54 mm Perfboard Carrier (Recommended — Cleanest &
   Serviceable):**
   - Cut a small piece of standard **2.54 mm perfboard** ($\approx 20 \times
     30\,\text{mm}$).
   - Solder a **3-pin 2.54 mm female header socket** onto the perfboard so the
     Whadda WPI469 plugs in securely and remains field-replaceable.
   - Immediately adjacent to the socket's `VCC` and `GND` pads (within
     $5\,\text{mm}$), solder the **$100\,\text{nF}$ ceramic capacitor**
     (non-polarized) and the **$10\,\mu\text{F}$ radial electrolytic
     capacitor** (`+` leg to `VCC`, `-` stripe to `GND`) in parallel across the
     `VCC` and `GND` copper pads.
   - Run a 3-conductor wire harness (22–24 AWG stranded) from the perfboard to
     HALMET's `3V3`, `GND`, and `GPIO 17`—either soldered directly into
     HALMET's through-holes or terminated in a keyed **3-pin female 2.54 mm
     housing** plugged onto a soldered male header on HALMET.
   - Fix the perfboard + WPI469 flat against the inside lid or opposite wall of
     HALMET's ABS enclosure using **3M VHB foam tape** or nylon standoffs,
     keeping the WPI469's PCB antenna away from HALMET's ESP32 Wi-Fi antenna.

```
   Whadda WPI469 Perfboard Carrier (Top View, ~20 x 30 mm)
   =======================================================

   +-------------------------------------------------------+
   |  [ Whadda WPI469 RX Module (32 x 25 mm PCB + Ant) ]   |
   +-------------------+---+---+---+-----------------------+
                       |VCC|DAT|GND|  <-- Plugs into 3-pin
   +-------------------+---+---+---+--+   female header on
   |  Perfboard        |   |   |   |  |   perfboard
   |   3V3 from HALMET *---+   |   |  |
   |                   |  [100nF]  |  |  <-- Ceramic cap
   |                   +-------*---+  |      (<= 5 mm away)
   |                   |  [+ 10uF] |  |  <-- Electrolytic
   |                   +-------*---+  |      (+ to VCC)
   |   GND from HALMET *-------+---+  |
   |  GPIO17 to HALMET *-------+      |
   +----------------------------------+
```

2. **Method 2 — Direct Back-Side Solder on the WPI469 Header Pads (Minimal
   Size, No Perfboard):**
   - On the underside of the Whadda WPI469 PCB, trim the leads of a small
     radial $100\,\text{nF}$ ceramic cap and a miniature $10\,\mu\text{F}$
     electrolytic cap to $\sim 5\,\text{mm}$, fold them flat against the board,
     and solder both directly onto the exposed `VCC` and `GND` header solder
     pads (verifying `DATA` is not bridged and `10 µF` polarity is correct).
   - Strain-relieve both capacitor bodies to the PCB with a small dab of
     neutral-cure RTV silicone or hot glue, then connect to HALMET's `3V3`,
     `GND`, and `GPIO 17` via a soldered male header + 3-pin female jumper or a
     soldered 3-wire female pigtail.
3. **Method 3 — Solderless WAGO 221-415 Tap (No Soldering on Receiver/Caps):**
   - Connect leads from HALMET's soldered `3V3`/`GND` header pins (or soldered
     pigtail leads) and female-to-stripped jumper leads from the WPI469's `VCC`
     and `GND` pins into two **5-port WAGO 221-415** lever nuts snapped into a
     **WAGO 221-500** mounting carrier inside the box: one lever for HALMET
     `3V3`/`GND`, one for WPI469 `VCC`/`GND`, one for the $100\,\text{nF}$
     lead, and one for the $10\,\mu\text{F}$ lead.
   - *Trade-off:* No soldering on the receiver or capacitors and mechanically
     solid on a boat, though the extra $3\text{–}5\,\text{cm}$ of lead length
     reduces high-frequency MHz filtering effectiveness compared to Methods 1
     and 2.

### 3.5 Single-Button (1-to-1) vs. Multi-Function Multiplexing over RF

* **Dedicated 1-to-1 Mapping (6- or 8-Button Fobs):** With an 8-button RF fob
  (and Class A + RMT on HALMET), every command (`+1`, `-1`, `+10`, `-10`, `Tack
  L`, `Tack R`, `Auto`, `Standby`) maps to its own physical button via marine
  vinyl labels—eliminating multi-click complexity completely.
* **Multiplexing on Compact 4- or 6-Button Fobs:** Because EV1527 transmits
  continuous frame bursts while held and stops immediately on release (with
  zero sleep-wake lag), HALMET detects button release via a simple inter-frame
  timeout ($\approx 100\text{–}120\,\text{ms}$ without a repeated frame):
  1. **Short Press vs. Long Press:** Works cleanly on every EV1527 fob because
     the fob has no smart firmware hijacking held keys (unlike BLE media fobs).
  2. **Multi-Tap (Single / Double Tap):** Works reliably with **zero dropped
     first-click wake delay**.
  3. **Sequential Prefix / Modal Shift:** 100% universal across all RF fobs;
     ideal two-step safety barrier for AutoTack on 4- or 6-button fobs.
  4. **Simultaneous Multi-Key Chords:** Works *only* if the fob's EV1527 PCB
     routes separate buttons to distinct bits of the 4-bit data nibble
     (`D0–D3`) so two held keys produce a bitwise OR code; must be bench-tested
     per fob.
  5. **Hold-to-Repeat:** Naturally bounded by RF frame timeout—if the user
     walks out of range, frames stop arriving within $\sim 120\,\text{ms}$,
     inherently preventing the BLE "stuck Key-Down" hazard.

### 3.6 Verified Hardware List (RF Receivers & Handheld Remotes)

#### Verified 433.92 MHz Receiver Modules Compatible with HALMET

Avoid ultra-cheap superregenerative modules (`XY-MK-5V`), which suffer from
poor selectivity and RF drift; always use a **superheterodyne** front-end:

| Module / IC | Receiver Class & Wire Data Format | Built-In Wi-Fi ISR Mitigation? | Supply & Sensitivity | Verified Source | Integration Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Whadda WPI469 (ASK/OOK Kit)** | **Class A** — Raw 1-wire OOK pulses + static noise | **No** (use ESP32 Hardware RMT; optional VCC decoupling) | **3.3–5 V native**, $-110\,\text{dBm}$ | [GoTronic France (Ref 40212)](https://www.gotronic.fr/art-module-rf-433mhz-e-r-40212.htm) | **Top pick for France:** Direct 3.3 V wiring to HALMET 2x10 header (2.54 mm pins); onboard PCB antenna; includes TX board for clone fobs. |
| **HopeRF RFM210LCF-433D-A** | **Class A** — Raw 1-wire OOK pulses + static noise | **No** (use ESP32 Hardware RMT; optional VCC decoupling) | 4.5–5.5 V, $-114\,\text{dBm}$ | [GoTronic France (Ref 36679)](https://www.gotronic.fr/art-recepteur-am-ask-ook-433-92-rfm210lcf-36679.htm) | Very low cost (€2.07 TTC), high sensitivity; needs 5 V + $10\,\text{k}\Omega / 20\,\text{k}\Omega$ divider on DATA. |
| **M5Stack Unit RF433R (SYN531R)** | **Class A** — Raw 1-wire OOK pulses + static noise | **No** (use ESP32 Hardware RMT; optional VCC decoupling) | 5 V Grove, $-109\,\text{dBm}$ | [M5Stack Unit RF433R Docs](https://docs.m5stack.com/en/unit/Unit_RF433R) (Mouser `170-U113`) | Enclosed plastic housing with PCB antenna; clean mounting inside HALMET box. |
| **RXB6 (SYN470R / SYN480R)** | **Class A** — Raw 1-wire OOK pulses + static noise | **No** (use ESP32 Hardware RMT; optional VCC decoupling) | **3.0–5.5 V native**, $-116\,\text{dBm}$ | Widely stocked on EU maker shops (used in [`AK-Homberger`][ak-evo]) | Community reference superheterodyne board; direct 3.3 V operation; add $17.3\,\text{cm}$ whip. |
| **DFRobot Gravity TEL0142** | **Class B** — Hardware EV1527 decoder (1 clean HIGH/LOW pin) | **Yes** (onboard MCU decodes pulses; optional VCC decoupling) | **3.3–5 V native**, 15 m indoor | [GoTronic France (Ref 34382)](https://www.gotronic.fr/art-recepteur-sans-fil-gravity-tel0142-34382.htm) | **1-channel only** (cannot distinguish multiple autopilot buttons; illustrates Class B architecture). |
| **4-Ch EV1527 Decoder (e.g., RX480E-4)** | **Class B** — Hardware EV1527 decoder (4 clean HIGH/LOW pins `D0–D3`) | **Yes** (onboard MCU decodes pulses; optional VCC decoupling) | **3.3–5 V native**, $-108\,\text{dBm}$ | Widely stocked generic EV1527 learning receiver boards | Zero ESP32 timing code; uses 4 HALMET GPIOs (or isolated DI1–DI4); limited to 4 channels unless multiplexed. |
| **TI CC1101 / EV1527-to-UART Bridge** | **Class C** — Structured binary bytes over SPI FIFO or UART RX | **Yes** (hardware SPI/UART FIFO buffers bytes) | **3.3 V native** (CC1101), $-116\,\text{dBm}$ | [TI CC1101 Product Page][ti-cc1101] | Supports arbitrary 4/6/8-button fobs with zero ESP32 pulse timing; higher SPI register setup effort (CC1101). |

#### Verified 433.92 MHz Handheld Remotes

Unlike Bluetooth, **rugged multi-button 433.92 MHz EV1527/PT2262 handheld
keyfobs** are ubiquitous across marine, automotive, crane, and access-control
suppliers (€8–€35):

| RF Remote Category | Protocol & Buttons | Waterproof? | Verified Product Pages | Marine Assessment |
| :--- | :--- | :--- | :--- | :--- |
| **6-Button Waterproof 433 MHz Marine Fob** | 433.92 MHz fixed random code (EV1527, 6 keys) | **Yes** (sealed waterproof marine housing) | [Nauti-Control 6-Button Waterproof RF Remote][nc-6btn] | Dedicated tactile keys for `+1`, `-1`, `+10`, `-10`, `Auto`, `Standby` (with AutoTack via combo/shift). |
| **8-Button 433 MHz Multi-Function Fob** | 433.92 MHz fixed random code (EV1527, 8 keys) | **No** (splash-prone; use pouch if exposed) | [Nauti-Control 8-Button 433 MHz Remote][nc-8btn] | Full 1-to-1 dedicated mapping for all 8 commands (`+1`, `-1`, `+10`, `-10`, `Tack L`, `Tack R`, `Auto`, `Standby`) via vinyl stickers. |
| **4-Button Waterproof EV1527 Keyfob** | 433.92 MHz EV1527 / cloneable 4-key fob | **Yes** (IP65–IP67 silicone-sealed variants) | Widely stocked at EU hardware/maker shops (used in [`AK-Homberger`][ak-evo]) | Compact pocket/lanyard fob; uses multi-function methods (Section 3.5) to cover all 8 commands. |

[nc-6btn]:
https://nauti-control.com/product/6-button-waterproof-wireless-remote-custom-program-for-wireless-st/

[nc-8btn]:
https://nauti-control.com/product/8-button-433mhz-remote-custom-program-for-st-wireless/

---

## 4. Comparison: Option 1 (BLE) vs. Option 2 (433.92 MHz RF)

| Engineering Dimension | Option 1: 2.4 GHz BLE (HID / BTHome) | Option 2: 433.92 MHz Sub-GHz RF (EV1527) |
| :--- | :--- | :--- |
| **HALMET Hardware Effort** | **Zero external hardware.** Uses onboard ESP32 BLE radio. | **Low.** Wire 3 pins (3.3 V, GND, DATA) + $17.3\,\text{cm}$ wire antenna on HALMET's 2x10 GPIO header (€2–€10). |
| **RF Propagation & Marine Range** | **Moderate (8–15 m).** $\lambda \approx 12.5\,\text{cm}$; heavily absorbed by water spray, wet sails, bodies, and metal bulkheads. | **Superior (30–50 m).** $\lambda \approx 69\,\text{cm}$; **$14.9\,\text{dB}$ lower free-space path loss** per Friis ($20\log_{10}(2400/433.92)$) and far better mast/bulkhead diffraction. |
| **First-Click Wake Latency** | **HID:** $200\,\text{ms}\text{–}2+\,\text{s}$ wake/re-bond lag; often drops first click.<br>**BTHome:** Instant ($< 100\,\text{ms}$). | **Instant ($50\text{–}100\,\text{ms}$).** Connectionless burst transmission on every press; zero wake-up lag. |
| **ESP32 Wi-Fi Coexistence & RAM** | **Shared 2.4 GHz Radio + RAM Cost.** Time-division multiplexing with SensESP Wi-Fi; NimBLE uses ~35–50 KB DRAM. | **Zero 2.4 GHz Radio Conflict & Zero BLE RAM.** Requires hardware **RMT** decoding (optional VCC decoupling only if Wi-Fi reduces range). |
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
| **SeaTalk1 Converter** | Bridges legacy Raymarine S1/S2/S3 course computers | [Raymarine E22158 Converter Kit](../../parts/E22158.md) |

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
* [Espressif ESP32 Hardware Design Guidelines (PCB Layout & Decoupling)](
  https://docs.espressif.com/projects/esp-hardware-design-guidelines/en/latest/esp32/pcb-layout-design.html)
* [SparkFun Capacitors Guide (Decoupling / Bypass Applications)](
  https://learn.sparkfun.com/tutorials/capacitors/application-examples)
* [TI Application Note SCAA048 (Bypass Capacitor Selection)](
  https://www.ti.com/lit/an/scaa048/scaa048.pdf)
* [Texas Instruments CC1101 Sub-1 GHz RF Transceiver](
  https://www.ti.com/product/CC1101)
* [rc-switch Arduino 433 MHz OOK/EV1527 Library (`sui77/rc-switch`)](
  https://github.com/sui77/rc-switch)
* [Upartech RCSwitchRmt (ESP32 RMT Redesign of rc-switch)](
  https://github.com/Upartech/RCSwitchRmt)
* [flo90 ESP32-RCSWITCH (ESP-IDF RMT EV1527/HX2262 Decoder)](
  https://github.com/flo90/ESP32-RCSWITCH)
* [ESPHome Remote Receiver Component (ESP32 RMT + rc_switch)](
  https://esphome.io/components/remote_receiver/)
* [OpenMQTTGateway 433 MHz RF Receiver Setup Guide](
  https://docs.openmqttgateway.com/setitup/rf.html)
* [Whadda WPI469 Official Arduino `rc-switch` Example Repository](
  https://github.com/WhaddaMakers/Long-range-433MHz-RF-wireless-module-set)
* [AK-Homberger ESP32 Evolution Remote Pilot (433 MHz RXB6 + Wi-Fi Caveats)](
  https://github.com/AK-Homberger/ESP32-Evo-Remote-Pilot-NMEA2000)

---

## 8. Glossary

### ASK and OOK

* **ASK (Amplitude-Shift Keying):** A digital radio modulation technique that
  encodes binary data by varying the **amplitude** (signal strength) of a
  continuous high-frequency carrier wave (here, 433.92 MHz) while keeping its
  frequency and phase constant.
* **OOK (On-Off Keying):** The simplest binary special case of ASK, where the
  carrier wave is switched completely **ON** (full amplitude, representing a
  `HIGH` baseband pulse) or completely **OFF** (zero amplitude, representing a
  `LOW` baseband gap)—conceptually identical to Morse code over radio.
* **Why 433 MHz Keyfobs Use OOK/ASK:** Transmitter hardware is tiny and
  inexpensive (often a single SAW resonator + transistor stage), and the radio
  consumes near-zero power during the `OFF` intervals.
* **Trade-Off:** Because information lives in signal amplitude, OOK/ASK is more
  sensitive to amplitude interference and broadband static than frequency
  modulation (FSK). When no transmitter is active, a Class A OOK receiver's
  Automatic Gain Control (AGC) ramps sensitivity to maximum and outputs random
  digital static until a real carrier arrives and quiets the channel.

### ESP-IDF (Espressif IoT Development Framework)

**IDF** stands for **IoT Development Framework**—Espressif's official,
open-source C/C++ software development kit (SDK) and low-level hardware driver
suite for ESP32 microcontrollers (providing the Wi-Fi, BLE, CAN/TWAI, NVS
flash, and RMT peripheral drivers). **Arduino-ESP32**—and therefore **SensESP**
running on HALMET—is built *on top of* ESP-IDF (for example, Arduino-ESP32 v3.x
wraps ESP-IDF v5.x). That is why HALMET firmware can directly call native
ESP-IDF APIs such as `driver/rmt_rx.h` alongside standard Arduino and SensESP
code, and why libraries targeting older ESP-IDF v3/v4 drivers (`driver/rmt.h`)
differ from modern ESP-IDF v5+ libraries.

### EV1527

A widely used **One-Time Programmable (OTP) learning-code RF encoder IC** (also
sold under compatible clones such as **RT1527**, **HS1527**, and **FP1527**)
found inside most modern 433.92 MHz handheld keyfobs. Each chip is
factory-burned with a fixed random **20-bit transmitter ID** ($2^{20} =
1{,}048{,}576$ unique addresses) plus **4 data bits** (`D0–D3`) representing up
to 15 non-zero button or key-combination codes. It transmits repeated 24-bit
unencrypted fixed-code frames preceded by a $1T/31T$ sync preamble. EV1527
largely replaced older **PT2262 / HX2262** encoder chips, which used physical
DIP switches or solder bridges to set a much smaller tri-state address space.

### FreeRTOS (Free Real-Time Operating System)

A lightweight, open-source **real-time operating system (RTOS) kernel** built
into ESP-IDF and always running underneath Arduino-ESP32 and SensESP on
HALMET's dual-core ESP32. FreeRTOS lets multiple independent **tasks** run
concurrently across both CPU cores with deterministic priority scheduling and
thread-safe queues—for example, running the ESP32 Wi-Fi stack on Core 0 while
SensESP, NMEA 2000 CAN messaging, and an `RCSwitchRmt` receive task run on Core
1. Using a dedicated FreeRTOS task plus a buffered queue ensures bursts of
   Wi-Fi or web-UI activity do not block or drop incoming 433 MHz button
   presses.

### IC (Integrated Circuit)

A miniaturized electronic circuit (often called a **chip** or **microchip**)
fabricated onto a single small piece of semiconductor silicon and housed in a
plastic package with metal pins. In this document, examples include the
**EV1527** encoder IC inside a handheld keyfob, the **RF demodulator IC** on a
433 MHz receiver PCB, and the **TI CC1101** transceiver IC.

### ISR (Interrupt Service Routine)

A short, high-priority CPU callback function triggered immediately by a
hardware event—such as a voltage edge on a GPIO pin (via `attachInterrupt()`),
a hardware timer tick, or an incoming Wi-Fi radio packet—which temporarily
pauses normal program execution until the routine finishes. On a Class A 433
MHz receiver, using a software GPIO ISR (as classic `sui77/rc-switch` does)
forces the CPU to jump into an ISR thousands of times per second on idle AGC
static; when higher-priority ESP32 Wi-Fi ISRs preempt or delay those GPIO
interrupts by even $100\text{–}200\,\mu\text{s}$, measured EV1527 pulse widths
skew and valid frames are dropped. Hardware **RMT** solves this by recording
edges in silicon without per-edge CPU ISRs.

### PWM Bit

Short for **Pulse-Width-Modulated Bit**. Instead of relying on an absolute
clock rate to decide whether a signal is `0` or `1`, each binary bit is encoded
by the **width (duration) ratio** of a `HIGH` pulse followed by a `LOW` pause
within a fixed bit window (4 base clock ticks $4T$ in EV1527):

* **Logic `0`:** Short `HIGH` ($1T$, 25% duty cycle) + Long `LOW` ($3T$).
* **Logic `1`:** Long `HIGH` ($3T$, 75% duty cycle) + Short `LOW` ($1T$).

Because every bit always contains a rising edge and a falling edge, and the
receiver checks the *ratio* ($1:3$ vs. $3:1$) rather than an exact baud rate,
EV1527 tolerates inexpensive, slightly drifting RC oscillators inside cheap
keyfobs—provided the receiver measures each pulse duration accurately to within
a few tens of microseconds.

### rc-switch

An overloaded term in the 433 MHz ecosystem that refers to **two distinct
things** depending on context:

1. **The Classic Arduino Library ([`sui77/rc-switch`][rc-switch]):** An
   open-source Arduino library that captures raw OOK edges in software using
   `attachInterrupt()` + `micros()` and decodes common fixed-code RF remote
   protocols. Because it relies on CPU interrupts for every edge, it suffers
   from timing jitter on an ESP32 when Wi-Fi is active.
2. **The `rc_switch` Protocol Family (Layer 2 Decoder):** The set of standard
   OOK pulse-width timing tables (EV1527, PT2262, HX2262, SC5262, etc.)
   popularized by `sui77/rc-switch`. Modern ESP32 projects such as **ESPHome
   (`remote_receiver`)** and **`Upartech/RCSwitchRmt`** implement this Layer 2
   protocol decoder on top of **ESP32 Hardware RMT** capture—avoiding the
   software-ISR pitfalls of the original Arduino library.

### RMT (Remote Control Transceiver)

A dedicated **hardware peripheral built into ESP32 microcontrollers**
originally designed to transmit and receive infrared (IR) remote control pulses
(NEC, RC5, etc.), and equally well suited to 433 MHz OOK/ASK baseband signals.
In RX mode, RMT uses independent hardware timers, a configurable **hardware
glitch filter** (to discard sub-threshold AGC static spikes), and a dedicated
**RAM ring buffer** to record microsecond `HIGH`/`LOW` pulse pairs without CPU
involvement. The ESP32 CPU is only notified once a complete burst (or idle
timeout) is captured, making pulse measurement immune to Wi-Fi interrupt
jitter.

### Superheterodyne Receiver

A radio receiver architecture that mixes the incoming 433.92 MHz RF signal with
a crystal-stabilized **local oscillator** to shift it down to a fixed, lower
**Intermediate Frequency (IF)**, where sharp bandpass filters (typically SAW or
ceramic filters) isolate the exact channel before demodulation. Compared to
cheap **superregenerative** receivers (which use a single noisy, frequency-
drifting oscillator), superheterodyne receivers deliver far better
**selectivity** (rejecting nearby interference such as 2.4 GHz Wi-Fi harmonics
or marine VHF), **frequency stability** across temperature changes, and higher
**sensitivity** ($-110\text{ to }-114\,\text{dBm}$)—making them the recommended
choice for reliable marine 433 MHz reception.
