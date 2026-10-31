# KinConductor

KinConductor is an open-source PlatformIO firmware project for the KinCony
KC868-A6 ESP32-WROOM-32 controller. It provides a local WebGUI and modular
peripheral interfaces for board I/O, sensors, automation and diagnostics.

The current documented project version is **1.1.3**. The full expansion plan
is still in progress. Features that depend on optional hardware or build flags
are not necessarily enabled in the maintained firmware profiles.

## Features

- Six relay outputs, eight digital inputs and four 12-bit analog inputs.
- Configurable sensors, OLED pages, typed IO actions and schema-driven settings.
- IFTTT rules, BLE presence, Wi-Fi/UDP/serial transports and PWM output.
- Two-point calibrated current measurements on four analog channels.
- Board-resource diagnostics, firmware capabilities and release packaging.

## Quick start

Install PlatformIO, connect the KC868-A6 over USB and identify its serial port.
Build and upload the base profile and its matching WebGUI filesystem separately:

```sh
pio run -e kc868-a6
pio run -e kc868-a6 -t upload --upload-port /dev/ttyUSB0
pio run -e kc868-a6 -t uploadfs --upload-port /dev/ttyUSB0
```

Replace `/dev/ttyUSB0` with the correct port for your system. Firmware and
LittleFS assets must come from the same source version. After startup, connect
to the `KC868-A6-XXXX` setup access point and open `http://192.168.4.1` if no
Wi-Fi network has been configured. Otherwise, use the device IP or
`http://kinconductor.local` when mDNS is available.

## Important limits

- Confirm the board, serial port and safe state of connected loads before
	uploading. Relay rules may run after startup.
- Routine firmware and filesystem uploads are separate operations and preserve
	NVS. Do not erase flash or change the partition table for a routine update.
- The dashboard uses HTTP, not encrypted HTTPS. Keep it on a trusted local
	network and do not expose it directly to the internet.
- The coprocessor profile configures a diagnostic UART; it does not implement
	a Zigbee/Thread stack or the P17 coprocessor protocol.
- KC868-Ax aliases other than A6 reuse the A6 baseline pin map and are not
	electrically validated profiles for those boards.
- Analog inputs are conditioned for 0–5 V. Current-loop sensors need a
	suitable receiver; two-point calibration is not AC RMS measurement or a
	safety/protection function. Verify the exact board revision and wiring.

## Documentation

The detailed, version-controlled guides are maintained in the
[main repository](https://github.com/RobertRupa/KinConductor/tree/master/docs):

- [Build, tests and deployment](https://github.com/RobertRupa/KinConductor/blob/master/docs/build.md)
- [First start, Wi-Fi and web access](https://github.com/RobertRupa/KinConductor/blob/master/docs/first-start.md)
- [WebGUI guide](https://github.com/RobertRupa/KinConductor/blob/master/docs/webgui.md)
- [Board resources, pinout and wiring](https://github.com/RobertRupa/KinConductor/blob/master/docs/hardware.md)
- [Peripherals, interfaces and automation](https://github.com/RobertRupa/KinConductor/blob/master/docs/peripherals.md)
- [Current measurement and calibration](https://github.com/RobertRupa/KinConductor/blob/master/docs/current-measurement.md)
- [Manufacturer sources and compatibility](https://github.com/RobertRupa/KinConductor/blob/master/docs/manufacturer-sources.md)
- [Release images and GitHub Actions](https://github.com/RobertRupa/KinConductor/blob/master/docs/releases.md)
- [Architecture and refactoring status](https://github.com/RobertRupa/KinConductor/blob/master/docs/refactoring.md)
- [Project README](https://github.com/RobertRupa/KinConductor/blob/master/README.md)

See the [KC868-A6 Attribution License](https://github.com/RobertRupa/KinConductor/blob/master/LICENSE)
for project licensing terms.
