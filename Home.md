# M5Stack xDripMon

A **Bluetooth-only** glucose monitor for the M5Stack. Your phone connects directly to the device over BLE and pushes each reading. Once setup, there is **no Wi-Fi, no web server and no cloud** involved.

![Main page](images/M5Stack_xDrip.jpg)

> **Based on [M5_NightscoutMon](https://github.com/mlukasek/M5_NightscoutMon)
> by Martin Lukasek.** The on-screen interface (main page, big-glucose page,
> analog clock, log) is ported from that project. xDripMon replaces its Wi-Fi /
> Nightscout data path with a direct Bluetooth link, so the Wi-Fi setup from the
> original wiki does not apply here.

## What it does

- **Main page** — big value, trend arrow, mini-graph and a "minutes ago" box.
- **Big-glucose page**, **analog-clock page** and a **log page**.
- **High/low alarms** with yellow/red thresholds, warning and alarm sounds, and
  snooze on the middle button.
- **Fully configured on the device** — hold the middle button (on the log page)
  for the menu. No web configuration.
- **Bluetooth icon** shows the link state: blinking red = not connected,
  blinking blue = connecting/authenticating, steady blue = authenticated.

## Data sources

Chosen on first boot and changeable any time from the menu:

- **[xDrip (Android)](xDrip-Android)** — the device emulates a Mi Band 2; xDrip finds it, authenticates and pushes each reading.
- **[xDrip4iOS / xdripswift (iOS)](xDrip4iOS)** — add a Bluetooth device of type **M5Stack** in the app.

## What you need

- An **M5Stack Core** with 16 MB flash — **Basic 2.6 / 2.7, Fire, or Core2**.
  One firmware binary covers all three.
  **Or** one of the pocket-size **1.54" ESP32-S3 boards** (separate binaries, see
  [Hardware notes](#hardware-notes)): the **Waveshare ESP32-S3-LCD-1.54** / *Touch-LCD-1.54*
  or the **Spotpear ESP32-S3-LCD-1.54 "MUMA"**.
- To flash it, either:
  - an **Android phone** with the
    [M5Stack Loader](https://github.com/psonnera/M5StackLoader) app — the easiest route, no computer needed — see **[Install with an Android phone](Install-Android)**, or
  - a **computer** with the M5Burner utility (M5Stack) or esptool (1.54" boards) — see **[Flashing from a computer](Flashing-from-a-computer)**.
- A phone running **xDrip (Android)** or **xDrip4iOS (iOS)**.

## Hardware notes

- Any of the supported cores costs under $100. The M5Stack **Basic** is the cheapest.
- The included USB cable is short; a longer **data** cable is handy for programming and for use as a bedside monitor.
- **Core2** keeps the clock across resets (battery-backed RTC); **Basic / Fire** do not — see [Device setup → Time & clock](Device-setup#time--clock).
- **1.54" boards (December 2026)** — the Waveshare ESP32-S3-LCD-1.54 (about US$20) and the
  Spotpear ESP32-S3-LCD-1.54 "MUMA" (AliExpress, about 15€ - US$17, often sold as a *"xiaozhi AI"
  N16R8* kit) have a 240×240 square screen, a speaker, a battery connector with charger and a
  couple of physical buttons. The 320×240 interface is scaled down onto the square screen, and
  the three M5Stack buttons become the bottom thirds of the touch screen (the physical keys work
  too). No RTC (clock behaves like the Basic / Fire), no LED strip. **Compiled but not yet
  validated on real hardware** — feedback from owners is very welcome.
- **Not supported:** the cheap 1.54" **"Smart Weather Clock" cubes** sold on Walmart, Amazon and
  AliExpress (TAPDRA / Seort "Mini Clock" and similar): they contain an **ESP8266**, which has
  no Bluetooth at all. For those, the open-source
  [GlucoCube](https://github.com/vortecguy/glucocube) project is a Wi-Fi / Nightscout alternative.

## Pages

- **[Install with an Android phone](Install-Android)**
- **[Flashing from a computer](Flashing-from-a-computer)**
- **[Device setup (first boot, pages, menu)](Device-setup)**
- **[xDrip (Android) setup](xDrip-Android)**
- **[xDrip4iOS (iOS) setup](xDrip4iOS)**

## License & credits

Copyright © 2023-2026 Patrick Sonnerat, released under the **GNU GPL v3**
([full text](https://github.com/psonnera/M5Stack_xDripMon/blob/main/LICENSE)).
**Not a medical device** — never rely on it for treatment decisions.

xDripMon builds on other free software:

- **[M5_NightscoutMon](https://github.com/mlukasek/M5_NightscoutMon)** by
  Martin Lukasek (GPL v3) — the on-screen interface, the LED strip
  handling and the alarm tone patterns are ported from it, and its
  [xDrip4iOS fork](https://github.com/JohanDegraeve/M5_NightscoutMon) by
  Johan Degraeve provided the "M5Stack" Bluetooth protocol. The analog clock
  face originates from Bodmer's TFT_eSPI *TFT_Clock* example.
- **[xDrip+](https://github.com/NightscoutFoundation/xDrip)** (Nightscout
  Foundation, GPL v3) — the Mi Band 2 emulation is derived from its Mi Band
  support (itself based on
  [Gadgetbridge](https://codeberg.org/Freeyourgadget/Gadgetbridge)), as are
  the trend-arrow characters and the settings-QR format.
- **[xdripswift / xDrip4iOS](https://github.com/JohanDegraeve/xdripswift)**
  by Johan Degraeve (GPL v3) — reference for the M5Stack protocol opcodes.
- **IoT Icon Set 16x16** by Artur Funk (GPL v3) — status-bar icons.
- **Free_Fonts.h** from Bodmer's
  [TFT_eSPI](https://github.com/Bodmer/TFT_eSPI) examples; the GFX FreeFonts
  derive from the GNU FreeFont project.

Libraries: [M5Unified / M5GFX](https://github.com/m5stack/M5Unified) (MIT),
[NimBLE-Arduino](https://github.com/h2zero/NimBLE-Arduino) (Apache-2.0),
[Adafruit NeoPixel](https://github.com/adafruit/Adafruit_NeoPixel)
(LGPL-3.0), mbedTLS via ESP-IDF (Apache-2.0).

The full source code is available at
[github.com/psonnera/M5Stack_xDripMon](https://github.com/psonnera/M5Stack_xDripMon).
