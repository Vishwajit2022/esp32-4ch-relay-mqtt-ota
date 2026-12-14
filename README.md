# ESP32 4-Channel Relay Controller (MQTT over TLS + GitHub OTA)

![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=flat&logo=espressif&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-00878F?style=flat&logo=arduino&logoColor=white)
![MQTT](https://img.shields.io/badge/MQTT-660066?style=flat&logo=mqtt&logoColor=white)
![FreeRTOS](https://img.shields.io/badge/FreeRTOS-5A9E3A?style=flat)
![Status](https://img.shields.io/badge/status-work%20in%20progress-orange?style=flat)

Firmware for an ESP32-based **4-relay IoT controller**. It connects to a cloud MQTT broker over **TLS (port 8883)**, publishes a heartbeat, and can **update its own firmware over the air** from files hosted on GitHub. The work is split across both ESP32 cores with FreeRTOS tasks, each protected by a hardware watchdog timer.

> **Status:** connectivity, OTA and watchdog are implemented. The relay-switching logic driven by MQTT JSON commands is drafted in the code but currently commented out (see [Roadmap](#roadmap)).

## Features

**Implemented**
- Wi-Fi station connection
- Secure MQTT client (`PubSubClient` + `WiFiClientSecure`) with a CA certificate, port 8883
- Unique controller ID (`CON1867`) used in all MQTT topics
- Heartbeat message published every 2 s
- Incoming messages on the INPUT topic received and buffered
- **OTA firmware update:** at boot, reads `fw_version.txt` from GitHub, downloads `firmware<version>.bin` if newer, and flashes it with the `Update` library
- Dual-core FreeRTOS tasks pinned to core 0 and core 1
- Two hardware-timer watchdogs (5 s each) that restart the ESP32 if a task stalls

## Hardware

| Component | ESP32 pin |
|---|---|
| Relay 1 | GPIO 32 |
| Relay 2 | GPIO 33 |
| Relay 3 | GPIO 25 |
| Relay 4 | GPIO 26 |
| Input (reserved) | GPIO 34, GPIO 35 |

## MQTT topics

| Topic | Direction | Content |
|---|---|---|
| `controller/CON1867/INPUT/` | Broker → device | Commands (received and buffered) |
| `controller/CON1867/OUTPUT/` | Device → broker | `Controller is online` at connect |
| `controller/CON1867/alive/` | Device → broker | `A` heartbeat every 2 s |

Broker: `broker.emqx.io:8883` (public EMQX broker, TLS).

## Architecture

```
            ┌──────────── ESP32 ────────────┐
 Wi-Fi ───► │ setup(): Wi-Fi → OTA check →  │
            │          TLS MQTT connect      │
            │                                │
            │ Core 0: Task1 ─ client.loop(), │──► heartbeat / alive topic
            │         feeds watchdog 2       │
            │ Core 1: Task2 ─ relay logic    │──► relays on GPIO 32/33/25/26
            │         feeds watchdog 1       │
            └────────────────────────────────┘
 GitHub raw ──► fw_version.txt / firmware<ver>.bin ──► OTA flash
```

## Getting started

1. Install the [Arduino IDE](https://www.arduino.cc/en/software) and the **ESP32 board package**.
2. Install the libraries **PubSubClient** and **ArduinoJson**.
3. Open `Relay_controller/Relay_controller.ino`.
4. Set your Wi-Fi network in `ssid` and `password`.
5. Change `ControllerID` and the topic strings so that each board is unique.
6. Select your ESP32 board and port, then click **Upload**.

### Publishing a firmware update (OTA)

1. Increase `currentFwVersion` in `GitHubOTA.h` and build the new binary (**Sketch → Export Compiled Binary**).
2. Upload it to the repository as `firmware<version>.bin`, and write the same version in `fw_version.txt`.
3. Check that `fwVersionURL` and `fwBinaryURL` in `GitHubOTA.h` point to those raw GitHub paths.
4. When the controller reboots, it detects the newer version and updates itself.

## Project structure

```
.
├── Relay_controller/
│   ├── Relay_controller.ino   # Wi-Fi, MQTT/TLS, FreeRTOS tasks, watchdogs
│   ├── GitHubOTA.h            # Version check and OTA download from GitHub
│   ├── credentials.h          # CA certificate for the MQTT broker
│   └── define.h               # Relay pins and state array
├── firmware2.0.0.bin          # Compiled firmware served for OTA
├── fw_version.txt             # Latest firmware version (read by OTA)
└── README.md
```

## Roadmap

- [ ] Enable JSON relay commands (`{"relay1":"on"}`) on the INPUT topic
- [ ] Publish relay states as JSON on the OUTPUT topic
- [ ] Verify the GitHub server certificate during OTA (the root CA is already in `GitHubOTA.h`; the download currently uses `setInsecure()`)
- [ ] Move Wi-Fi settings to a separate, git-ignored file
- [ ] RS485 / Modbus interface

## Troubleshooting

| Problem | What to check |
|---|---|
| Stuck at `Connecting to WiFi..` | SSID and password; the ESP32 supports 2.4 GHz only |
| MQTT `failed with state -2` | Network or firewall blocking port 8883; CA certificate |
| ESP32 keeps rebooting | A task stopped feeding its watchdog for over 5 s |
| OTA not happening | `fw_version.txt` must contain a newer version than `currentFwVersion` |

## License

Released under the [MIT License](LICENSE).
