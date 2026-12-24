# Arduino Nesso N1 port: upstream integration notes

This document collects the information needed to evaluate upstream support for
the Arduino Nesso N1 port of the RNode Firmware. It is written for upstream
maintainers and for anyone reviewing the board support, the `rnodeconf`
changes or the web-flasher integration.

The port is **experimental**. It has been built, flashed, provisioned and
partially tested on physical hardware, but end-to-end LoRa transmission has
**not** been verified yet. See "Test status" below for the exact coverage.

## Source repositories

| Role | Repository |
|------|------------|
| Canonical downstream (docs, binaries, releases, tools) | `chinderdelis/rnode-arduino-nesso-n1` |
| Source fork with the port patches | `chinderdelis/RNode_Firmware`, branch `nesso-n1` |
| Upstream reference | `markqvist/RNode_Firmware` |
| `rnodeconf` (Reticulum) | `markqvist/Reticulum` |

The upstream `markqvist/RNode_Firmware` repository is a read-only public mirror
(see its `MIRROR.md`), so changes cannot be proposed there with a pull request.

## Hardware

| Item | Details |
|------|---------|
| Board | Arduino Nesso N1 |
| MCU | ESP32-C6 (RISC-V, Wi-Fi 6 / BLE 5) |
| Radio | Semtech SX1262 over SPI |
| Display | ST7789 240x135 IPS |
| Power | BQ27220 fuel gauge, AW32001 charger |
| GPIO expansion | 2x PI4IOE5V6408 I2C expanders |
| Buttons | KEY1 / KEY2 on the GPIO expander |
| Flash | 16 MB |

## Firmware identity

| Field | Value | Meaning |
|-------|-------|---------|
| RNode firmware version | `1.86` (`0x0156`) | Protocol/firmware version reported by the firmware, also by the downstream release `1.86.1`. |
| Compile-time board ID | `0x43` (`BOARD_MODEL`) | Selects the Nesso pin/peripheral map. Not the EEPROM product/model. |
| EEPROM product ID | `0xEC` (`PRODUCT_NESSO_N1`) | Identifies the Nesso N1 product family. |
| EEPROM model ID | `0xEF` | 868/915 MHz SX1262 variant. |
| EEPROM model ID | `0xF1` | 433 MHz variant. |

Upstream `rnodeconf` does not know these IDs. The downstream patch
`tools/rnodeconf_nesso.patch` adds them for `rnodeconf` 2.5.0, together with
the firmware download and ESP32-C6 flashing path.

## Flash layout

The published images use the PlatformIO/Arduino OTA layout (two application
slots). Verified write offsets:

| Offset | File | Notes |
|--------|------|-------|
| `0x0` | `bootloader.bin` | ESP32-C6 bootloader |
| `0x8000` | `partitions.bin` | Partition table |
| `0xe000` | `boot_app0.bin` | OTA selector |
| `0x10000` | `firmware.bin` | Application image |
| `0x0` | `firmware.factory.bin` | Complete merged factory image |

Tool parameters: chip `esp32c6`, flash size `16MB`, flash mode `qio`.

The Arduino CLI build uses `PartitionScheme=no_ota` (one `0x200000`-byte
application slot) and produces a different, non-byte-identical image. The
published assets were produced by the PlatformIO build.

## Published assets

Release `nesso-n1-fw-1.86.1` on `chinderdelis/rnode-arduino-nesso-n1`:

- `firmware.bin` (981840 bytes, SHA-256 `e71e95ae511aec561128013a0add22b7fddc8da02d522d252f8e280bb331677f`)
- `firmware.factory.bin` (1047376 bytes)
- `bootloader.bin`
- `partitions.bin`
- `boot_app0.bin`
- `rnode_firmware_nesso_n1.zip` (SHA-256 `07eb8640352b3b921bdb0525f3cae9ebbdcdb3ff72c53207588e8b965e82f959`)
- `release.json`, `SHA256SUMS`, `README.md`, `LICENSE`, `NOTICE`, `THIRD_PARTY_NOTICES.md`
- `rnodeconf_nesso.patch`

The same images are committed under `firmware/nesso_n1/` in the downstream
repository.

## Build

Two build paths exist:

- **Arduino CLI** (verified with ESP32 core `3.3.11`; the targets exist only in
  the source fork, branch `nesso-n1`):
  `make prep-esp32-nesso`, `make firmware-nesso_n1`, `make upload-nesso_n1`,
  `make release-nesso_n1`. FQBN:
  `esp32:esp32:arduino_nesso_n1:PartitionScheme=no_ota,UploadSpeed=460800`.
- **PlatformIO** (used for the published images):
  `pio run -e nesso_n1` with `platform = espressif32`.

The two builds differ in HAL log level and partition layout, so they are not
byte-identical. The PlatformIO configuration does not pin the platform or the
library versions, so the published images are not guaranteed to be
byte-reproducible from the current source tree.

## Test status

Verified on physical hardware:

- boot and USB enumeration;
- KISS/HDLC over USB for configuration and status;
- display rendering in landscape;
- `KEY1` blank/unblank;
- SX1262 initialization and TX command handling (no RF measurement);
- BLE start/stop/advertising, MITM pairing with the PIN read from the
  framebuffer, and KISS transport over BLE in both directions;
- battery reading through the fuel gauge;
- configuration and provisioning persistence across reboot;
- firmware flash, provisioning, and `rnodeconf --update` (patched) on hardware;
- Reticulum `RNodeInterface` bring-up over USB and BLE (no peer, so no
  end-to-end traffic).

Not verified or not implemented:

- end-to-end LoRa TX/RX against a compatible peer or SDR;
- GNSS (not present on the board);
- Grove expansion;
- deep sleep and power-off (`HAS_SLEEP=false`);
- button console (`HAS_CONSOLE=false`);
- PMU temperature reporting on ESP32-C6 (`pmu_temp_sensor_ready=false`);
- long-term BLE reconnection/stability;
- signed firmware / verifiable device signature (the local build is unsigned,
  so `Device signature validation failed` is expected);
- Bluedroid build path with ESP32 core `2.0.17` (only core `3.3.11`/NimBLE was
  built).

## Web flasher integration notes

The web flasher linked from the upstream RNode README is
`liamcottle/rnode-flasher`, not part of the firmware repository. Adding the
Nesso needs:

- a product/model entry with the IDs above;
- a flash configuration for ESP32-C6 at `16MB`/`qio`;
- an ESP32-C6-capable `esptool-js` version;
- a per-product firmware source, because the Nesso release is not published in
  the upstream RNode releases.

Direct browser downloads of GitHub release assets are subject to CORS
restrictions: the final `release-assets.githubusercontent.com` response does
not grant `Access-Control-Allow-Origin`. Serving a pinned, hash-verified copy
same-origin (or proxying it from the deployment) avoids the problem.

## Licensing

The port is distributed under `GPL-3.0-or-later`, matching upstream. The
downstream port copyright holder is `chinderdelis`; all upstream copyrights
remain with their respective authors. See `LICENSE`, `NOTICE` and
`THIRD_PARTY_NOTICES.md` in the downstream repository.
