
# Troubleshooting Guide

## Shaggy's ESP32 Miner Monitor

Developed by Shaggy & Missy | ShaggyLabs © 2026

This guide documents problems encountered during
development, working solutions and recommended
diagnostic procedures.

## 1. Black Screen After Flashing

### Symptoms

- Backlight illuminates.
- Display remains completely black.
- ESP32 appears to be running.
- Firmware uploads successfully.

### Possible Causes

- Incorrect display controller.
- Incorrect display initialization sequence.
- Incorrect SPI configuration.
- Incorrect display dimensions or rotation.
- Incompatible hardware configuration.

### Solution

The supported ES3C35P board uses the ST77922
display controller with Quad SPI.

Do not confuse the ST77922 with the ST7796.

Use the supplied st77922-init-sequence.yaml file
and the hardware configuration provided in the project.

After flashing, disconnect power for approximately
10 seconds before reconnecting.

Special thanks to Jamie Meredith for the working
ES3C35P display configuration.

## 2. Display Hardware Reference

| Function | Configuration |
|---|---|
| Display controller | ST77922 |
| SPI mode | Quad SPI |
| SPI clock | GPIO12 |
| SPI data 0 | GPIO11 |
| SPI data 1 | GPIO13 |
| SPI data 2 | GPIO14 |
| SPI data 3 | GPIO9 |
| Chip select | GPIO10 |
| Backlight | GPIO41 |
| I2C SDA | GPIO38 |
| I2C SCL | GPIO39 |
| Touch controller | ST7123 |
| Touch address | 0x55 |
| Touch reset | GPIO48 |
| Flash | 16 MB |
| PSRAM | 8 MB Octal |

These settings apply to the supported development board.
Other hardware revisions may differ.

## 3. Touchscreen Not Responding

Check the following:

- Correct ST7123 touchscreen configuration.
- Correct I2C pins and address.
- Correct touchscreen reset pin.
- Display rotation settings.
- Successful display initialization.

Avoid adding unnecessary touchscreen transformations
to the supplied working configuration.

## 4. Python or ESPHome Command Not Found

Verify Python:

    py -3.13 --version

Verify ESPHome:

    py -3.13 -m esphome version

If ESPHome is missing:

    py -3.13 -m pip install esphome==2026.8.2

Python 3.13 was used during development.

Using a different Python version may introduce
dependency compatibility problems.

## 5. Configuration Validation Failed

Run:

    py -3.13 -m esphome config shaggy-miner-monitor.yaml

Check for:

- Missing secrets.yaml.
- Missing initialization sequence file.
- Incorrect YAML indentation.
- Duplicate component IDs.
- Missing secret definitions.
- Incompatible ESPHome versions.

Always resolve validation errors before compiling.

## 6. Compilation Takes Too Long

The initial compilation may take considerably longer
because ESPHome downloads the required dependencies.

Subsequent compilations may be faster.

Recommendations:

- Allow the compilation to finish.
- Ensure sufficient available disk space.
- Maintain a stable internet connection.
- Avoid interrupting dependency downloads.
- Read the actual error if compilation fails.

A long compilation does not necessarily indicate
a problem.

We compiled this project many times during development.

COMPILE OR DIE!

## 7. ESP32 Not Detected

Check the following:

- USB cable supports data transfer.
- USB cable is securely connected.
- Correct COM port is selected.
- Another program is not using the serial port.

List available serial ports:

    py -3.13 -m serial.tools.list_ports -v

Our development board used COM8.

Your COM port may be different.

## 8. Firmware Upload Failed

Confirm that compilation completed successfully.

Close any application using the ESP32 serial port.

Run:

    py -3.13 -m esphome upload shaggy-miner-monitor.yaml --device COM8

Replace COM8 with your actual port.

If necessary, follow the board manufacturer's
instructions for entering download mode.

Do not disconnect power during flashing.

## 9. Wi-Fi Connection Problems

Check:

- Wi-Fi network name.
- Wi-Fi password.
- Wireless signal strength.
- Availability of a 2.4 GHz Wi-Fi network.
- Router access restrictions.

Use the touchscreen network settings when available.

Never publish your Wi-Fi credentials.

## 10. Miners Display OFFLINE

Verify that:

- The miner is powered on.
- The miner is connected to the network.
- The miner IP address is correct.
- The ESP32 can reach the miner.
- The miner model is supported.

Open the miner's own web interface from a computer
connected to the same network.

If the miner uses DHCP, its IP address may have changed.

Consider creating DHCP reservations in your router.

## 11. Miner API Troubleshooting

### Thor2

Telemetry endpoint:

    http://MINER-IP/v2/miner/status

### Nexus L1

Telemetry endpoint:

    http://MINER-IP/api/telemetry

Replace MINER-IP with the actual miner address.

These endpoints can be tested using a web browser
or Windows Command Prompt.

Examples:

    curl http://MINER-IP/v2/miner/status

    curl http://MINER-IP/api/telemetry

Firmware updates from miner manufacturers may change
API behavior or response formats.

## 12. Miner Controls Not Working

Supported controls:

