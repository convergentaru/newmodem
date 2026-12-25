# Hardware compatibility and radio requirements

## 1. Upstream-documented target

The upstream README describes firmware for an ESP32-S3 board with:
- 16 MB flash;
- PSRAM;
- an antenna connected to the ESP32-S3 Wi-Fi radio path.

The author reports development on a Waveshare ESP32-S3 industrial controller. The README says other ESP32-S3 boards may work if they have an antenna on the Wi-Fi port, but this is not a guarantee of compatibility.

The firmware uses Espressif's radio/PHY library via the `esp-phy` crate and a project-specific sample engine. This is not a generic external 5G modem interface.

## 2. Do not assume compatibility

Before selecting a board, record and verify:

| Item | Required check |
|---|---|
| SoC | Exact ESP32-S3 part and module variant |
| Flash | Capacity and partition layout; upstream target is 16 MB |
| PSRAM | Present, capacity, mode, and stability |
| RF path | Antenna connector, matching network, antenna, and physical routing to the Wi-Fi radio |
| USB | Reliable programming and serial monitoring |
| Power | Stable supply during simultaneous receive/transmit and peak processing |
| Thermal | Temperature during sustained acquisition and traffic |
| Firmware | Espressif Rust toolchain and supported target build successfully |

A board with the same marketing name but a different module, antenna path, memory configuration, or flash layout must be qualified separately.

## 3. Demonstrated RF profile

The upstream over-the-air report (2026-12-20) documents a narrow experimental profile:

| Parameter | Demonstrated configuration |
|---|---|
| Band | n53 |
| Centre frequency | 2489 MHz |
| Channel bandwidth | 5 MHz on ESP32-S3 |
| Subcarrier spacing | 15 kHz |
| Duplex | TDD, one uplink slot in five |
| Antennas | 1; no MIMO or beamforming |
| Modulation | QPSK |
| RF setup | shielded/grounded enclosure and 30 dB attenuation |
| Network | OCUDU gNB with Open5GS core |
| Radio hardware at cell | LibreSDR / Zynq-7020 / AD9363 |

The report is a description of one lab configuration, not a declaration that the band or configuration is authorized or suitable in every country.

## 4. Known constraints

The upstream capability matrix lists, among other limits:
- no FDD;
- no MIMO, beamforming, or carrier aggregation;
- no modulation above QPSK;
- only one supported TDD pattern;
- no general support for wider channels on the ESP32-S3;
- fixed transmit-power behavior in the reported demonstration;
- no 3GPP conformance testing.

These limitations make the current code a research prototype. Do not select it for a robot bill of materials until the target link budget, throughput, latency, mobility, and regulatory requirements are measured.

## 5. RF and regulatory precautions

The upstream README explicitly warns that transmitting on a band requires a licence or a shielded room. Before any RF test:
- confirm local spectrum rules and authorization;
- use a properly shielded and attenuated test setup where required;
- use conducted RF or a dummy load only where the hardware setup supports it safely;
- document frequency, power configuration, antenna, attenuation, and test location;
- stop testing if emissions cannot be contained or verified.

Never infer permission to transmit from the fact that a frequency appears in an example command.
