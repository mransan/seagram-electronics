# Seagram Electronics

This repository collects all information regarding the current and planned
electronics for the Seagram sailing yacht.

## Directory Structure

- `docs/`: Technical protocol specifications and architectural documentation.
  - `HALMET-integration/`: Standalone sensor and peripheral integration guides
    for the HALMET gateway (kept separate from the hardware spec in
    [`parts/HALMET.md`](parts/HALMET.md)).
    - [`1-wire-engine-temperature-probes`](
      docs/HALMET-integration/1-wire-engine-temperature-probes.md):
      Architecture, wiring topology, cable gauges, and Signal K / N2K
      integration for marine engine 1-Wire temperature probes (coolant,
      exhaust, alternator) with HALMET.
    - [`autopilot-remote-control`](
      docs/HALMET-integration/autopilot-remote-control.md): Wireless autopilot
      remote architecture (+1/-1, +10/-10, tacking, auto/standby) on HALMET
      over a common NMEA 2000 / SeaTalk1 layer, comparing Option 1 (BLE
      HID/BTHome), Option 2 (433.92 MHz RF superheterodyne receiver on HALMET
      GPIO), and Nauti-Control N2K.
    - [`bilge-pump-monitoring`](
      docs/HALMET-integration/bilge-pump-monitoring.md): Direct-wire sensing
      architecture for Rule bilge pump systems (pump, float switch, 3-way panel
      switch) with HALMET isolated digital inputs, cycle counts, runtime
      logging, and Signal K / N2K mapping.
    - [`i2c-barometric-pressure-sensors`](
      docs/HALMET-integration/i2c-barometric-pressure-sensors.md): Evaluation
      guide for marine I2C barometric pressure sensors (BMP384, BMP585,
      LPS35HW, DPS368), gel-filled cavity protection, European stock
      availability (Mouser, DigiKey, GoTronic, RS France), and HALMET Qwiic
      integration.
    - [`i2c-imu-heading-heel-sensors`](
      docs/HALMET-integration/i2c-imu-heading-heel-sensors.md): Evaluation
      guide for marine I2C 9-axis IMU and compass sensors (BNO085, ICM-20948,
      ISM330DHCX) for magnetic heading and dynamic heel/pitch angles, European
      stock availability (GoTronic, Mouser, DigiKey), and HALMET Qwiic
      integration.
    - [`racor-water-in-fuel-sensor`](
      docs/HALMET-integration/racor-water-in-fuel-sensor.md): Water-in-Fuel
      (WIF) probe integration for Parker Racor 230R fuel filters using the
      RK21069 probe with HALMET isolated inputs, NMEA 2000 PGN 127489, and
      Signal K.
    - [`resistive-tank-level-sensors`](
      docs/HALMET-integration/resistive-tank-level-sensors.md): KUS resistive
      water tank level sender integration with HALMET's 10 mA constant-current
      source (CCS), Seagram 1.5" NPT tank sourcing/mounting options, US vs. EU
      resistance standards, and wire-run voltage drop analysis.
  - [`ac-110v-to-220v-conversion`](docs/ac-110v-to-220v-conversion.md): Seagram
    AC shore-power conversion from US 110V (2× 30A) to European 220V–230V (2×
    16A Marinco, no transformer), covering Blue Sea Systems 230V panel LEDs, EU
    wall-plug options (BTicino Livinglight in US boxes, vertical 2-gang FR box,
    trim bezel + 1-gang FR box, plus Leviton 250V / Legrand Arteor), the SVB
    Marine IP65 box (`52910`) with dual Siemens `5SV1` 16A 30mA Type A RCBOs,
    verified FR/EU sourcing, and acronyms glossary.
  - [`esp32-n2k-wifi-gateway`](docs/esp32-n2k-wifi-gateway.md): DIY ESP32 NMEA
    2000 to Wi-Fi/Ethernet gateway specification (alternative to YDWG-02), with
    I2C environmental/motion and 1-Wire engine monitoring sensors across
    discrete, M5Stack (PortABC + CANBus Unit), and HALMET hardware options.
  - [`nmea2000`](docs/nmea2000.md): NMEA 2000 (IEC 61162-3) protocol
    specification, CAN bus physical layer, ISO 11898-2 differential signaling,
    SAE J1939 framing, PGN datagrams, dynamic address arbitration, and LEN
    power budgeting.
  - [`seatalk1`](docs/seatalk1.md): SeaTalk1 protocol specification, electrical
    architecture, Wired-OR signaling, datagram structures, and N2K bridging.
  - [`wiring-diagram-approaches`](docs/wiring-diagram-approaches.md):
    Evaluation of free, Git-native approaches for complex AC & DC boat wiring
    diagrams with HTML/printable colored output (QElectroTech, KiCad, WireViz,
    draw.io, and custom YAML SSOT + generator pipeline), with pros, cons,
    recommendations, and a suggested POC.
