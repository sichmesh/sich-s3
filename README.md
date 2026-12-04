<div align="center">

# SICH-S3

**Reference device for the SICHMESH network — developed by Ukrainians.**

[![License: CERN-OHL-S-2.0](https://img.shields.io/badge/license-CERN--OHL--S--2.0-e8b84a?style=flat-square)](LICENSE)
[![Website](https://img.shields.io/badge/web-sichmesh.org-e8b84a?style=flat-square)](https://sichmesh.org)
[![Discord](https://img.shields.io/badge/Discord-join-5865F2?style=flat-square&logo=discord&logoColor=white)](https://discord.gg/zpVgjRxdQJ)
[![YouTube](https://img.shields.io/badge/YouTube-Brain%20From%20Ukraine-FF0000?style=flat-square&logo=youtube&logoColor=white)](https://www.youtube.com/@BrainFromUkraine)

[**Wiring diagram**](https://sichmesh.github.io/sich-s3/) · [**Flash firmware**](https://flasher.sichmesh.org) · [**Firmware source**](https://github.com/sichmesh/sich-firmware) · [**Website**](https://sichmesh.org)

**English** · [Українська](README.uk.md)

</div>

---

SICH-S3 is the device built to develop and field-test the SICHMESH network: an ESP32-S3 with two LoRa radios (868 MHz for the network, 433 MHz for the EW scanner), a 2″ display, a keyboard, GPS with a compass, voice messages and a web panel over Wi-Fi. It runs the open [SICH firmware](https://github.com/sichmesh/sich-firmware); the firmware also runs on other boards.

This repository holds what you need to build one yourself.

## Wiring diagram

**[Open the interactive wiring diagram](https://sichmesh.github.io/sich-s3/)** — or download [`index.html`](index.html) and open it in a browser, it works offline.

- Every board is drawn to scale with its pins where they really are.
- Hover a pin to see where it goes; click a pin, a wire or a board to list its connections.
- Mark each connection as soldered; your progress is saved in your browser.
- Drag boards to arrange them; English and Ukrainian.

Pin assignment follows [`include/config.h`](https://github.com/sichmesh/sich-firmware/blob/main/include/config.h) of the firmware.

## Parts

| Part | Model | Notes |
|---|---|---|
| Microcontroller | ESP32-S3-DevKitC-1 N16R8 | HW-678 clone: pin rows 25.40 mm apart |
| LoRa 868 MHz | Ebyte E22-900M30S (SX1262) | SICHMESH network |
| LoRa 433 MHz | Ebyte E22-400M30S (SX1268) | optional, EW scanner only |
| Display | Waveshare 2inch LCD Module | ST7789V, 240×320 |
| GPS + compass | HGLRC M100-5883 | |
| Keyboard | M5Stack CardKB v1.1 | I2C 0x5F, 5 V |
| IO expander | Waveshare MCP23017 IO Expansion Board (SKU 15391) | I2C 0x20 |
| Microphone | INMP441 module | I2S, 3.3 V |
| Amplifier | MAX98357A module | I2S, 5 V |
| Speaker | oval, 8 Ω | |
| Buzzer | piezo | |
| Small display | 0.91″ OLED SSD1306 128×32 | I2C |
| Encoder | KY-040 | optional |
| microSD | 3.3 V module, no regulator | optional |
| Power | UPS board for 2 × 18650 | Type-C charging, stable 5 V out |

## License

The design files are licensed under the [CERN Open Hardware Licence Version 2 – Strongly Reciprocal](LICENSE). The **SICH** name, the trident logo and the device renders are not covered by this license — see [TRADEMARK.md](TRADEMARK.md).

<div align="center">
<br />
<sub>Developed by Ukrainians 🇺🇦 · <a href="https://www.youtube.com/@BrainFromUkraine">Brain From Ukraine</a></sub>
</div>
