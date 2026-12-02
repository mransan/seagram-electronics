# Device Identifier
* **manufacturer:** Hat Labs
* **part number:** HALMET
* **price (date in dd-mm-yyyy format):** €40.16 EUR / ~$44.00 USD (Current as
  of 09-11-2026)
* **manufacturer link:** [Hat Labs Official HALMET Product Page](
  https://shop.hatlabs.fi/products/halmet)
* **manual download link:** [Hat Labs Documentation Portal](
  https://docs.hatlabs.fi/halmet/)
* **description (50 words max):** HALMET (Hat Labs Marine Engine & Tank
  Interface) is an open-source ESP32 development board designed for boat
  engine, tank, and network monitoring. It features native NMEA 2000 CAN,
  isolated analog and digital inputs, wide 5–32V power input, and Wi-Fi
  telemetry streaming.

# Technical Specifications

* **Microcontroller:** Espressif ESP32-WROOM-32E (Dual-core Xtensa 32-bit LX6 @
  240 MHz, 520 KB SRAM, 16 MB Flash memory)
* **Wireless Connectivity:** 2.4 GHz Wi-Fi (802.11 b/g/n) and Bluetooth v4.2 /
  BLE
* **Input Supply Voltage:** 5 V to 32 V DC (tolerant of nominal 12 V and 24 V
  marine electrical systems; accepts 6–32 V per hardware design specs)
* **Integrated Buck Power Supply:** High-efficiency switching regulator
  delivering up to 2 A continuous output current
* **Power Consumption:** Typical ~90 mA at 12 V DC (~1.1 W) with active Wi-Fi
* **Power Protection:**
  * 500 mA self-resetting polyfuse (PolySwitch)
  * Reverse polarity protection diode
  * Transient Voltage Suppressor (TVS) overvoltage and ESD diodes
  * Two-stage electromagnetic noise filtering
* **Galvanic Isolation:** Galvanic isolation barrier between sensor inputs
  (analog inputs via ADS1115 and digital inputs D1–D4) and the core ESP32 /
  power domain using digital isolators (for I2C and digital inputs) and an
  isolated DC/DC converter
* **Analog Inputs (A1–A4):**
  * 4 channels via 2-pin pluggable terminal blocks (Phoenix MC 3.81 mm)
  * 16-bit Texas Instruments ADS1115 ADC (on the isolated section)
  * Active measurement range: 0 to 33 V DC; voltage tolerance: -32 V to +32 V
    DC
  * Built-in low-pass filtering: 160 Hz cutoff frequency
  * Constant-Current Source (CCS): Selectable 10 mA constant-current excitation
    per channel via onboard jumper pins (for 0–300 Ω resistive sensors)
  * Optional low-pass filtering: Solder jumpers on the bottom side can engage
    an additional 2.3 kHz low-pass filter
  * ADS1115 I2C address selection solder jumpers on the bottom side
* **Digital Inputs (D1–D4):**
  * 4 channels via 2-pin pluggable terminal blocks (Phoenix MC 3.81 mm)
  * ESP32 pin mappings: D1 (GPIO 23), D2 (GPIO 25), D3 (GPIO 27), D4 (GPIO 26)
  * Voltage tolerance: -32 V to +32 V DC
  * Schmitt trigger input buffers: threshold voltage ~1.55 V with ~0.7 V
    hysteresis
  * Configurable pull-up / pull-down: Solder jumpers on the bottom side allow
    enabling internal 100 kΩ pull-up or pull-down resistors per channel
  * Optimized for engine tachometers (alternator W-terminal), alarm contacts,
    and flow meters
* **CAN / NMEA 2000 Interface:**
  * 4-pin pluggable terminal block (Phoenix MC 3.81 mm: V+, V-, CAN_H, CAN_L)
  * Hardware transceiver tied to ESP32 TWAI (CAN TX: GPIO 19, CAN RX: GPIO 18)
  * Dedicated activity status LEDs for RX and TX CAN bus traffic
  * Selectable 120 Ω bus termination solder jumper (disabled by default; do not
    enable on a terminated NMEA 2000 backbone)
* **Status LEDs and Controls:**
  * Red power LED (illuminates when 3.3V rail is active)
  * Blue user-programmable LED (GPIO 2)
  * Reset button
  * Boot / download button (GPIO 0)
* **Peripheral Expansion:**
  * I2C: 4-pin SparkFun Qwiic / STEMMA QT connector and 4-pin 2.54 mm header
    (SDA: GPIO 21, SCL: GPIO 22)
  * 1-Wire: 3-pin 2.54 mm header footprint (DQ: GPIO 4 with onboard pull-up and
    ESD protection; unpopulated by default to prevent enclosure interference)
  * Isolated Power Output: Header offering isolated 3V3 and GND rails
  * General GPIO / JTAG: 2x10 pin 2.54 mm header breaking out 13 unused GPIOs
* **Enclosure Compatibility:** Form factor fits standard 100 × 68 × 50 mm
  waterproof enclosures (same footprint as Hat Labs SH-ESP32 / SH-RPi boxes)

# Power Architecture and NMEA 2000 Isolation

A critical design consideration when deploying HALMET as a gateway or sensor
monitor is its power architecture and adherence to NMEA 2000 isolation rules.

```
+--------------------------------------------------------------------------+
|                     HALMET Power & Isolation Architecture                |
|                                                                          |
|   [ NMEA 2000 Backbone ] (12V DC NET-S / 0V NET-C)                       |
|           |                                                              |
|           v                                                              |
|   +------------------------------------------------------------------+   |
|   | 4-Pin Phoenix Terminal (NET-S, NET-C, CAN_H, CAN_L)              |   |
|   |  - 500 mA Polyfuse, Reverse Diode, TVS Diodes, EMC Filter        |   |
|   +---------------------------------+--------------------------------+   |
|                                     |                                    |
|                                     v                                    |
|   +------------------------------------------------------------------+   |
|   | Onboard Switching Buck Regulator (6V-32V -> 5V DC @ 2A Max)      |   |
|   +---------------------------------+--------------------------------+   |
|                                     |                                    |
|              +----------------------+----------------------+             |
|              | (5V / 3.3V Logic)                           |             |
|              v                                             v             |
|   +----------------------+                     +---------------------+   |
|   | Core System Domain   |                     | Isolated DC/DC      |   |
|   |  - ESP32-WROOM-32E   |                     | Converter           |   |
|   |  - Wi-Fi / BLE Radio |                     +----------+----------+   |
|   |  - CAN Transceiver   |                                | (Iso Power)  |
|   +----------+-----------+                                v              |
|              |                             +-------------------------+   |
|              | <=== Galvanic Isolation ===>| Sensor Input Domain     |   |
|              |      (Digital Isolators)    |  - ADS1115 16-bit ADC   |   |
|              |                             |  - 10 mA CCS Current    |   |
|              |                             |  - Pluggable Terminals  |   |
|              v                             +-------------------------+   |
|   [ Wi-Fi Telemetry Out ]                                                |
|   (Air gap - 100% isolated)                                              |
+--------------------------------------------------------------------------+
```

## Power Supply Confirmation from NMEA 2000
* **Direct N2K Power Transformation:** HALMET contains an onboard wide-input
  (6–32 V) switching buck converter that steps down the +12V DC rail from the
  NMEA 2000 network (NET-S) to 5V DC logic power. No external buck regulator or
  voltage step-down module is needed.
* **Integrated Protection:** Unlike DIY prototyping setups requiring external
  fuse blocks, HALMET integrates an onboard 500 mA self-resetting polyfuse,
  reverse polarity protection, and TVS overvoltage suppression directly at the
  N2K power input connector.
* **Galvanic Isolation Validation:** HALMET implements galvanic isolation
  between its sensor inputs (analog and digital screw terminals) and the core
  microcontroller/power circuit.
* **NMEA 2000 Compliance Rules:** Per Hat Labs guidelines and community
  discussions on N2K power isolation, powering the board from NMEA 2000 is
  fully safe and compliant when:
  1. The gateway streams telemetry over Wi-Fi (the radio link provides complete
     galvanic air isolation from laptops, phones, and tablets).
  2. Connected sensors are unpowered passive elements or share isolated
     grounds.
  3. No unisolated wired connections (such as unisolated USB to a computer
     connected to a different AC or DC ground) are connected simultaneously,
     which would introduce a ground loop bypassing the N2K single-point ground.

# Integration with External Systems

## Sensor & Peripheral Integration Guides

Detailed wiring, sourcing, and firmware integration guides for sensors and
peripherals connected to HALMET are maintained in
[`docs/HALMET-integration/`](../docs/HALMET-integration/):

* [Resistive Tank Level Sensors (KUS Water Level)](
  ../docs/HALMET-integration/resistive-tank-level-sensors.md)
* [1-Wire Marine Engine Temperature Probes](
  ../docs/HALMET-integration/1-wire-engine-temperature-probes.md)
* [Autopilot Remote Control](
  ../docs/HALMET-integration/autopilot-remote-control.md)
* [Marine Bilge Pump Monitoring](
  ../docs/HALMET-integration/bilge-pump-monitoring.md)
* [I2C Barometric Pressure Sensors](
  ../docs/HALMET-integration/i2c-barometric-pressure-sensors.md)
* [I2C IMU Heading & Heel Sensors](
  ../docs/HALMET-integration/i2c-imu-heading-heel-sensors.md)
* [Racor 230R Water-in-Fuel Sensor](
  ../docs/HALMET-integration/racor-water-in-fuel-sensor.md)

## I2C Sensor Bus Expansion and Daisy-Chaining

HALMET provides a single external I2C interface via both a **SparkFun Qwiic /
STEMMA QT 4-pin JST-SH connector** and an adjacent 4-pin 2.54 mm pitch header
(hardwired to ESP32 **GPIO 21 for SDA** and **GPIO 22 for SCL**).

When connecting multiple I2C sensors (such as BME280 barometric pressure,
ICM-20948/BNO085 9-DOF IMU, or compass modules), understanding bus topology,
addressing, and multiplexing requirements is essential.

```
                      I2C Sensor Daisy-Chaining Topology
+--------------------------------------------------------------------------+
|  HALMET Board                                                            |
|  - ESP32 Core (SDA: GPIO 21, SCL: GPIO 22)                               |
|  - ADS1115 ADC (Internal I2C Address: 0x48)                              |
|  - [ Qwiic Port 1 ] (3.3V, GND, SDA, SCL)                                |
+---------+----------------------------------------------------------------+
          | (Standard 4-pin Qwiic / STEMMA QT Cable)
          v
+------------------------+
| BME280 Environment    |
| - Address: 0x76 (or 77)|
| - [ Qwiic In  ] <------+
| - [ Qwiic Out ] -------+ (Daisy-chain cable)
+------------------------+
                         v
+------------------------+
| ICM-20948 9-DOF IMU   |
| - Address: 0x68 (or 69)|
| - [ Qwiic In  ] <------+
| - [ Qwiic Out ] -------+ (Daisy-chain to next sensor...)
+------------------------+
```

### 1. Can You Daisy-Chain I2C Sensors Directly?
**Yes, absolutely.** I2C (Inter-Integrated Circuit) is an open-drain,
shared-bus protocol designed specifically for multiple peripheral devices to
share the same two communication wires (SDA and SCL) in parallel:
* Most modern breakout sensors from SparkFun, Adafruit, and Pimoroni feature
  **two Qwiic / STEMMA QT ports** directly on the sensor PCB.
* You connect the first cable from HALMET's Qwiic port to the first sensor's
  `IN` port, and a second short Qwiic cable from that sensor's `OUT` port to
  the next sensor.
* If a sensor does not have a second port, you can use a passive, unpowered I2C
  splitter hub (such as the **SparkFun Qwiic MultiPort** or **M5Stack Grove
  Hub** with JST-SH adapters) to branch the single port into multiple parallel
  ports.

### 2. Do You Need an I2C Multiplexer to Avoid Message Conflicts?
**In most cases, NO multiplexer is required.**

I2C bus arbitration and message dispatch are controlled digitally by unique
**7-bit hardware addresses**:
* Every I2C transaction begins with the microcontroller broadcasting the target
  peripheral's 7-bit address.
* Only the device matching that address acknowledges and responds. All other
  sensors on the bus ignore the traffic.
* Therefore, as long as each connected sensor has a **different I2C address**,
  all sensors coexist cleanly on the same bus without data collisions or
  conflicts.

#### Standard Sensor Addresses in Marine Telemetry:
* **HALMET Internal ADS1115 ADC:** Default address `0x48` (configurable to
  `0x49`–`0x4B` via bottom solder jumpers).
* **BME280 Environmental Sensor (Pressure/Temp/Humidity):** Address `0x76` (or
  `0x77` via solder jumper).
* **BMP388 Precision Barometer:** Address `0x77` (or `0x76`).
* **ICM-20948 9-DOF IMU (Heeling/Pitch):** Address `0x68` (or `0x69`).
* **BNO085 9-DOF Attitude Sensor:** Address `0x4A` (or `0x4B`).
* **QMC5883L / HMC5883L Digital Compass:** Address `0x0D` or `0x1E`.

Because these common marine sensors use completely distinct addresses, they can
all be daisy-chained directly to HALMET without a multiplexer.

### 3. When Is an I2C Multiplexer Actually Required?
An active I2C multiplexer (such as the **TCA9548A 8-Channel I2C Multiplexer**,
available in a SparkFun Qwiic or Adafruit STEMMA QT breakout) is **only
necessary under two specific circumstances**:

1. **Address Collision (Identical Sensors):**
   * If you want to connect **two identical sensors** that share the same fixed
     address (for example, two BME280 sensors located in the cabin and engine
     room, both fixed at `0x76` with their alternate `0x77` already in use).
   * The TCA9548A solves this by splitting the bus into 8 switched sub-channels
     (Channel 0 to 7). The firmware selects which channel to talk to before
     reading the sensor.
2. **Conflict with HALMET's Internal ADS1115 (`0x48`):**
   * If you attach an external sensor that is hardcoded to address `0x48` (or
     whose alternate address is unavailable), it will collide with HALMET's
     built-in ADS1115 ADC.
   * *Resolution without multiplexer:* You can change HALMET's internal ADS1115
     address from `0x48` to `0x49` by bridging the ADS1115 address solder
     jumpers on the bottom of the HALMET PCB.
   * *Resolution with multiplexer:* Put the external conflicting sensor behind
     a TCA9548A channel.

### 4. Important Marine Installation Rules for I2C Buses
* **Total Cable Length Limit:** I2C was designed for inter-chip communication
  on a single PCB or across short chassis wire harnesses. The maximum
  recommended total cumulative bus length is **1.0 to 1.5 meters (3 to 5
  feet)** at standard 100 kHz or 400 kHz clock rates. Long wire runs pick up RF
  noise and suffer from cumulative capacitance that distorts square wave edges.
* **Sensors Located Far from the Panel:** If sensors must be mounted far from
  HALMET (e.g. wet exhaust temperature or engine room sensors 3 to 10 meters
  away), **do not use I2C**. Use **1-Wire (DS18B20)** or analog resistive/4–20
  mA senders instead, which are engineered for long, noisy cable runs. Keep I2C
  sensors (barometer, IMU) housed inside or immediately adjacent to the HALMET
  electrical enclosure.
* **Cumulative Pull-Up Resistors:** Every Qwiic breakout module usually
  includes onboard $2.2\,\text{k}\Omega$ or $4.7\,\text{k}\Omega$ pull-up
  resistors on SDA and SCL. When daisy-chaining 4 or 5 breakout boards, these
  pull-ups sit in parallel, dropping total bus pull-up resistance
  ($R_{\text{pullup}}$) below $1\,\text{k}\Omega$. If you experience
  intermittent I2C communication errors with multiple chained modules, cut the
  I2C pull-up solder jumpers on all but one peripheral module.

## Tablet / Phones (Navionics, Aqua Map, OpenCPN)
* **Connectivity:** 2.4 GHz Wi-Fi link. The ESP32 acts as a SoftAP or connects
  to the onboard router.
* **Configuration Steps:** Connect device to Wi-Fi. In the navigation app,
  configure a UDP connection on port 2000 or TCP connection on port 10110 (NMEA
  0183 sentences converted from N2K/sensors).
* **Dependency:** App must support NMEA 0183 over TCP/UDP.

## OpenPlotter / Signal K Server (Raspberry Pi)
* **Connectivity:** Wi-Fi connection directly to the boat router or HALMET AP.
* **Configuration Steps:** In the Signal K admin console
  (`http://localhost:3000`), navigate to **Server -> Data Connections**, click
  **Add Connection**:
  * Data Type: **NMEA 2000** or **Signal K**
  * Connection Type: **TCP Client** or **WebSockets**
  * Port: **1456** (Yacht Devices RAW format) or **80** (SensESP Signal K)
* **Dependency:** Requires Signal K node server running on the local network.

## PC with OpenCPN
* **Connectivity:** Direct Wi-Fi link to HALMET or shared boat network.
* **Configuration Steps:** In OpenCPN -> Options -> Connections -> Add
  Connection: Select **Network**, choose **TCP**, enter HALMET's IP address,
  port **10110**, and check "Receive data on this port".
* **Dependency:** Dependent on stable 2.4 GHz Wi-Fi link.
