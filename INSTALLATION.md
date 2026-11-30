
# Installation Guide

## Shaggy's ESP32 Miner Monitor

Developed by Shaggy & Missy | ShaggyLabs © 2026

## 1. Supported Hardware

This project was developed using the Hosyond ES3C35P
ESP32-S3 touchscreen module.

| Component | Specification |
|---|---|
| Processor | ESP32-S3 |
| Display | 3.5-inch IPS |
| Resolution | 480 x 320 landscape |
| Display controller | ST77922 |
| Display interface | Quad SPI |
| Touch controller | ST7123 |
| Flash memory | 16 MB |
| PSRAM | 8 MB |
| Audio codec | ES8311 |
| Connectivity | Wi-Fi |
| Programming | USB-C |

Other ESP32 touchscreen modules may require modifications.

## 2. Software Requirements

Development environment:

- Windows 11
- Python 3.13
- ESPHome 2026.8.2
- Windows Command Prompt
- USB data cable

Arduino IDE is not required.

## 3. Install Python

Download Python 3.13 from:

https://www.python.org/downloads/

During installation, enable the option to add Python
to your PATH if available.

Open Command Prompt and verify the installation:

    py -3.13 --version

## 4. Install ESPHome

Run:

    py -3.13 -m pip install esphome==2026.8.2

Verify the installation:

    py -3.13 -m esphome version

## 5. Download the Project

From the GitHub repository:

1. Click the green Code button.
2. Select Download ZIP.
3. Extract the ZIP archive.
4. Open Command Prompt in the extracted folder.

Required project files:

- shaggy-miner-monitor.yaml
- st77922-init-sequence.yaml
- mdi_icons.json
- secrets.example.yaml

Keep these files together in the same directory.

## 6. Configure Your Secrets

Create your private configuration file:

    copy secrets.example.yaml secrets.yaml

Open secrets.yaml:

    notepad secrets.yaml

Replace the example values with your own configuration.

Configure your Wi-Fi credentials, API encryption key,
OTA password, web interface credentials and Discord
webhook as required by the configuration template.

Never publish or share your secrets.yaml file.

Use unique, strong credentials.

## 7. Identify Your USB Port

Connect the ESP32 using a USB data cable.

Run:

    py -3.13 -m serial.tools.list_ports -v

Alternatively, open Windows Device Manager and look
under Ports (COM & LPT).

Our development device used COM8.

Your device may use a different COM port.

## 8. Back Up the Original Firmware

IMPORTANT:

Before flashing your device, we strongly recommend
creating a backup of the original factory firmware.

Install esptool:

    py -3.13 -m pip install esptool

For the supported 16 MB device:

    py -3.13 -m esptool --chip esp32s3 --port COM8 read_flash 0x0 0x1000000 factory_backup.bin

Replace COM8 with your actual USB port.

If your esptool version uses read-flash instead of
read_flash, use the command shown in its help output.

A complete 16 MB backup should contain 16,777,216 bytes.

Keep this backup somewhere safe.

Do not upload your factory firmware backup to GitHub.

## 9. Validate the Configuration

Run:

    py -3.13 -m esphome config shaggy-miner-monitor.yaml

Correct any configuration errors before continuing.

## 10. Compile the Firmware

Run:

    py -3.13 -m esphome compile shaggy-miner-monitor.yaml

The first compilation may take several minutes or longer
because ESPHome must download development dependencies.

Wait until ESPHome reports a successful compilation.

COMPILE OR DIE!

## 11. Upload the Firmware

Run:

    py -3.13 -m esphome upload shaggy-miner-monitor.yaml --device COM8

Replace COM8 with your actual USB port.

Do not disconnect the ESP32 during the upload.

After the upload completes:

1. Disconnect power.
2. Wait approximately 10 seconds.
3. Reconnect power.
4. Allow the device to boot.

## 12. Configure Your Miners

Open Settings on the touchscreen.

Select Miner Configuration.

Enter the local IP addresses of your supported miners.

Currently supported:

- Thor2 — SHA-256
- Nexus L1 — Scrypt

Save your settings and return to the Dashboard.

Allow time for the first telemetry updates.

The ESP32 and miners must be reachable over the
local network.

## 13. Access the Web Interface

The ESP32 displays its local IP address on the screen.

Open a web browser on a device connected to the
same network.

Enter:

    http://YOUR-ESP32-IP/

Log in using your configured web interface credentials.

Do not expose the ESP32 web interface directly
to the internet.

## 14. Configure Alerts

Configure your Discord webhook and alert preferences.

Available features include:

- Miner offline and recovery notifications
- High temperature alerts
- Low hashrate alerts
- New best share notifications
- Block notifications where supported
- Automatic daily reports
- Manual reports
- Electricity cost estimates

Use the available test notification feature to
verify your Discord configuration.

## 15. Personalize Your Monitor

Explore the available settings:

- Display brightness
- Automatic dimming
- Automatic screen-off
- Night mode
- Polling intervals
- Speaker volume
- Individual notification sounds
- Quiet hours
- Ambient sound monitoring
- Sound-activated screen wake

Ambient sound readings are relative dBFS measurements,
not calibrated sound pressure levels.

## 16. Troubleshooting

If you encounter problems, consult TROUBLESHOOTING.md
once it is available.

Common issues include:

- Incorrect USB port
- USB charging-only cable
- Incorrect Wi-Fi credentials
- Missing configuration files
- Incompatible hardware
- Incorrect miner IP addresses
- Display initialization problems

## Release Status

The v0.9.5 development firmware was tested on the
original development hardware.

The v1.0.0-rc1 distribution is a sanitized release
candidate and requires separate validation,
compilation and hardware testing.

Always keep a backup of your working firmware.

## Credits

Special thanks to Jamie Meredith for the original
ES3C35P hardware research and ESPHome configuration.

https://github.com/jlmeredith/ES3C35P

See CREDITS.md and LICENSE for additional information.

---

Developed by Shaggy & Missy

ShaggyLabs © 2026

Built with coffee, code, determination and cold beer.

COMPILE OR DIE!