| Control | Thor2 | Nexus L1 |
|---|---|---|
| Restart | Yes | Yes |
| Pause | No | Yes |
| Resume | No | Yes |

Allow sufficient time for a miner to restart
or resume mining.

The dashboard may require several polling cycles
before displaying the updated status.

## 13. Discord Notifications Not Working

Check:

- Discord webhook URL.
- Internet connectivity.
- Individual alert settings.
- Alert thresholds.
- Notification cooldown periods.
- Discord channel permissions.

Verify that the webhook has not been deleted
or regenerated.

Never publish your Discord webhook URL.

If a webhook is accidentally exposed, regenerate it.

## 14. Speaker Not Working

Check:

- Speaker connection.
- Master Sound setting.
- Speaker volume.
- Individual notification sound settings.
- Quiet hours.
- Audio codec configuration.

Power off the board before connecting or
disconnecting the speaker.

### Audio Hardware Reference

| Function | Configuration |
|---|---|
| Audio codec | ES8311 |
| I2C address | 0x18 |
| I2S MCLK | GPIO17 |
| I2S BCLK | GPIO18 |
| I2S LRCLK | GPIO21 |
| Speaker data | GPIO15 |
| Microphone data | GPIO16 |
| Amplifier enable | GPIO1, active LOW |

## 15. I2S Bus Busy Errors

During development, simultaneous microphone and
speaker operation caused shared I2S bus conflicts.

Typical symptoms included:

- Speaker playback failing.
- Repeated bus busy warnings.
- Microphone operation preventing speaker playback.

The later development firmware introduced automatic
switching between microphone and speaker operation.

The microphone temporarily releases the audio bus
during notification playback and resumes afterward.

Avoid modifying the audio switching logic unless
you understand the shared hardware configuration.

## 16. Ambient Sound Readings

Ambient sound readings are relative dBFS measurements.

They are not calibrated dB SPL measurements.

A reading approaching 0 dBFS indicates that the
digital audio signal is approaching full scale.

A loud clap may cause the peak reading to reach
0 dBFS or produce clipping.

This does not mean that the environment is silent.

Adjust sound sensitivity for your environment.

## 17. Sound-Activated Wake Problems

Check:

- Ambient monitoring is enabled.
- Sound-activated wake is enabled.
- Wake sensitivity is appropriate.
- Background miner fan noise is not excessive.

Notification playback temporarily interrupts
microphone monitoring to avoid self-triggering.

Normal touchscreen wake remains available.

## 18. Display Appears To Turn Off

Check the display power settings:

- Automatic dimming.
- Automatic screen-off.
- Night mode.
- Brightness settings.

Touch the display to wake it.

The v0.9.5 development firmware was updated to
return to the Dashboard when waking from
a fully powered-off display.

## 19. Web Interface Not Accessible

Check:

- Correct ESP32 IP address.
- Local network connectivity.
- Web interface username and password.
- Router network isolation settings.

Use:

    http://YOUR-ESP32-IP/

The web interface uses local network authentication.

Do not expose it directly to the internet.

## 20. View ESPHome Diagnostic Logs

Connect the ESP32 using USB.

Run:

    py -3.13 -m esphome logs shaggy-miner-monitor.yaml --device COM8

Replace COM8 with your actual serial port.

Press Ctrl+C to stop viewing logs.

Remove private IP addresses, credentials and webhook
URLs before sharing diagnostic information.

## 21. Restore Original Factory Firmware

WARNING:

Restoring factory firmware overwrites the current
ESP32 firmware and may overwrite saved settings.

Only use a verified backup created from your
own compatible device.

For the supported 16 MB board:

    py -3.13 -m esptool --chip esp32s3 --port COM8 write_flash 0x0 factory_backup.bin

Some esptool versions use write-flash instead
of write_flash.

After restoring:

1. Disconnect power.
2. Wait approximately 10 seconds.
3. Reconnect power.

Factory firmware is not distributed with this project.

## 22. Reporting a Problem

When submitting a GitHub issue, include:

- Hardware model.
- Firmware version.
- ESPHome version.
- Python version.
- Operating system.
- Description of the problem.
- Steps to reproduce the problem.
- Relevant diagnostic logs.
- Screenshots when appropriate.

Never include passwords, API encryption keys,
Discord webhook URLs or private configuration files.

## Known Limitations

- Currently supports Thor2 and Nexus L1 miners.
- Ambient sound readings are not calibrated SPL.
- Microphone monitoring pauses during speaker playback.
- Configuration backup and restore is not implemented.
- Other touchscreen boards are not guaranteed compatible.
- Extended formal stability testing remains incomplete.
- The sanitized v1.0.0-rc1 release requires validation.

## Final Advice

Keep backups of working firmware.

Make one controlled change at a time when diagnosing
hardware problems.

Validate before compiling.

Compile before uploading.

Never give up just because the screen is black.

We started with a black screen and ended up building
a complete touchscreen cryptocurrency miner monitor.

---

Developed by Shaggy & Missy

ShaggyLabs © 2026

Built with coffee, code, determination and cold beer.

COMPILE OR DIE!
