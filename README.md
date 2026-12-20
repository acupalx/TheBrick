<div align="center">

# 🧱 TheBrick

**A phone built from scratch: custom PCB, ESP32-S3, and firmware written from the ground up.**

![ESP32-S3](https://img.shields.io/badge/ESP32--S3-N16R8-E7352C?style=for-the-badge&logo=espressif&logoColor=white)
![PlatformIO](https://img.shields.io/badge/PlatformIO-F5822A?style=for-the-badge&logo=platformio&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-00878F?style=for-the-badge&logo=arduino&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![FreeRTOS](https://img.shields.io/badge/FreeRTOS-4CAF50?style=for-the-badge)

![License](https://img.shields.io/badge/license-GPLv3-blue?style=flat-square)
![Status](https://img.shields.io/badge/status-feature--complete%2C%20unmaintained-lightgrey?style=flat-square)
![Last commit](https://img.shields.io/github/last-commit/acupalx/TheBrick?style=flat-square)

<img width="300" alt="TheBrick app menu" src="https://github.com/user-attachments/assets/b62a5dcb-d8c0-45bf-b027-b719a0dc71d0" />

[Features](#features) · [Gallery](#gallery) · [Hardware](#hardware) · [Firmware](#firmware) · [Build](#build--flash) · [Status](#status)

</div>

---

No Android tax. No update nagging. Just a stack of ICs on a board I laid out myself, running a UI I wrote myself, doing exactly what I want it to do.

I wanted a phone that's mine in the way a laptop you build yourself is yours. Every screen, every driver, every weird workaround for a strapping pin that doesn't like booting without a modem attached is traceable back to a decision I made. When something breaks, I don't file a ticket, I pull out the schematic.

## Features

| | |
|---|---|
| 📞 **Calls** | Dialer and call handling through a SIM800L over UART |
| 💬 **SMS** | Inbox, read, delete, send |
| 🔐 **XMPP** | Chat client over TLS (mbedTLS), contacts and history saved to storage |
| 📷 **Camera** | Live preview, shoot, JPEG saved with an RTC timestamp |
| 🖼️ **Files** | Browse storage and view pictures on the TFT |
| 🎵 **Player** | MP3 playback over I2S |
| 📶 **WiFi** | Scan, connect, saved networks |
| 💾 **USB storage** | Expose the eMMC to a PC as a mass-storage drive |
| 🔋 **Sysinfo** | Live voltage, current and power from the INA219 |
| ⚡ **Quick settings** | Swipe down: brightness, volume, WiFi / BT / DND, flashlight |
| ⌨️ **System UI** | Status bar, on-screen keyboard, Cyrillic font, touch + 9 hardware buttons |
| 🔌 **USB serial** | Text command channel for telemetry, I2C scan and clock sync |

## Gallery

<table>
  <tr>
    <td align="center"><img width="200" alt="Quick settings" src="https://github.com/user-attachments/assets/498fbeb6-73f9-4d3e-a2e1-feedbebb3544" /><br/><sub><b>Quick settings</b></sub></td>
    <td align="center"><img width="200" alt="Quick settings toggles" src="https://github.com/user-attachments/assets/81e1553a-8bdf-40b6-86f1-61168110262f" /><br/><sub><b>Quick settings</b></sub></td>
    <td align="center"><img width="200" alt="App menu" src="https://github.com/user-attachments/assets/b62a5dcb-d8c0-45bf-b027-b719a0dc71d0" /><br/><sub><b>App menu</b></sub></td>
    <td align="center"><img width="200" alt="Dialer" src="https://github.com/user-attachments/assets/a9a0eefd-862d-4161-a640-6e1757086ca4" /><br/><sub><b>Dialer</b></sub></td>
  </tr>
  <tr>
    <td align="center"><img width="200" alt="Camera" src="https://github.com/user-attachments/assets/1200e542-cd51-4213-9159-9ce2a5f71444" /><br/><sub><b>Camera</b></sub></td>
    <td align="center"><img width="200" alt="XMPP chat" src="https://github.com/user-attachments/assets/ee8e8009-3162-4bc2-aa3e-a70254fb6fc9" /><br/><sub><b>XMPP</b></sub></td>
    <td align="center"><img width="200" alt="File browser" src="https://github.com/user-attachments/assets/447c9338-6ddb-4bc1-a6e5-97c2adf291d6" /><br/><sub><b>Files</b></sub></td>
    <td align="center"><img width="200" alt="Picture viewer" src="https://github.com/user-attachments/assets/a1538ed1-787f-4d0c-817c-051861f48da3" /><br/><sub><b>Picture viewer</b></sub></td>
  </tr>
</table>

## Hardware

| Block | Part | Bus |
|---|---|---|
| MCU | ESP32-S3 N16R8 (16 MB flash, 8 MB PSRAM) | |
| Display | 2.4" ILI9341 TFT, 240×320 | SPI |
| Touch | FT6336 capacitive | I2C `0x38` |
| Buttons | MCP23017 expander: D-pad, Back, Home, Enter, 2 keys | I2C `0x20` |
| Cellular | SIM800L GSM | UART, 9600 |
| Camera | OV2640 / OV5640 | DVP |
| Storage | eMMC | SD_MMC, 1-bit |
| Audio | MAX98357A class-D amp + speaker | I2S |
| Power monitor | INA219 | I2C `0x40` |
| Clock | DS3231 RTC | I2C `0x68` |
| Power | 1S Li-ion, TP5000 USB-C charger, 3.3 V buck-boost | |

Full parts list and pin map: [`BOM.md`](BOM.md).

PCB gerbers (v3) are in the repo root, ready to upload to a fab:

- [`Gerber_brick_v3_PCB_brick_v3_2026-10-18.zip`](Gerber_brick_v3_PCB_brick_v3_2026-10-18.zip)
- [`Gerber_brick_v3_PCB_brick_v3_2_2026-10-18.zip`](Gerber_brick_v3_PCB_brick_v3_2_2026-10-18.zip)

## Firmware

Plain Arduino framework on PlatformIO, about 6.5k lines of C++. Everything sits behind a tiny in-house app framework:

- **Static apps** live for the whole uptime: main menu, app menu, quick settings.
- **Non-static apps** have their own lifecycle and are created on launch: phone, SMS, camera, files, player, XMPP, WiFi, sysinfo, USB storage.

It's not trying to be iOS. It's trying to be legible: I want to open any source file six months from now and remember why it does what it does.

```
TheBrick/
├── include/, src/
│   ├── System/              drivers, touch + button handlers, USB commands
│   │   └── SystemUI/        status bar, quick settings, keyboard, widgets
│   ├── appTemplates/        StaticApp / NonStaticApp base classes
│   ├── staticPrograms/      menus and app launch wrappers
│   ├── nonStaticPrograms/   the apps
│   └── fonts/               Cyrillic font
└── platformio.ini
```

To add an app, copy `nonStaticPrograms/dummy` and its `staticPrograms/dummy_wrapper`.

## Build & flash

Needs [PlatformIO](https://platformio.org/install/cli).

```bash
git clone https://github.com/acupalx/TheBrick.git
cd TheBrick/TheBrick
pio pkg install
# TFT_eSPI takes its pin config from inside the library folder
cp src/User_Setup.h .pio/libdeps/esp32-s3-devkitc/TFT_eSPI/User_Setup.h
pio run -t upload
```

Set the clock from your PC over USB:

```bash
./setTime.sh
```

### USB serial commands

115200 baud on the USB-CDC port (`pio device monitor`).

| Command | Reply |
|---|---|
| `*IDN?` | Device ID string |
| `INA?` | `VBUS=… SHUNT=… CURR=… PWR=…` |
| `CURR?` | `CURR=…` in mA |
| `SCAN?` | Addresses answering on the I2C bus |
| `POLL <ms>` / `POLL OFF` | Periodic telemetry, 50 to 60000 ms |
| `ECHO <text>` | `ACK:<text>` |
| `YY:MM:DD:HH:MM:SS` | Sets the RTC |

## Status

**Feature-complete and no longer developed.** The basics I wanted are done: it calls, texts, chats, shoots photos and plays music. I don't plan to add more, but the code, BOM and gerbers are all here if you want to build one or take it further. Issues may go unanswered; forks are welcome.

## License

[GPL-3.0](LICENSE)
