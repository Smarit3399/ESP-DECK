# ESPDeck

A DIY stream deck built on ESP8266/ESP32 with a Python companion app. Customize buttons to open apps, play sounds, or fire game macros. The display shows the current active app, system stats, or racing telemetry depending on the active preset. Everything is configurable through the companion app — no reflashing needed to change button actions.

## Hardware

| Component | Part |
|---|---|
| MCU | ESP8266 NodeMCU *(ESP32 coming soon)* *(Other MCU coming soon also)* |
| Display | SSD1306 128×64 OLED *(TFT coming soon)* |
| Buttons | 2×2 button matrix *(expandable)* |
| Input | Rotary encoder with push button |

## Features

- Customizable button actions per preset — launch apps, hotkeys, macros, sounds
- Rotary encoder to switch between presets
- Display shows active app, system stats, media info, or racing telemetry
- Python companion app with UI for editing button assignments
- Ships as a standalone .exe — no Python install needed

## Repo structure

- `/firmware` — Arduino sketch for ESP8266/ESP32
- `/companion` — Python companion app
- `/assets` — wiring diagrams and photos

## Setup

coming soon.

## License

MIT