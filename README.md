# Smart Power Monitoring System

An ESP32-based IoT system that measures the power used by each appliance, works out the electricity bill in BDT and lets you switch sockets on and off from a web dashboard.

This is the project behind our conference paper at **IEEE OMLET 2026** ([details below](#conference-paper)).


https://github.com/user-attachments/assets/865fc247-c3b1-48eb-a58a-e014e90ac27b



![Dashboard](docs/dashboard.jpg)

## Features

- Live voltage, current and power for every socket
- Remote on/off control through relays
- Daily and monthly energy use and cost, per socket and in total
- Alerts for high usage, high cost and peak hours (6 to 11 PM)
- Cost-saving suggestions and CSV export
- Small OLED screen on the device itself

## Measured results

| Measure | Result |
| --- | --- |
| Power error, 1000 W iron | 2.14% |
| Power error, 250 W bulb | 5.6% |
| Remote relay control | over 97% successful |
| Average dashboard delay | 480 ms |
| Prototype cost | about 2000 BDT (17.40 USD) |

## Hardware

| Prototype | On-device display |
| --- | --- |
| <img src="docs/prototype.jpg" alt="Prototype" width="380"> | <img src="docs/oled-display.jpg" alt="OLED display" width="380"> |

ESP32, two ACS712 current sensors, one ZMPT101B voltage sensor, two relays and a 128x64 OLED display. The circuit is in [docs/circuit.png](docs/circuit.png).

> **Safety:** this project switches mains voltage, which can kill. Do not build or open it without proper insulation, a fuse and someone qualified in electrical work.

## How it works

```
Sensors -> ESP32 --HTTP--> Node.js server --WebSocket--> Web dashboard
Relays  <- ESP32 <--HTTP-- relay state    <------------- on/off switch
                               |
                            SQLite
```

## Try it without hardware

You need Node.js 18 or newer.

```bash
git clone https://github.com/Swadhin-genZ/Smart-Power-Monitoring-System.git
cd Smart-Power-Monitoring-System/server
npm install
npm start            # dashboard on http://localhost:3000
```

In a second terminal, start a pretend device that sends made-up readings:

```bash
npm run simulate
```

Switch on Port 1 or Port 2 in the dashboard and watch the values change. The dashboard pictures on this page were taken this way.

## Use the real device

1. Open `firmware/esp32/esp32.ino` in the Arduino IDE. For the ESP32-C3 board use `firmware/esp32-c3/esp32-c3.ino`.
2. Set your own Wi-Fi name, Wi-Fi password and server address at the top. Do not commit them.
3. Install the ArduinoJson, Adafruit GFX and Adafruit SSD1306 libraries, then upload.

## Main API

| Request | Purpose |
| --- | --- |
| `POST /api/data` | the ESP32 sends port, voltage, current and power |
| `GET /api/data` | everything the dashboard shows |
| `GET /api/control` | relay states for the ESP32 |
| `POST /api/toggle` | switch a socket |
| `POST /api/settings/rate` | change the electricity rate |
| `POST /api/export/csv` | download daily use for a date range |

## Project structure

```
firmware/    ESP32 and ESP32-C3 programs
server/      server.js (API, billing, alerts), public/ (dashboard), simulate-device.js
docs/        pictures, circuit and video
```

## Known limits

- The API has no login, so run it only on a network you trust.
- PDF export is switched off. Use CSV.
- Ports 3 and 4 are shown for future use. The prototype has two sockets.

## Conference paper

**A Unified IoT Platform for Device-Level Power Monitoring and Automated Billing using a Real-Time Web Dashboard**

- Authors: Akib Osmani, Md. Rashedul Islam Shadhin
- Supervisors: Debraj Das, Mohammad Rabib Uddin, Md. Rauf Ul Karim Khan
- 2026 IEEE International Conference on Optics, Machine Learning and Emerging Technology (OMLET), Nairobi, Kenya, 29 October 2026
- Status: publication in progress

## Team

The prototype was first built as a course project by M. R. I. Shadhin, A. Osmani, M. M. Nasif, S. S. Eshita and U. U. Nasiba, Department of CSE, American International University-Bangladesh. The original team repository is [Akib-Osmani/smart-multiplug-system](https://github.com/Akib-Osmani/smart-multiplug-system).