- `parts/`: Hardware component and gateway specifications (separate from
  per-sensor integration guides in `docs/HALMET-integration/`).
  - [`E22158`](parts/E22158.md): Raymarine SeaTalk1 to SeaTalkng Converter Kit
    (bridging SeaTalk1 instruments/autopilot to N2K, OpenPlotter via YD
    gateways).
  - [`HALMET`](parts/HALMET.md): Hat Labs Marine Engine & Tank Interface
    (ESP32-based N2K gateway, 5–32V power with polyfuse protection, isolated
    analog/digital inputs, I2C Qwiic daisy-chaining, and external system
    connectivity).
  - [`iTC-5`](parts/iTC-5.md): Raymarine iTC-5 Instrument Transducer Converter
    (includes sensor wiring requirements and S2G course computer caveats).
  - [`M81105`](parts/M81105.md): Raymarine Rotary Rudder Reference Transducer
    (wiring, S2G vs EV-1/ACU-100 integration, SeaTalk1/N2K, and calibration).
  - [`M81190`](parts/M81190.md): Raymarine Fluxgate Compass Transducer (wiring,
    S2G integration, SeaTalk1 datagrams, and EV-1 replacement).
  - [`YDNU-02`](parts/YDNU-02.md): Yacht Devices NMEA 2000 to USB Gateway.
  - [`YDWG-02`](parts/YDWG-02.md): Yacht Devices NMEA 2000 to Wi-Fi Gateway.
- `tasks/`: Concrete vessel upgrade execution tracker, as-built evolution log,
  vessel labeling/naming convention, per-task wiring guides, and printable HTML
  label sheets (`*-labels.html`).
  - [`README`](tasks/README.md): Master task status table, standardized boat
    zone/device/cable labeling convention (`<ZONE>-<TYPE>-<NAME>` and
    `CBL-<SYS>-<FROM>-<TO>`), and electronics evolution timeline.
  - [`01-rewire-n2k-backbone`](tasks/01-rewire-n2k-backbone.md) ([labels](
    tasks/01-rewire-n2k-backbone-labels.html)): Relocating `E22158` to the nav
    station, pulling a 9 m SeaTalkng backbone (`A06068`) to the helm NavPod
    (`A06028` T-piece + `eS97`), centralizing 12 V network power, and isolating
    the S2G ST1 Output #2 red wire.
  - [`02-wire-tank-sensors`](tasks/02-wire-tank-sensors.md) ([labels](
    tasks/02-wire-tank-sensors-labels.html)): Installing port (`BAT`) and
    starboard (`NST`) resistive fresh water tank senders via mounted WAGO
    `221-412` / `221-502` hubs (`BAT-HUB-WAGO`, `NST-HUB-WAGO`) and routing a
    4-core trunk to the nav station for future HALMET (`A1`/`A2`) termination.
- `scripts/`: Development and maintenance helper scripts.
  - `format_markdown.py`: Formatter enforcing line length limits on markdown.

## Markdown Formatting

All markdown documentation must adhere to the 80-character line length limit.
Run `scripts/format_markdown.py` to make markdown files compliant:

```bash
# Format specific files in-place:
./scripts/format_markdown.py parts/YDNU-02.md README.md

# Format all markdown files in a directory:
./scripts/format_markdown.py parts/

# Verify compliance without modifying files:
./scripts/format_markdown.py --check parts/ docs/ tasks/ README.md
```
