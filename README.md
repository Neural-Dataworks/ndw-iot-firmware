# ndw-iot-firmware

Firmware images for NDW hardware, and the manifest the flasher reads to
decide what it can flash onto the board in front of you.

The flasher at [flash.meterfax.com](https://flash.meterfax.com/) fetches `manifest.json` from
this repo on every visit to its flash page, then downloads the binaries a
chosen build names. Both come from `raw.githubusercontent.com`.

## Get started

You do not need to compile anything. The flasher writes a ready-made image
from this repository to your board over USB, and then programs it.

1. **Pick a supported board.** An ESP32-C3 with 4MB of flash for the BLE
   builds, or a Heltec WiFi LoRa 32 V3 for the LoRa builds. The
   [Devices](#devices) section lists which board each image fits.
2. **Open [flash.meterfax.com](https://flash.meterfax.com/)** in Chrome, Edge
   or Opera on a desktop. The page needs nothing to install and no account.
   Connect the board over USB and flash the image you chose.
3. **Program it for MeterFax.** Nothing about a device is compiled into an
   image, so what ties a board to your setup (Wi-Fi, server, trust file and
   token for a gateway; keys for a meter fleet) is written over USB after
   flashing, from the same site.
4. **Try the simulation.** Flash the NDW LoRaWAN meter fleet onto a Heltec
   WiFi LoRa 32 V3, as the flasher describes, or the NDW BLE meter fleet onto
   an ESP32-C3 with an NDW BLE Gateway nearby. The fleet simulates water,
   electricity and gas meters, so you need no real meters or sensors. You do
   need a board to run it on.

## NDW BLE Gateway

The NDW BLE Gateway is a LoRaWAN gateway whose radio is Bluetooth LE. It
hears the frames that the NDW BLE meter fleet advertises, forwards them to
MeterFax over Wi-Fi as a LoRa Basics Station, and advertises the network's
downlinks back into the meters' receive windows. It is built for an ESP32-C3.
It listens for NDW's own frames (BLE 5 extended advertisements); it is not a
general scanner for other Bluetooth devices.

**What you need**

- Any ESP32-C3 board with 4MB of flash. The build uses no pins, so a
  SuperMini, a DevKitM or a XIAO class board fits.
- A USB cable and a desktop browser that can reach
  [flash.meterfax.com](https://flash.meterfax.com/) (Chrome, Edge or Opera).
- A Wi-Fi network the board can join, and the server, trust file and token
  for your MeterFax gateway.
- One or more [NDW BLE meter fleet](#ndw-ble-meter-fleet) boards nearby, to
  give it something to hear.

**Flash it**

1. Connect the board over USB and open [flash.meterfax.com](https://flash.meterfax.com/).
2. Choose **NDW BLE Gateway · ESP32-C3** and flash it.
3. Program its Wi-Fi, server, trust file and token over USB from the same
   site. The Program tab can list the Wi-Fi networks the board sees.

**After it joins**

The board connects to your Wi-Fi, asks the server where to connect, and
opens the Basics Station link. From then on it forwards each join request and
data frame it hears from a nearby NDW BLE meter fleet up to the server, and
advertises the downlinks it receives back to the meters. It reports every
frame as US915 channel 8, DR3, so the server's region must accept US915 channel 8, DR3.

## Devices

Four firmware images are published. Each is one image for every board of its
kind: keys, Wi-Fi settings and tokens are written after flashing, never
compiled in. The meters are simulated, so these images read no external
sensors.

| Image | Board | Radio | Role | Revision |
|---|---|---|---|---|
| NDW BLE meter fleet | ESP32-C3 (4MB flash) | Bluetooth LE | Simulated meters | 0.1.1 |
| NDW BLE Gateway | ESP32-C3 (4MB flash) | Bluetooth LE, Wi-Fi | Gateway | 0.1.1 |
| NDW LoRaWAN meter fleet | Heltec WiFi LoRa 32 V3 | LoRa (SX1262) | Simulated meters | 0.6.1 |
| NDW LoRaWAN Gateway | Heltec WiFi LoRa 32 V3 | LoRa (SX1262), Wi-Fi | Gateway | 0.2.1 |

The revision is the `revision` in each `build.json`, and is what the board
reports.

### NDW BLE meter fleet

Up to 200 simulated water, electricity and gas meters on one ESP32-C3. Each is
a LoRaWAN Class A device that joins by OTAA, and its frames go over Bluetooth
to an NDW BLE Gateway nearby. It is the LoRaWAN meter fleet with BLE as its
radio. Build: `builds/ndw/espressif/esp32/c3/bl/lorawan-fleet`.

Flash it from [flash.meterfax.com](https://flash.meterfax.com/), then program
the fleet's keys over USB from the same site.

### NDW BLE Gateway image

The gateway described [above](#ndw-ble-gateway). Build:
`builds/ndw/espressif/esp32/c3/bl/lorawan-gateway`.

### NDW LoRaWAN meter fleet

Up to 200 simulated LoRaWAN water, electricity and gas meters on one radio,
with household daily patterns and random stretches of high consumption. It
can be kept to one channel for an NDW LoRaWAN Gateway. It runs on the Heltec
WiFi LoRa 32 V3 only, because its pins are that board's: the SX1262 radio,
the OLED screen, and the battery reading. The flasher offers it to any
ESP32-S3, so check your board first. Build:
`builds/ndw/heltec/wifi-lora-32-v3/lora/probe`.

Flash it from [flash.meterfax.com](https://flash.meterfax.com/), then program
the fleet over USB from its Program tab. The flasher can export the simulated
meters as a CSV that imports into MeterFax.

### NDW LoRaWAN Gateway

A single-channel LoRaWAN gateway that connects to MeterFax over Wi-Fi as a
LoRa Basics Station. It listens on US915 channel 8 (903.9 MHz, SF7), the
channel the LoRaWAN meter fleet keeps to when set for it, and shows its link
state and frame counts on the board's OLED. Heltec WiFi LoRa 32 V3 only.
Build: `builds/ndw/heltec/wifi-lora-32-v3/lora/gateway`.

Flash it from [flash.meterfax.com](https://flash.meterfax.com/), then program
its Wi-Fi, server, trust file and token over USB.

### Protocols

| Image | Radio link | Between board and cloud |
|---|---|---|
| NDW BLE meter fleet | LoRaWAN 1.0.3 Class A, OTAA, with frames carried in BLE 5 extended advertisements (non-connectable, non-scannable) | Through an NDW BLE Gateway |
| NDW BLE Gateway | Hears and sends those BLE advertisements; reports each frame as US915 channel 8, DR3 | Wi-Fi, then a LoRa Basics Station link: a secure WebSocket carrying JSON messages, found through the server's `/router-info` |
| NDW LoRaWAN meter fleet | LoRaWAN 1.0.3 Class A, OTAA, US915 over LoRa | Through a LoRaWAN gateway; the NDW LoRaWAN Gateway hears one channel, so the fleet can be kept to it |
| NDW LoRaWAN Gateway | LoRa, US915 channel 8 (903.9 MHz, SF7), one channel | Wi-Fi, then the same LoRa Basics Station link |

There is no BLE pairing: the BLE builds never connect, bond or use GATT.
Meters and gateways simply advertise and scan, and the LoRaWAN encryption
and integrity check stay end to end between a meter and the network server,
so the gateway holds no meter keys. A board is programmed over USB with one
JSON command per line. The code uses no MQTT.

### Power

The chip-level figures below come from the vendors' datasheets. They are not
measured board consumption: real battery life depends on the board, its
regulator and the settings.

| Chip, on | Deep-sleep | TX | RX | Datasheet |
|---|---|---|---|---|
| ESP32-C3, the BLE builds | 5 µA (RTC timer and RTC memory) | Wi-Fi 335 mA peak (802.11b, 1 Mbps, @21 dBm) | Wi-Fi 84 mA (802.11b/g/n, HT20) | [ESP32-C3 Series Datasheet v2.5](https://www.espressif.com/sites/default/files/documentation/esp32-c3_datasheet_en.pdf), Tables 5-7 and 5-9 |
| ESP32-S3, the Heltec boards | 7 µA (RTC memory powered, RTC peripherals off) | Wi-Fi 340 mA peak (802.11b, 1 Mbps, @21 dBm) | Wi-Fi 88 mA (802.11b/g/n, HT20) | [ESP32-S3 Series Datasheet v2.2](https://www.espressif.com/sites/default/files/documentation/esp32-s3_datasheet_en.pdf), Tables 5-7 and 5-10 |
| SX1262 LoRa radio, on the Heltec boards | 600 nA (sleep, configuration retained) | 45 mA at +14 dBm | 4.6 mA (LoRa 125 kHz, DC-DC) | [SX1261/2 Data Sheet Rev. 1.1](https://datasheet.chipsmall.com/SX1262IMLTRT/249951.pdf) (a distributor's copy), Tables 3-5 and 3-6 |

What the firmware does with those states:

| Image | Reporting | Sleep calls | Transmit setting | Stays on |
|---|---|---|---|---|
| NDW BLE meter fleet | Each simulated meter reports every 900 s by default, from 60 to 86400 s | None in the firmware | BLE `ESP_PWR_LVL_P9`; advertises each uplink for 300 ms at a 20 ms interval | BLE scanning during receive windows only |
| NDW BLE Gateway | Forwards what it hears | None in the firmware | BLE `ESP_PWR_LVL_P9` | Wi-Fi station and a BLE scan of 60 ms in every 80 ms |
| NDW LoRaWAN meter fleet | Same schedule as the BLE fleet | None in the firmware | LoRa +14 dBm, a bench setting | The OLED, redrawn every second |
| NDW LoRaWAN Gateway | Forwards what it hears | None in the firmware | LoRa +14 dBm, a bench setting | Wi-Fi station, the LoRa receiver listening, and the OLED |

Because no image deep-sleeps or light-sleeps between reports, the
deep-sleep figures above are what the chips can do, not what these images do
today. The ESP32-C3
datasheet gives no Bluetooth LE current, so none is listed.

## Build on it

The source is in `src/`, and `pio run` in a board's folder under
`src/boards/` builds it. See [CONTRIBUTING.md](CONTRIBUTING.md) to contribute.

## Why this repository is public

Because a browser has to be able to read it.

GitHub release assets and Actions artifacts both look like the natural home
for build output, and neither works here: their download responses carry no
`Access-Control-Allow-Origin` header, so a `fetch()` from `https://flash.meterfax.com` is
blocked before it starts. `raw.githubusercontent.com` returns `*`, which is
what makes this arrangement work at all.

Nothing is lost by it. Firmware ships on hardware that anyone holding a board
can read back over the same USB cable used to write it, so a private
repository would be protecting something already public. No key, credential
or account data belongs in an image here.

## Layout

```
builds/ndw/<vendor>/<family>/<variant>/<radio>/<role>/
    build.json          what it is, and which chips it fits
    bootloader.bin      \
    partition-table.bin  }  committed by the firmware build
    app.bin             /
```

So `builds/ndw/espressif/esp32/c3/bl/lorawan-gateway/` is the NDW BLE Gateway
for the ESP32-C3. That path is also the build's `kind`, which is what the
manifest publishes and the flasher fetches against — the two cannot drift,
because `scripts/build-manifest.py` refuses a `build.json` whose `kind`
disagrees with where it sits.

## Three layers

The source is split by what changes independently:

```
src/
  core/        what a device is, on any hardware and any radio — platform-free C++
  hal/         what it runs on: the hardware layer, ESP32 for now
  radio/       how it talks: LoRa or Bluetooth
  boards/      the builds: a board picks one hardware layer and one radio
  host-tests/  the core on the host
```

| Layer | Library | |
|---|---|---|
| core | `ndw-lorawan` | LoRaWAN 1.0.3 Class A without a radio: join, session keys, data frames both ways, MAC commands |
| core | `ndw-meters` | How the simulated meters behave, and their payloads on ports 10, 11 and 12 |
| core | `ndw-fleet` | A fleet of up to 200 simulated meters on one board, OTAA and Class A, and the `#NDW` protocol that programs it |
| core | `ndw-station` | A LoRa Basics Station gateway: the server link, settings, and the `#NDW` protocol that programs it |
| core | `ndw-hal`, `ndw-radio` | The interfaces the core is written against: clock, RNG, store, console, board, network; an end device's radio and a gateway's |
| hal | `ndw-hal-esp32`, `ndw-hal-esp32-net` | Those interfaces on an ESP32 over Arduino-ESP32; the network half only for gateways |
| radio | `ndw-radio-lora` | US915 through an SX1262: an end device's Class A windows to the microsecond, and a single-channel gateway |
| radio | `ndw-radio-ble` | LoRaWAN frames in BLE 5 extended advertisements, both ways, over NimBLE |

The LoRaWAN stack is the same above both radios, so a meter behaves the same
over LoRa and over Bluetooth: it joins, reports, asks the time, checks its
link and answers MAC commands. Another MCU is a new `hal/` directory; another
radio a new `radio/` one; neither touches the core.

The builds, each a PlatformIO project finding the layers through its
`lib_extra_dirs`:

| | |
|---|---|
| `src/boards/heltec-wifi-lora-32-v3/lora-fleet` | NDW LoRaWAN meter fleet: `ndw-fleet` on the Heltec's SX1262, with its screen and battery |
| `src/boards/heltec-wifi-lora-32-v3/lora-gateway` | NDW LoRaWAN Gateway: `ndw-station` on the Heltec's SX1262, one channel |
| `src/boards/esp32-c3/ble-fleet` | NDW BLE meter fleet: `ndw-fleet` over Bluetooth, any 4MB ESP32-C3 |
| `src/boards/esp32-c3/ble-gateway` | NDW BLE Gateway: `ndw-station` over Bluetooth, any 4MB ESP32-C3 |

`pio test` in `src/host-tests` runs the core on the host: the LoRaWAN stack
against frames made by `lora-packet`, an independent implementation, and the
fleet and gateway engines against a fake radio, network and hardware. CI runs
it before any board is built.

The C3 builds need Espressif's RISC-V toolchain, which PlatformIO ships for macOS as an Intel binary only; see `AGENTS.md`.

Nothing about a device is compiled into any image here. Firmware that needs
keys takes them over USB after it is flashed.

## Behavior

What the firmware, the boards and the manifest do is specified in `openspec/specs/` (`firmware-publishing` for the manifest, the one-chip-per-build rule and CI; `lorawan-stack`, `meter-simulation`, `meter-fleet`, `lorawan-gateway`, `ble-transport` for the firmware). Wanted but unbuilt work is in `openspec/changes/`. Working rules are in `AGENTS.md`.

`manifest.json` is generated: run `python3 scripts/build-manifest.py`; a hand edit is overwritten by the next push.

## Branches, releases and versioning

- **`main` is production.** CI publishes the binaries and `manifest.json` to
  `main`, and the flasher reads them from there. The repository's default
  branch is `main`, so a clone or a visit shows what is released.
- **`dev` is the integration branch.** Changes land there through pull requests
  and are built as release candidates (`x.y.z-rc.<n>+sha`) that are attached to
  the CI run and never committed. `dev` is merged into `main` to release.
- **Versioning.** Each image has its own [Semantic Versioning](https://semver.org/)
  revision, the `revision` in its `build.json`, which is what the manifest
  publishes and the board reports. Bump it whenever an image changes: a released
  revision must not change.
- **Releases.** When CI publishes a revision from `main` and finds no tag for it, it creates an
  annotated git tag `<kind>/v<revision>`, for example
  `ndw/heltec/wifi-lora-32-v3/lora/probe/v0.6.1`, and a
  [GitHub Release](https://github.com/Neural-Dataworks/ndw-iot-firmware/releases)
  that lists the SHA-256 of each part. The [changelog](CHANGELOG.md) lists what
  changed.
- **Consuming a release.** Flash from [flash.meterfax.com](https://flash.meterfax.com/),
  which reads the manifest. To use an image yourself, take the parts a
  tag's `manifest.json` entry names at that tag, check them against the SHA-256
  values, and write them at the listed addresses. Release assets are not used,
  for the reason in "Why this repository is public".
- **Support.** The project is maintained on a best-effort basis, and only the
  latest revision of each image is supported. Report bugs in an
  [issue](https://github.com/Neural-Dataworks/ndw-iot-firmware/issues);
  see [SECURITY.md](SECURITY.md) for vulnerabilities and
  [CONTRIBUTING.md](CONTRIBUTING.md) to contribute.

## Third-party software and trademarks

The firmware is built with PlatformIO on the Arduino core for the ESP32, and
uses these libraries, each under its own license:

| Component | License | Used for |
|---|---|---|
| [PlatformIO Core](https://github.com/platformio/platformio-core) and [platform-espressif32](https://github.com/platformio/platform-espressif32) | Apache-2.0 | the build toolchain, pinned in `requirements.txt` and `platformio.ini` |
| [Arduino core for the ESP32](https://github.com/espressif/arduino-esp32) | LGPL-2.1 | the framework every board builds on |
| [ESP-IDF](https://github.com/espressif/esp-idf) | Apache-2.0 | the SDK underneath the Arduino core (timers, NVS, FreeRTOS headers) |
| [RadioLib](https://github.com/jgromes/RadioLib) | MIT | the SX1262 radio driver and its cryptography helpers |
| [ArduinoJson](https://github.com/bblanchon/ArduinoJson) | MIT | JSON handling |
| [NimBLE-Arduino](https://github.com/h2zero/NimBLE-Arduino) | Apache-2.0 | Bluetooth LE |
| [arduinoWebSockets](https://github.com/Links2004/arduinoWebSockets) | LGPL-2.1 | the gateway's server link |
| [ESP8266 and ESP32 OLED driver for SSD1306 displays](https://github.com/ThingPulse/esp8266-oled-ssd1306) | MIT | the Heltec board's screen |

*ESP32* and *Espressif* are trademarks of Espressif Systems. *Heltec* and
*WiFi LoRa 32* name hardware by Heltec Automation. *LoRa* is a trademark of
Semtech Corporation, and *LoRaWAN* of the LoRa Alliance. *Bluetooth* is a
trademark of Bluetooth SIG, Inc. *PlatformIO* is a trademark of its
respective owner. This project is not affiliated with, endorsed by, or
sponsored by any of them.

---

<sub>Crafted with care by [ndw.ai](https://ndw.ai/)</sub>
