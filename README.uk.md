<div align="center">

# SICH-S3

**Референсний пристрій мережі SICHMESH — розроблено українцями.**

[![License: CERN-OHL-S-2.0](https://img.shields.io/badge/license-CERN--OHL--S--2.0-e8b84a?style=flat-square)](LICENSE)
[![Website](https://img.shields.io/badge/web-sichmesh.org-e8b84a?style=flat-square)](https://sichmesh.org)
[![Discord](https://img.shields.io/badge/Discord-join-5865F2?style=flat-square&logo=discord&logoColor=white)](https://discord.gg/zpVgjRxdQJ)
[![YouTube](https://img.shields.io/badge/YouTube-Brain%20From%20Ukraine-FF0000?style=flat-square&logo=youtube&logoColor=white)](https://www.youtube.com/@BrainFromUkraine)

[**Схема підключення**](https://sichmesh.github.io/sich-s3/) · [**Прошити**](https://flasher.sichmesh.org) · [**Код прошивки**](https://github.com/sichmesh/sich-firmware) · [**Сайт**](https://sichmesh.org)

[English](README.md) · **Українська**

</div>

---

SICH-S3 — пристрій, зроблений для розробки й польових тестів мережі SICHMESH: ESP32-S3 з двома LoRa (868 МГц для мережі, 433 МГц для сканера РЕБ), екран 2″, клавіатура, GPS із компасом, голосові повідомлення й вебпанель по Wi-Fi. Працює на відкритій [прошивці SICH](https://github.com/sichmesh/sich-firmware); прошивка працює й на інших платах.

У цьому репозиторії — те, що потрібно, щоб зібрати такий пристрій самому.

## Схема підключення

**[Відкрити інтерактивну схему](https://sichmesh.github.io/sich-s3/)** — або скачай [`index.html`](index.html) і відкрий у браузері, працює без інтернету.

- Кожна плата намальована в масштабі, піни — там, де вони насправді.
- Наведи на пін — побачиш, куди він іде; клікни пін, провід або плату — список з'єднань.
- Відмічай підпаяні з'єднання; прогрес зберігається в браузері.
- Плати можна перетягувати; англійська й українська.

Призначення пінів — за [`include/config.h`](https://github.com/sichmesh/sich-firmware/blob/main/include/config.h) прошивки.

## Деталі

| Що | Модель | Примітка |
|---|---|---|
| Мікроконтролер | ESP32-S3-DevKitC-1 N16R8 | клон HW-678: ряди пінів через 25.40 мм |
| LoRa 868 МГц | Ebyte E22-900M30S (SX1262) | мережа SICHMESH |
| LoRa 433 МГц | Ebyte E22-400M30S (SX1268) | необов'язково, лише сканер РЕБ |
| Екран | Waveshare 2inch LCD Module | ST7789V, 240×320 |
| GPS + компас | HGLRC M100-5883 | |
| Клавіатура | M5Stack CardKB v1.1 | I2C 0x5F, 5 В |
| Розширювач | Waveshare MCP23017 IO Expansion Board (SKU 15391) | I2C 0x20 |
| Мікрофон | модуль INMP441 | I2S, 3.3 В |
| Підсилювач | модуль MAX98357A | I2S, 5 В |
| Динамік | овальний, 8 Ом | |
| Зумер | п'єзо | |
| Малий екран | OLED 0.91″ SSD1306 128×32 | I2C |
| Енкодер | KY-040 | необов'язково |
| microSD | модуль 3.3 В без регулятора | необов'язково |
| Живлення | плата UPS на 2 × 18650 | заряд Type-C, стабільні 5 В |

## Ліцензія

Файли пристрою поширюються за ліцензією [CERN Open Hardware Licence Version 2 – Strongly Reciprocal](LICENSE). Назва **SICH**, логотип-тризуб і рендери пристрою не підпадають під цю ліцензію — див. [TRADEMARK.md](TRADEMARK.md).

<div align="center">
<br />
<sub>Розроблено українцями 🇺🇦 · <a href="https://www.youtube.com/@BrainFromUkraine">Brain From Ukraine</a></sub>
</div>
