![ESP32 Smart Lighting](docs/banner.svg)

**Four rooms, four independently controlled LEDs and a local web page.** The ESP32 creates its own Wi-Fi network and hosts the controller. A phone or laptop can switch the model house lights without an external router.

[Arduino sketch](Microcontroller%20codes/led-control.ino) · [Report (PDF, Persian)](document/project-report-fa.pdf) · [Portfolio](https://erfan-feghhi.github.io/projects/esp32-lighting.html)

| Model house | Internal wiring |
| :---: | :---: |
| <img src="Images/smart-home-model.jpg" width="310" alt="Wooden model house with four lighting zones"> | <img src="Images/internal-wiring.jpg" width="310" alt="LED wiring inside the model house"> |

## Try the prototype

1. Download [led-control.ino](Microcontroller%20codes/led-control.ino). Open it in Arduino IDE with ESP32 board support installed. If the IDE offers to create a matching `led-control` folder, accept.
2. Set your own local `AP_PASS` value before uploading. The value in the declaration is what the sketch uses. Keep personal passwords out of commits.
3. Select the ESP32 board and port, then upload. The sketch uses the ESP32 core’s `WiFi.h` and `WebServer.h` libraries.
4. Open the serial monitor at **115200 baud**. Connect to **ESP32-LED** using the password you configured.
5. Open the address printed by the board, normally `http://192.168.4.1/`. The page shows one control per light and refreshes the state every second.

## Channel map

Each LED represents one room and uses its own 220 Ω series resistor. The web page labels start at 1, while the firmware indexes start at 0.

| Web label | GPIO | Request index |
| --- | ---: | ---: |
| LED 1 | 25 | 0 |
| LED 2 | 26 | 1 |
| LED 3 | 27 | 2 |
| LED 4 | 14 | 3 |

## How the interface works

| Request | What the board does |
| --- | --- |
| `GET /` | Serves the Persian control panel embedded in the sketch |
| `GET /toggle?i=0` | Toggles LED 1. Use one index from 0 to 3 to select a channel |
| `GET /status` | Returns the four software states as JSON in channel order |

For example, `{"led":[1,0,1,0]}` means that channels 1 and 3 are on. The status shows the commands stored by the ESP32. There is no separate light sensor reading.

---

**Project team**

[Erfan Feghhi](https://github.com/erfan-feghhi) · [Arghavan Memari](https://github.com/arghavanmemari) · [Alireza Montajab](https://github.com/armontajab)

Embedded Systems · Shahid Beheshti University · Autumn 2025
