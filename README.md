# HLK-LD2451 24 GHz Radar: ESP32 Firmware and Real-Time Dashboards

Firmware and browser dashboards for the **Hi-Link HLK-LD2451** 24 GHz FMCW vehicle radar on an **ESP32 / ESP32-S3**. Two ways to view the targets:

| Variant | Link to the PC | Folder |
|---|---|---|
| **Wi-Fi dashboard** (main) | ESP32 web server + WebSocket, 20 updates/s | [`src/`](src) (PlatformIO) |
| **USB dashboard** | ESP32 prints JSON lines over USB; the page reads them with Web Serial (Chrome/Edge) | [`usb-variant/`](usb-variant) (Arduino IDE) |

![PlatformIO](https://img.shields.io/badge/PlatformIO-F5822A?style=flat&logo=platformio&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=flat&logo=espressif&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat&logo=cplusplus&logoColor=white)
![FreeRTOS](https://img.shields.io/badge/FreeRTOS-2E7D32?style=flat)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)

![Wi-Fi dashboard](docs/images/wifi_dashboard.png)

---

## Features

- **Dual-core, no dropped frames:** a FreeRTOS task on core 1 drains `UART2` into a 4 KB buffer and parses frames without waiting for Wi-Fi or serial output; a 16-deep queue keeps the newest frames if the network is slow.
- **Robust frame parser:** re-syncs on partial or corrupt headers, checks the frame tail and payload length, handles zero-target frames and ignores command-reply frames (`FD FC FB FA`).
- **Wi-Fi dashboard (20 Hz):** 2D radar sector (+/-30 deg grid, +/-20 deg rated field of view, up to 100 m), distance and speed charts for the nearest target (works offline in hotspot mode), target table with approach alarm, raw hex frame view and parser statistics.
- **Wi-Fi modes:** joins your router (mDNS name `http://ld2451.local`), and falls back to its own hotspot if the router is not reached within 15 s.
- **Serial monitor:** formatted target table, raw hex dump and single-key commands.

## Hardware

> The HLK-LD2451 needs **5 V, at least 300 mA**. Do not power it from the ESP32 3V3 pin. Its UART is **3.3 V logic** and connects directly to the ESP32.

| HLK-LD2451 | ESP32 | Notes |
|---|---|---|
| VIN (5 V) | 5V / VIN | >= 300 mA supply |
| GND | GND | common ground |
| TX | GPIO 16 (RX2) | 115200 baud, 3.3 V |
| RX | GPIO 17 (TX2) | 115200 baud, 3.3 V |

## Wi-Fi dashboard: build and run

1. Open [`src/main.cpp`](src/main.cpp) and set the Wi-Fi settings near the top:

   | Setting | Default | Meaning |
   |---|---|---|
   | `WIFI_USE_STATION` | `1` | `1` = join your router, `0` = own hotspot only |
   | `WIFI_STA_SSID` / `WIFI_STA_PASS` | placeholders | your router |
   | `STA_FALLBACK_TO_AP` | `1` | start the hotspot if the router is not reached in 15 s |
   | `WIFI_AP_SSID` / `WIFI_AP_PASS` | `LD2451-Radar` / `radar2451` | hotspot name and password: **change the password** before using it outside the bench |

2. Build and flash with PlatformIO:

   ```bash
   pio run -e esp32dev -t upload      # ESP32
   pio run -e esp32s3  -t upload      # ESP32-S3
   pio device monitor                 # 115200 baud
   ```

3. Open `http://ld2451.local` (router mode) or connect to the `LD2451-Radar` hotspot and open the IP address printed on the serial monitor. The page receives data on `ws://<esp-ip>/ws`.

### Serial commands (115200 baud)

| Key | Action |
|---|---|
| `r` | toggle the raw hex frame dump |
| `p` | toggle the formatted target table |
| `s` | parser and WebSocket statistics |
| `?` | help |

## USB dashboard

![USB dashboard (demo data)](docs/images/usb_dashboard_demo.png)

*Screenshot taken with the built-in demo data.*

1. Flash [`usb-variant/esp32_radar/esp32_radar.ino`](usb-variant/esp32_radar/esp32_radar.ino) with the Arduino IDE (same wiring). It prints one JSON object per line on USB at 115200 baud.
2. Close any serial monitor (only one program can own the COM port).
3. Open [`usb-variant/index.html`](usb-variant/index.html) in Chrome or Edge and click **Connect ESP32 (USB)**.

The object shape and class shown on this page are **estimates** from SNR, speed and distance; the LD2451 does not image the target.

Full description of the USB variant: [docs/HLK-LD2451_USB_Radar_Technical_Documentation.pdf](docs/HLK-LD2451_USB_Radar_Technical_Documentation.pdf).

## Troubleshooting

- **Targets mirrored left/right:** set `ANGLE_SIGN = -1` in the dashboard configuration.
- **Checking the decoding:** frames follow the `F4 F3 F2 F1 ... F8 F7 F6 F5` reporting format; press `r` in the serial monitor to see the raw frames.
- **No data on the page:** check the 5 V supply and that radar TX goes to GPIO 16.

## Repository layout

```
src/main.cpp                  Wi-Fi firmware: UART task, parser, web server, WebSocket
src/dashboard_html.h          Wi-Fi dashboard page (served from flash)
platformio.ini                build environments esp32dev and esp32s3
usb-variant/esp32_radar/      USB firmware (Arduino sketch)
usb-variant/index.html        USB dashboard (Web Serial)
usb-variant/ld2451_usb_first_upload.zip   first upload of the USB variant, kept for reference
docs/                         technical documentation (PDF) and screenshots
```

## License

[MIT](LICENSE) (c) 2026 Pawan Singh.
