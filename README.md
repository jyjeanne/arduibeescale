<p align="center">
  <img src="img/arduibeescale_logo.png" alt="ArduiBeeScale logo" width="260">
</p>

<h1 align="center">ArduiBeeScale</h1>

<p align="center">
  <strong>Open-source connected beehive scale — weight, temperature &amp; humidity, stored 100% locally.</strong>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-GPLv3-blue.svg" alt="License: GPLv3"></a>
  <img src="https://img.shields.io/badge/version-4.1-green.svg" alt="Version 4.1">
  <img src="https://img.shields.io/badge/platform-Arduino%20%7C%20ESP32-orange.svg" alt="Platform: Arduino | ESP32">
  <img src="https://img.shields.io/badge/protocol-MQTT-purple.svg" alt="Protocol: MQTT">
  <img src="https://img.shields.io/badge/cloud-none-brightgreen.svg" alt="No cloud">
</p>

<p align="center">
  <img src="img/arduibeescale_banner.jpg" alt="ArduiBeeScale: hive on a scale, sensors sending data over WiFi to a Raspberry Pi dashboard" width="100%">
</p>

---

## Table of Contents

1. [What is ArduiBeeScale?](#what-is-arduibeescale)
2. [How It Works](#how-it-works)
3. [Choose Your Hardware](#choose-your-hardware)
4. [Choose Your Dashboard](#choose-your-dashboard)
5. [Quick Start](#quick-start)
6. [Repository Layout](#repository-layout)
7. [Configuration](#configuration)
8. [Troubleshooting](#troubleshooting)
9. [Documentation Index](#documentation-index)
10. [Credits, Contributing & License](#credits-contributing--license)

---

## What is ArduiBeeScale?

ArduiBeeScale is a **scale that sits under your beehive**. It wakes up periodically, measures the hive, sends the
data over WiFi to a small server at home (Raspberry Pi or similar), then goes back to sleep to save battery.

| | |
|---|---|
| ⚖️ **Measures** | Hive weight, temperature, humidity, battery voltage |
| ⏱️ **Frequency** | Every 2 hours by default (configurable) |
| 🔋 **Power** | Batteries — 3+ months (Arduino, 4× AA) up to 6–12 months (ESP32, 18650 cell) |
| 🏠 **Data** | Stored on *your* server — no cloud, no subscription, works offline |
| 📊 **Dashboard** | Lightweight Flask web page **or** Home Assistant (mobile app + alerts) |
| 🐝 **Scale** | One hive or many — each scale publishes on its own MQTT topic |
| 💰 **Cost** | Roughly €35–65 per hive + a one-time €30–100 server |

**Why weigh a hive?** Weight is the best single indicator of colony health: nectar flow, honey stores before winter,
and sudden drops that may signal a swarm.

---

## How It Works

```
   BEEHIVE (outdoor, on battery)                    HOME SERVER (Raspberry Pi / Rock Pi)
 ┌──────────────────────────────┐               ┌──────────────────────────────────────┐
 │  Load cell ─► HX711          │               │  Mosquitto  (MQTT broker, port 1883) │
 │  DHT22 / SHTC3 (temp, hum.)  │    WiFi       │        │                             │
 │  Battery voltage             │ ───────────►  │        ▼                             │
 │        │                     │  JSON over    │  Flask + SQLite   ── or ──  Home     │
 │        ▼                     │  MQTT         │  web dashboard              Assistant│
 │  Microcontroller             │               │  (port 5000)                         │
 │  wake → measure → send →     │               └──────────────────┬───────────────────┘
 │  sleep (2 h)                 │                                  │
 └──────────────────────────────┘                                  ▼
                                                    Browser / phone on your network
```

Each measurement is published as a small JSON message, for example on topic `beehive/hive-001`:

```json
{ "temperature": 18.5, "humidity": 62.0, "weight": 42.7, "battery_voltage": 4.9 }
```

---

## Choose Your Hardware

Three firmware variants are available. **For a new build, the ESP32 edition is recommended**: native WiFi,
true deep sleep, and much longer battery life.

| | **ESP32 edition** ⭐ | **LoRa32 edition** | **Arduino UNO edition** (legacy) |
|---|---|---|---|
| Folder | [`esp32/`](esp32/) | [`esp32-lora32/`](esp32-lora32/) | [`arduino/`](arduino/) |
| Board | ESP32-WROOM-32U + external antenna | DollaTek / Heltec WiFi LoRa 32 | Arduino UNO R3 + ESP-01 |
| WiFi | Built-in | Built-in | ESP-01 module (needs a **level shifter**) |
| Display | Optional LCD 1602 I2C | Built-in 0.96" OLED | Optional LCD 1602 I2C |
| Sensors | HX711 + load cell, DHT22 | HX711 + load cell, DHT22 | HX711 + load cell, DHT22 / SHTC3 |
| Power | 18650 Li-ion + TP4056 (solar optional) | 18650 Li-ion (built-in charger) | 4× AA |
| Battery life | 6–12 months | 6–12 months | ~3.5 months |
| Integration | Home Assistant auto-discovery | Home Assistant | Flask dashboard or Home Assistant |
| Approx. cost | ~€36 | ~€32 | ~€50–65 |
| Build tool | Arduino IDE or PlatformIO | Arduino IDE or PlatformIO | Arduino IDE |

> ⚠️ **Arduino UNO + ESP-01 users:** the ESP-01 runs at **3.3 V**. Never connect it directly to the UNO's 5 V
> pins — use a 3.3 V regulator and a level shifter (TXB0104). See
> [WIRING_QUICK_REFERENCE.md](WIRING_QUICK_REFERENCE.md).

---

## Choose Your Dashboard

| | **Flask dashboard** (`server/`) | **Home Assistant** |
|---|---|---|
| Best for | Minimal setup, tinkerers | Most users, several hives |
| Server | Raspberry Pi Zero W is enough | Raspberry Pi 4 / Rock Pi (2 GB+) |
| Features | Live charts, REST API, WebSocket updates | Mobile app, notifications, ready-made automations |
| Guide | [RASPBERRY_PI_SETUP_GUIDE.md](RASPBERRY_PI_SETUP_GUIDE.md) | [esp32/HOME_ASSISTANT_SETUP.md](esp32/HOME_ASSISTANT_SETUP.md) |

Still hesitating? Read [ARCHITECTURE_COMPARISON_GUIDE.md](ARCHITECTURE_COMPARISON_GUIDE.md).

---

## Quick Start

The whole build takes an afternoon or two. Follow the steps in order.

### 1. Prepare the server

```bash
# On the Raspberry Pi (Raspberry Pi OS)
sudo apt update && sudo apt install -y mosquitto mosquitto-clients python3-pip

# Secure the broker (required): create an MQTT user
sudo mosquitto_passwd -c /etc/mosquitto/passwd beehive_user
```

Add to `/etc/mosquitto/mosquitto.conf`, then `sudo systemctl restart mosquitto`:

```ini
listener 1883
password_file /etc/mosquitto/passwd
allow_anonymous false
```

Then install **either** the Flask dashboard:

```bash
pip3 install paho-mqtt flask flask-socketio flask-cors
# copy server/ to ~/beehive-monitor and install the two systemd services
sudo cp server/beehive-subscriber.service server/beehive-web.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now beehive-subscriber beehive-web
# → open http://raspberrypi.local:5000
```

…**or** Home Assistant with the Mosquitto add-on — see [esp32/HOME_ASSISTANT_SETUP.md](esp32/HOME_ASSISTANT_SETUP.md).

Write down the server's IP address (`hostname -I`): the scale needs it.

### 2. Build the scale

Wire the load cell, HX711, temperature sensor and battery divider to your board:

- ESP32: [esp32/WIRING_DIAGRAM.md](esp32/WIRING_DIAGRAM.md)
- LoRa32: [esp32-lora32/README.md](esp32-lora32/README.md)
- Arduino UNO: [WIRING_DIAGRAM_ARDUINO_UNO_ESP01.md](WIRING_DIAGRAM_ARDUINO_UNO_ESP01.md)

### 3. Configure and flash the firmware

```bash
cd esp32                                 # or esp32-lora32 / arduino
cp config_template.h config.h            # arduino/: config_wifi_template.h → config_wifi.h
# edit WiFi SSID/password, MQTT broker IP, MQTT user/password, hive ID
pio run --target upload                  # or open the .ino in the Arduino IDE and click Upload
```

> 🔒 Your config file contains passwords — never commit it.

### 4. Calibrate the scale

Use [`calibrate/calibrate.ino`](calibrate/calibrate.ino) with a known weight (5–20 kg), then copy the calibration
factor and offset into your config. Full procedure: [esp32/CALIBRATION.md](esp32/CALIBRATION.md).

### 5. Test, then install at the hive

1. Check that messages arrive: `mosquitto_sub -h localhost -u beehive_user -P <password> -t "beehive/#" -v`
2. Let it run **24 hours indoors** and verify the readings in the dashboard.
3. **Check the WiFi signal at the hive** with a phone app: aim for **-65 dBm or better** — a weak signal drains the battery.
4. Seal the electronics in a weatherproof box (with silica gel), level the platform, put the hive on it.

Detailed checklist: [DEPLOYMENT_CHECKLIST.md](DEPLOYMENT_CHECKLIST.md).

---

## Repository Layout

```
arduibeescale/
├── esp32/            ESP32 firmware (recommended) + HA setup, wiring, calibration, Rock Pi guides
├── esp32-lora32/     Firmware for DollaTek / Heltec WiFi LoRa 32 (built-in OLED)
├── arduino/          Arduino UNO firmware (WiFi/MQTT, LCD variant, I2C scanner, legacy sketches)
├── calibrate/        Load-cell calibration sketch
├── server/           Flask dashboard + MQTT→SQLite subscriber + systemd services
├── img/              Logos, photos, Fritzing sketch
├── vendor/           Bundled HX711 library
└── *.md / *.yaml     Guides and Home Assistant templates (see Documentation Index)
```

---

## Configuration

The main settings live in your config header (`config.h` or `config_wifi.h`):

| Setting | Purpose | Example |
|---|---|---|
| `WIFI_SSID` / `WIFI_PASSWORD` | Your 2.4 GHz WiFi network | `"MyWiFi"` |
| `MQTT_BROKER` / `MQTT_PORT` | Server IP and port | `"192.168.1.100"`, `1883` |
| `MQTT_USER` / `MQTT_PASSWORD` | Credentials created with `mosquitto_passwd` (ESP32) | `"beehive_user"` |
| `HIVE_ID` / `HIVE_NAME` | **Unique per hive** (ESP32 — name shown in Home Assistant) | `"hive01"`, `"Beehive 1"` |
| `MQTT_CLIENT_ID` / `MQTT_TOPIC` | **Unique per hive** (Arduino UNO) | `"beehive-001"`, `"beehive/hive-001"` |
| `SLEEP_INTERVAL_HOURS` | Time between measurements | `2` |
| `SCALE_CALIBRATION` / `SCALE_OFFSET` | Values from the calibration step | `-21500.0`, `0` |

**Adding another hive** = flash another scale with a new `HIVE_ID` (ESP32) or `MQTT_CLIENT_ID` / `MQTT_TOPIC` (UNO).
The dashboard picks it up automatically on its first message.

### Flask REST API

| Endpoint | Returns |
|---|---|
| `GET /api/hives` | All known hives |
| `GET /api/hive/<id>/latest` | Latest reading |
| `GET /api/hive/<id>/history?hours=24` | Readings over a period |
| `GET /api/hive/<id>/stats?hours=24` | Min / max / average |
| `GET /api/status` | Server health |

---

## Troubleshooting

| Symptom | Most likely cause | What to check |
|---|---|---|
| Scale never connects to WiFi | Wrong credentials, weak signal, bad 3.3 V supply | SSID/password (case-sensitive), signal ≥ -65 dBm, 3.3 V with a multimeter, level shifter (UNO) |
| No data in the dashboard | MQTT credentials / IP, service stopped | `mosquitto_sub -t "beehive/#" -v`, `systemctl status mosquitto beehive-subscriber beehive-web` |
| Dashboard does not load | Flask service down, firewall | `journalctl -u beehive-web -n 50`, `sudo ufw allow 5000`, try the IP instead of `raspberrypi.local` |
| Weight jumps by several kg | Platform not level, wiring noise, bad calibration | Level the platform, shielded load-cell cable, recalibrate |
| Battery drains too fast | Weak WiFi → long connection times, interval too short | Improve signal (external antenna / router position), increase `SLEEP_INTERVAL_HOURS` |
| Hive too far from the router | > 100 m range | External antenna, WiFi relays — see [LONG_RANGE_WIFI_EXTENSION_GUIDE.md](LONG_RANGE_WIFI_EXTENSION_GUIDE.md) |

More: the troubleshooting sections of [esp32/README.md](esp32/README.md) and
[RASPBERRY_PI_SETUP_GUIDE.md](RASPBERRY_PI_SETUP_GUIDE.md).

---

## Documentation Index

**Getting started**
- [QUICK_START_WIFI_MQTT.md](QUICK_START_WIFI_MQTT.md) — 4-step quick start (Arduino + Flask)
- [esp32/README.md](esp32/README.md) — complete ESP32 guide (shopping list, setup, alerts, multiple hives)
- [ARCHITECTURE_COMPARISON_GUIDE.md](ARCHITECTURE_COMPARISON_GUIDE.md) — Flask vs Home Assistant

**Server**
- [RASPBERRY_PI_SETUP_GUIDE.md](RASPBERRY_PI_SETUP_GUIDE.md) — Raspberry Pi + Flask dashboard
- [esp32/ROCKPI_SETUP.md](esp32/ROCKPI_SETUP.md) — Rock Pi alternative
- [esp32/HOME_ASSISTANT_SETUP.md](esp32/HOME_ASSISTANT_SETUP.md) — Home Assistant setup
- [HOME_ASSISTANT_CONFIG_TEMPLATE.yaml](HOME_ASSISTANT_CONFIG_TEMPLATE.yaml) /
  [HOME_ASSISTANT_AUTOMATIONS_TEMPLATE.yaml](HOME_ASSISTANT_AUTOMATIONS_TEMPLATE.yaml) — ready-to-use YAML
- [LOCAL_MONITORING_ARCHITECTURE.md](LOCAL_MONITORING_ARCHITECTURE.md) — server architecture in depth

**Hardware**
- [esp32/WIRING_DIAGRAM.md](esp32/WIRING_DIAGRAM.md) — ESP32 wiring
- [WIRING_DIAGRAM_ARDUINO_UNO_ESP01.md](WIRING_DIAGRAM_ARDUINO_UNO_ESP01.md) /
  [WIRING_QUICK_REFERENCE.md](WIRING_QUICK_REFERENCE.md) — Arduino UNO wiring
- [esp32/CALIBRATION.md](esp32/CALIBRATION.md) — scale calibration
- [LCD_HARDWARE_SETUP.md](LCD_HARDWARE_SETUP.md), [LCD_QUICK_REFERENCE.md](LCD_QUICK_REFERENCE.md),
  [LCD_TESTING_GUIDE.md](LCD_TESTING_GUIDE.md) — optional LCD display

**Deployment & range**
- [DEPLOYMENT_CHECKLIST.md](DEPLOYMENT_CHECKLIST.md) — pre-deployment checks
- [SOFTWARE_SLEEP_QUICKSTART.md](SOFTWARE_SLEEP_QUICKSTART.md) — Arduino power management
- [LONG_RANGE_WIFI_EXTENSION_GUIDE.md](LONG_RANGE_WIFI_EXTENSION_GUIDE.md) /
  [WIFI_RELAY_500M_QUICK_START.md](WIFI_RELAY_500M_QUICK_START.md) — up to 500 m and beyond

Full list of documents: [DOCUMENTATION_INDEX.md](DOCUMENTATION_INDEX.md).

---

## Credits, Contributing & License

- **Original creator:** Hannes Oberreiter — beehive scale concept
- **Maintainer:** Jeremy JEANNE — WiFi/MQTT architecture, ESP32 editions, Home Assistant integration

Contributions are welcome: bug reports, new sensors or boards, field feedback, documentation improvements.
Please open an issue or a pull request.

This project is licensed under the **GNU General Public License v3** — see [LICENSE](LICENSE).
You may use, modify and redistribute it, provided derivative works stay open source under the same license.

<p align="center">🐝 Happy beekeeping! 🐝</p>
