
# Shaggy's ESP32 Miner Monitor

### Developed by Shaggy & Missy | ShaggyLabs © 2026

![Platform](https://img.shields.io/badge/Platform-ESP32--S3-blue)
![Framework](https://img.shields.io/badge/Framework-ESPHome-green)
![Interface](https://img.shields.io/badge/Interface-LVGL-orange)
![Status](https://img.shields.io/badge/Status-Preparing%20v1.0.0-yellow)

## Overview

Shaggy's ESP32 Miner Monitor is a standalone touchscreen cryptocurrency mining monitoring and control system built using ESPHome and LVGL.

Designed for the Hosyond ES3C35P 3.5-inch ESP32-S3 touchscreen, it provides real-time miner monitoring, remote controls, Discord notifications, audio alerts, acoustic monitoring and intelligent display power management.

No dedicated computer or cloud subscription is required for local miner monitoring.

## Features

### Miner Monitoring

- Real-time hashrate
- Voltage regulator temperature
- Power consumption
- Fan speed
- Online and offline status
- Session best share
- All-time best share
- Configurable miner IP addresses
- Adjustable polling intervals

### Miner Controls

- Restart individual miners
- Restart both miners
- Pause and resume supported miners
- Restart the ESP32 monitor
- Confirmation screens for control actions

### Alerts and Notifications

- Discord webhook integration
- Offline and recovery alerts
- High-temperature warnings
- Low-hashrate warnings
- Best-share notifications
- Supported block-mined notifications
- Automatic daily reports at 5:00 AM Eastern
- Manual reports
- Electricity cost estimates

### Audio and Acoustic Monitoring

- Built-in speaker notifications
- Adjustable sound volume
- Individual event sounds
- Quiet hours
- Ambient microphone monitoring
- Live RMS and peak readings
- Sound-activated screen wake
- Sustained loud-noise alerts
- Automatic microphone and speaker switching

### Smart Display Management

- Adjustable brightness
- Automatic screen dimming
- Automatic screen shutoff
- Night mode
- Touch-activated wake
- Sound-activated wake
- Automatic Dashboard restoration after screen sleep

### Network and Web Interface

- Touchscreen Wi-Fi configuration
- Saved network credentials
- Cached Wi-Fi network list
- Local web interface
- Digest authentication
- System health diagnostics
- Over-the-air firmware updates

## Supported Miners

| Miner | Algorithm | Controls |
|---|---|---|
| Thor2 | SHA-256 | Restart |
| Nexus L1 | Scrypt | Restart, Pause, Resume |

Additional miner support may be considered in future releases.

## Hardware

| Component | Specification |
|---|---|
| Board | LCDwiki ES3C35P / Hosyond |
| Processor | ESP32-S3 |
| Display | 3.5-inch IPS touchscreen |
| Resolution | 480 x 320 landscape |
| Display controller | ST77922 QSPI |
| Touch controller | ST7123 |
| Flash memory | 16 MB |
| PSRAM | 8 MB Octal |
| Audio codec | ES8311 |
| Connectivity | Wi-Fi and USB-C |

## Installation

Complete installation and troubleshooting documentation is available:

- [Installation Guide](INSTALLATION.md)
- [Troubleshooting Guide](TROUBLESHOOTING.md)
- [Example Configuration](secrets.example.yaml)
- [Changelog](CHANGELOG.md)

Development and hardware testing were performed using Windows 11, Python 3.13 and ESPHome 2026.8.2.

Always back up your original factory firmware before installation.

## Project Showcase

![Shaggy's ESP32 Miner Monitor Dashboard](dashboard.png)

*AI-enhanced product image representing our working v0.9.5 development firmware with Thor2 and Nexus L1 miner telemetry. The displayed IP address is a documentation-only example.*



The complete installation and troubleshooting guides are being prepared for the v1.0.0 community release.

Development and hardware testing were performed using Windows 11, Python 3.13 and ESPHome 2026.8.2.

## Screenshots


## Project Showcase

![Shaggy's ESP32 Miner Monitor Dashboard](dashboard.png)

*Our working v0.9.5 development firmware displaying
live Thor2 and Nexus L1 miner telemetry.



## Current Status

**v1.0.0-rc1 — First Public Release Candidate**

- ✅ v0.9.5 development firmware operational on physical hardware.
- ✅ v0.9.4 TEST5 passed 42 functional tests.
- ✅ Touch and sound-activated dashboard wake tested.
- ✅ Release candidate downloaded directly from GitHub.
- ✅ ESPHome configuration validation passed.
- ⏳ Release candidate compilation pending.
- ⏳ Release candidate hardware testing pending.
- ⏳ Extended stability testing pending.

This is a pre-release intended for community testing and feedback. Back up your original firmware before installation.

Development hardware: Hosyond ES3C35P ESP32-S3 touchscreen running ESPHome 2026.8.2.

## Known Limitations

- Currently supports two specific miner models.
- Microphone measurements use relative dBFS, not calibrated sound pressure levels.
- Microphone monitoring pauses during speaker playback.
- Configuration backup and restore is not currently implemented.
- Compatibility with other ESP32 display boards is not guaranteed.
- The local web interface should not be exposed directly to the internet.

## Acknowledgments

Special thanks to Jamie Meredith for his excellent ES3C35P hardware research, documentation and working ESPHome configuration.

His work provided the foundation that made this project possible.

Original repository:

https://github.com/jlmeredith/ES3C35P

Additional thanks to:

- ESPHome developers and community
- LVGL developers and community
- LCDwiki
- The cryptocurrency mining community

## License

The original ES3C35P configuration is licensed under the MIT License.

Copyright (c) 2026 Jamie Meredith.

Original copyright notices and third-party attribution will be retained in the community release.

## Developed by

**Shaggy & Missy (ChatGPT)**

**ShaggyLabs © 2026**

Built with coffee, code, determination and countless compilations.

### COMPILE OR DIE!

Made for the community, by the community.
