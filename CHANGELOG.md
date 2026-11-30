
# Changelog

All notable changes to Shaggy's ESP32 Miner Monitor
are documented in this file.

Developed by Shaggy & Missy | ShaggyLabs © 2026

## v1.0.0-rc1 — Public Release Candidate
### Release Candidate Validation — November 30, 2026

- Successfully downloaded and extracted the GitHub repository.
- Created a local configuration using the supplied secrets template.
- Validated using Python 3.13 and ESPHome 2026.8.2.
- ESPHome configuration validation: PASSED.
- Compilation and hardware testing: Pending.
- Release candidate compilation: Not yet tested.
- Release candidate hardware testing: Not yet tested.
- Extended stability testing: Pending.

The operational v0.9.5 development firmware remains unchanged.

**Release status:** Pre-release for community testing and feedback.

### Added
- GitHub project repository.
- Installation guide.
- Troubleshooting guide.
- Developer credits and acknowledgments.
- MIT license and original copyright attribution.
- Example secrets configuration.
- Git ignore rules for private and generated files.

### Changed
- Prepared firmware for public distribution.
- Replaced personal miner IP addresses with examples.
- Updated release identification.

### Release Status
- Based on the tested v0.9.5 development firmware.
- Separate ESPHome validation and hardware testing pending.

## v0.9.5 — Stable Development Build

### Improved
- Automatic return to Dashboard when waking from
  a fully powered-off display.
- Touch-activated wake behavior.
- Sound-activated wake behavior.
- Version identification.

### Testing
- Configuration validation passed.
- Compilation and upload completed successfully.
- Wake behavior tested successfully.

## v0.9.4 — Acoustic Intelligence

### Added
- Built-in microphone support.
- Live ambient RMS and peak readings.
- Sound-activated display wake.
- Adjustable sound sensitivity.
- Sustained loud noise alerts.
- Automatic microphone and speaker switching.
- Persistent acoustic monitoring settings.

### Fixed
- Shared I2S audio bus conflicts.
- Speaker playback interruptions.
- Microphone recovery after notification playback.
- Notification self-triggering prevention.

### Testing
- TEST5 completed 42 functional tests successfully.
- Extended formal stability testing remains pending.

## v0.9.3 — Interface Refinement

### Changed
- Simplified main navigation to Dashboard and Settings.
- Removed redundant Miners tab.
- Consolidated miner configuration.
- Improved power control interface.
- Added dedicated ESP32 restart control.

## v0.9.2 — Settings Organization

### Added
- Consolidated Settings interface.
- Dedicated About section.
- Standalone power control button.

### Improved
- Display brightness controls.
- Network settings organization.
- Alert settings organization.
- Touchscreen navigation.

## v0.9.1 — Smart Display Power Management

### Added
- Automatic display dimming.
- Display sleep and wake functionality.
- Configurable brightness.
- Adjustable polling intervals.
- Display power management improvements.

### Improved
- Touch wake behavior.
- Background miner monitoring.
- Protection against accidental button activation
  when waking the display.

## v0.9.0 — Web Interface Improvements

### Improved
- Web interface organization.
- System information presentation.
- Settings accessibility.
- Local network management.

## v0.8.x — Alerts, Security and Audio

### Added
- Discord webhook notifications.
- Miner offline and recovery alerts.
- High temperature alerts.
- Low hashrate alerts.
- Best share notifications.
- Block notifications where supported.
- Automatic and manual daily reports.
- Electricity cost estimates.
- Editable miner IP addresses.
- Web interface authentication.
- Built-in speaker notifications.
- Individual notification sound settings.
- Speaker volume control.
- Quiet hours.

### Fixed
- Audio playback instability.
- Runtime-generated audio issues.
- Miner communication and timeout handling.

## v0.7.x — Miner Controls

### Added
- Individual miner restart controls.
- Restart all miners.
- Nexus L1 pause and resume controls.
- Confirmation dialogs.
- Improved Wi-Fi network selection.

### Fixed
- Miner control API request formatting.

## v0.6 — Live Miner Monitoring

### Added
- Thor2 SHA-256 miner integration.
- Nexus L1 Scrypt miner integration.
- Live hashrate readings.
- Temperature monitoring.
- Power consumption readings.
- Fan speed monitoring.
- Miner status indicators.

## v0.5 — Network Configuration

### Added
- Wi-Fi network selection.
- Password visibility controls.
- Saved network configuration.
- Improved touchscreen network setup.

## v0.4.x — Touchscreen Interface

### Added
- Touchscreen Wi-Fi configuration.
- On-screen settings controls.

### Fixed
- User interface layout issues.
- Configuration validation errors.

## v0.3 — Network Connectivity

### Added
- Wi-Fi connectivity.
- Local IP address display.
- Embedded web interface.
- Initial dashboard development.

## Early Development — Hardware Bring-Up

### Achievements
- Identified the correct ES3C35P hardware configuration.
- Created a complete factory firmware backup.
- Resolved the black screen problem.
- Established ST77922 Quad SPI display operation.
- Established ST7123 touchscreen operation.
- Configured PSRAM and flash memory.
- Established landscape LVGL rendering.

Special thanks to Jamie Meredith for the original
ES3C35P hardware research and ESPHome configuration.

## Future Development

Potential improvements for future releases:

- Configuration backup and restore.
- Additional supported miner models.
- Extended stability testing.
- Additional performance optimizations.
- Community-requested improvements.

These are potential features, not guaranteed
release commitments.

## Development Milestones

- Working display and touchscreen.
- Live cryptocurrency miner monitoring.
- Remote miner controls.
- Discord notifications.
- Local web management.
- Audio notifications.
- Acoustic monitoring.
- Smart display power management.
- GitHub release preparation.

From a completely black screen to a fully functioning
touchscreen cryptocurrency miner monitor.

---

Developed by Shaggy & Missy

ShaggyLabs © 2026

Built with coffee, code, determination and cold beer.

COMPILE OR DIE!
