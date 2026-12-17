# Airport Board — 4.3 inch Freenove

Official firmware for the **Airport Board** 4.3 inch desk display (Freenove ESP32-S3, 480×272, resistive touch). Map, planes, and the BOARD arrivals/departures flap.

This repo is the update feed that screen reads. Buyers do not need Arduino to take a Wi‑Fi update.

It is a desk gadget. It is not FAA equipment and not for navigation.

This is the Freenove **4.3 inch** board. It is not the 7 inch Waveshare screen. Do not install a 7 inch bin on this glass.

## If you bought one

The panel must already be on Wi‑Fi (2.4 GHz).

1. On the screen: **SETUP → ABOUT**
2. Tap **CHECK**
3. If a newer version is listed, tap **INSTALL**
4. Leave USB power connected until it reboots

The screen downloads `ota/hfs_43.bin` from this repository and writes it by itself.

**No GitHub / no Wi‑Fi update:** copy the 4.3 inch firmware onto a FAT32 microSD card, name it `HFS.BIN`, put the card in the panel, then **SETUP → ABOUT → FROM SD**. Do not unplug while it writes.

Published firmware version: **3.64**

## Files

| Path | What it is |
| --- | --- |
| `ota/version_43.txt` | One line, the latest version (`3.64`) |
| `ota/hfs_43.bin` | Firmware image CHECK / INSTALL flashes |
| `bins/` | Bootloader, partitions, boot_app0, app bin + flash addresses for Espressif Flash Download Tool |
| `FLASH-TOOL-SETTINGS.txt` | Flash tool SPI / mode notes |
| `ARDUINO-SETTINGS.txt` | Arduino IDE Tools menu for this board |
| `Airport-Board-User-Manual.pdf` | Buyer manual |
| `airport_43/` | Sketch + map headers + touch files |
| `libraries/` | ArduinoJson, GFX Library for Arduino, TJpg_Decoder, XPT2046_Touchscreen used to build this bin |

`ota/version_43.txt` and `ota/hfs_43.bin` must stay on branch `main` under `ota/`.

Wi‑Fi, HTTP, SD, and SPI come with the esp32 board package. They are not required under `libraries/`.

## Flash with the download tool

See `bins/flash addresses.txt` and `FLASH-TOOL-SETTINGS.txt`. Load all four bins at the listed addresses.

## Publish a new version (shop)

1. Bump `HFS_VER` in `airport_43/airport_43.ino` and the same number in `ota/version_43.txt`.
2. Arduino IDE: **Sketch → Export compiled Binary** (with the Tools settings in `ARDUINO-SETTINGS.txt`).
3. Copy the exported app `.bin` to `ota/hfs_43.bin`.
4. Refresh `bins/` from the same build (bootloader, partitions, boot_app0, app) and keep addresses in sync.
5. Push to `main`.

The screen looks up:

- `https://raw.githubusercontent.com/stefi01/4x3-plane-tracker-with-derrivals-depatures-board/main/ota/version_43.txt`
- `https://raw.githubusercontent.com/stefi01/4x3-plane-tracker-with-derrivals-depatures-board/main/ota/hfs_43.bin`

This repository must stay **public** or CHECK / INSTALL will fail on buyer units.

## Support

Etsy message the shop if CHECK fails, INSTALL stops, or the glass stays black after an update. Have the version from **SETUP → ABOUT** ready.
