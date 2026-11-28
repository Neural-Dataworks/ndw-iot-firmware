# Changelog

All notable changes to this project are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Each firmware image has its own [Semantic Versioning](https://semver.org/)
revision (the `revision` in its `build.json`); this changelog groups changes by
date because one change often moves several images. Dates are ISO 8601.

## [Unreleased]

### Added

- README: a get-started path, the NDW BLE Gateway, each device image with its
  board, revision and protocols, and a chip-level power comparison.
- Community health files, a changelog, dependabot configuration, and a CI step
  that tags each image revision (`<kind>/v<revision>`) that has no tag yet and
  creates a GitHub Release for it. Revisions published before this change are
  tagged at the first run on `main`, at the commit current then.

### Changed

- The flasher host is `flash.meterfax.com` (#8).
- GitHub Actions are pinned by commit SHA, and the workflow's token is
  read-only except in the job that publishes.

## Before the first tagged release

No git tags or GitHub Releases existed for images before this changelog; the
revisions below are reconstructed from the history of each `build.json` on
`main`. Dates are when a revision first appeared there.

### 2026-09-30

- `ndw/heltec/wifi-lora-32-v3/lora/probe` 0.6.0, 0.6.1.
- `ndw/heltec/wifi-lora-32-v3/lora/gateway` 0.2.0, 0.2.1.
- `ndw/espressif/esp32/c3/bl/lorawan-fleet` 0.1.0, 0.1.1 (new: the meter fleet
  over Bluetooth, on any 4MB ESP32-C3).
- `ndw/espressif/esp32/c3/bl/lorawan-gateway` 0.1.0, 0.1.1 (new: the Bluetooth
  gateway).
- Removed the ESP32-C3 `router` and `test-button` builds. Their source is kept
  under the `archive/firmware-c3-bl-router` and `archive/firmware-button-pairing`
  tags.

### 2026-09-24

- `ndw/heltec/wifi-lora-32-v3/lora/probe` 0.1.0 to 0.5.1: first a LoRaWAN probe,
  then the meter fleet (0.2.0), with gas meters (0.3.0), stretches of high
  consumption (0.4.0) and a channel command that keeps the fleet to one channel
  (0.5.1).
- `ndw/heltec/wifi-lora-32-v3/lora/gateway` 0.1.0 to 0.1.3: a single-channel
  LoRa Basics Station gateway, named NDW LoRaWAN Gateway from 0.1.1.

### 2026-09-16

- `ndw/espressif/esp32/c3/bl/router` 0.2.0.

### 2026-09-14

- First publication, for the ESP32-C3: `ndw/espressif/esp32/c3/bl/router` 0.1.0
  and `ndw/espressif/esp32/c3/bl/test-button` 0.1.0.

[Unreleased]: https://github.com/Neural-Dataworks/ndw-iot-firmware/commits/dev
