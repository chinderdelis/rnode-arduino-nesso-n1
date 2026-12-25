# RNode Firmware for Arduino Nesso N1

> [!NOTE]
> This is the main README for the Arduino Nesso N1 port. The original upstream
> RNode Firmware README is preserved in
> [`README_UPSTREAM.md`](./README_UPSTREAM.md).

> [!IMPORTANT]
> **This port has been built, flashed, provisioned and tested on a physical
> Arduino Nesso N1.** The firmware is not only a successful compile; it has
> been exercised on real hardware.
>
> The port is still **experimental**. "Tested on hardware" does not mean that
> every feature has been validated, and it does not mean that this is a
> production-ready release. The exact test coverage and the remaining gaps are
> listed in this document.

This is an unofficial port of the [RNode Firmware](https://github.com/markqvist/RNode_Firmware)
to the **Arduino Nesso N1** (ESP32-C6 + SX1262). It is based on the upstream
RNode Firmware by Mark Qvist and is distributed under the same
**GPL-3.0-or-later** license. All original copyrights remain with their
respective authors.

Upstream integration notes, including the firmware identity, flash layout and
test coverage, are collected in [`docs/UPSTREAM_NESSO.md`](docs/UPSTREAM_NESSO.md).

A browser-based updater is available at
[nesso-rnode-flasher.pages.dev](https://nesso-rnode-flasher.pages.dev). It is a
community fork of [liamcottle/rnode-flasher](https://github.com/liamcottle/rnode-flasher)
that writes only the RNode application partition at `0x10000`. It requires an
already-provisioned Nesso N1 running RNode; first-time installation from another
firmware still needs the factory image and provisioning step below. Source:
[chinderdelis/rnode-arduino-nesso-web-flasher](https://github.com/chinderdelis/rnode-arduino-nesso-web-flasher).

**Current status:** the board boots, provisions, renders the RNode UI and accepts
TX commands, but end-to-end LoRa communication is not yet demonstrated. Treat it
as an experimental port, not a working Reticulum modem.

---

## Hardware

| Item | Details |
|------|---------|
| Board | Arduino Nesso N1 |
| MCU | ESP32-C6 (RISC-V, Wi-Fi 6 / BLE 5) |
| Radio | Semtech SX1262 (LoRa) |
| Display | ST7789 240x135 IPS (SPI) |
| Power | BQ27220 fuel gauge + AW32001 charger |
| GPIO expansion | 2x PI4IOE5V6408 I2C expanders |
| Buttons | KEY1 / KEY2 on the GPIO expander |

## Current firmware

### Identity

| Field | Value | Meaning |
|-------|-------|---------|
| Release | `1.86.1` | Downstream release: RNode firmware `1.86` plus fixes to this port. |
| RNode firmware | `1.86` (`0x0156`, hexadecimal) | Firmware/protocol version reported by the firmware. It cannot report a third number, so `1.86` and `1.86.1` are told apart by firmware hash. |
| Compile-time board ID | `0x43` (`BOARD_MODEL`) | Selects the Nesso pin/peripheral map at build time. It is **not** the EEPROM product or model value. |
| EEPROM product ID | `0xEC` (`PRODUCT_NESSO_N1`) | Identifies the Nesso N1 product family in the provisioning info block. |
| EEPROM model ID | `0xEF` (`MODEL_EF`) | 868/915 MHz SX1262 variant; the 433 MHz variant is `0xF1`. |
| Provisioning tool | `tools/provision_nesso.py` | Required because upstream `rnodeconf` does not know these IDs. |
| `rnodeconf` patch | `tools/rnodeconf_nesso.patch` | Adds the Nesso product/model IDs and firmware-update path to `rnodeconf` 2.5.0; update requires `esptool` 4.6 or newer. |

### Resource usage and image sizes

| Metric | Value | Meaning |
|--------|-------|---------|
| RAM usage | `120616 / 327680` bytes (`36.8%`) | Static RAM reported by the PlatformIO build used for the `1.86.1` images. |
| Flash usage | `934170 / 1310720` bytes (`71.3%`) | Program storage reported by the PlatformIO build inside its OTA application partition (`0x140000` bytes). |
| Application image | `981840` bytes | Size of the published `firmware.bin`. It includes the ESP32 image/segment headers, alignment padding and the 32-byte appended digest. |
| Factory image | `1047376` bytes | Merged image: bootloader + partition table + OTA selector + application. |

The flash figure and the `.bin` file size are different measurements. Use the
percentage for partition headroom and the file size for storage or transfer.

The published images were built with PlatformIO and use the OTA layout
(two `0x140000`-byte app slots). The Arduino CLI build described below uses
`PartitionScheme=no_ota` (one `0x200000`-byte app slot); it reports
`114724 / 327680` bytes RAM (`35%`), `843538 / 2097152` bytes flash (`40%`) and
a `843648`-byte application image. It is a different build and is not byte-identical to the published images. Part of the size
difference is the HAL log level: the PlatformIO build keeps error-level HAL
log strings, while the Arduino CLI build compiles them out (see Build).

### Firmware hashes

| Hash | Value | What it covers |
|------|-------|----------------|
| Application file SHA-256 | `e71e95ae511aec561128013a0add22b7fddc8da02d522d252f8e280bb331677f` | The whole `firmware.bin`, including the final 32 bytes. This is what `SHA256SUMS` verifies. |
| Embedded firmware hash | `2d9f8e31d926a7ff96cf31e733e4e215f3d033ab16c1b7acfccb15da9938600d` | The application image **excluding** the final 32 bytes. Those last 32 bytes contain this digest and it is the value used as the RNode firmware-hash target. |

The two values differ by design: one hashes the file including the appended
digest, the other is that appended digest itself.

Prebuilt binaries, flashing instructions and checksums are in
[`firmware/nesso_n1/`](./firmware/nesso_n1/), and attached to the
[`nesso-n1-fw-1.86.1` release](https://github.com/chinderdelis/rnode-arduino-nesso-n1/releases/tag/nesso-n1-fw-1.86.1).
The previous [`nesso-n1-fw-1.86` release](https://github.com/chinderdelis/rnode-arduino-nesso-n1/releases/tag/nesso-n1-fw-1.86)
does not contain the fixes listed under "Changes in 1.86.1".

The older `nesso-n1-fw-1.56` tag is a legacy misnamed tag for the `1.86`
binaries; `0x0156` is hexadecimal for version 1.86.

## Verified on physical hardware

The following items were checked on a physical Nesso N1 running the `1.86`
images. The subset repeated with `1.86.1` is listed under "Changes in 1.86.1":

| Area | Result |
|------|--------|
| Boot | Firmware boots and enumerates over USB. |
| USB serial | RNode KISS/HDLC communication works for configuration and status commands. A 500-frame `DETECT` burst returned 500/500 responses (~4.5k responses/s). |
| Provisioning | EEPROM info block, configuration, lock byte and firmware hash are written and verified. |
| Firmware update | Patched `rnodeconf --update` downloaded, flashed and reconnected successfully; provisioning and firmware hash were preserved. Tested with the default latest release and with an explicit `--fw-url`. |
| Web flasher | Chrome 158 Web Serial update at `0x10000` verified with a distinct test image, then restored with the bundled `1.86` image. |
| Display | Full RNode UI is rendered correctly in landscape on the 240x135 panel. |
| Button | `KEY1` blanks and unblanks the display; `CMD_DISP_INT` also unblanks it. |
| Radio initialization | SX1262 starts successfully with the expected EU868 configuration. |
| TX command handling | A KISS transmit command was accepted and processed without a firmware error. This confirms command handling only, not RF output or reception. |
| BLE | Starts, stops and advertises as `RNode <ID>`. Passkey-Entry pairing with a MITM bond verified; NUS notifications and bidirectional KISS (`DETECT`, battery) verified over BLE. |
| Battery | The fuel gauge reports battery state `3`, charge `100%` while connected to USB. |
| Persistence | Radio configuration and provisioning survive reboots. |

The tested radio configuration was:

- Frequency: `869.525 MHz`
- Bandwidth: `125 kHz`
- Spreading factor: `8`
- Coding rate: `5`
- TX power: `14 dBm`

These are the defaults written by the provisioning helper. They are not a
requirement and can be changed through the normal RNode KISS commands.

## Not yet verified or not implemented

These items must not be assumed to work just because the board boots:

- **End-to-end LoRa link:** no second LoRa node was available. Neither actual
  over-the-air transmission nor reception has been confirmed by a receiver. The
  verified TX item above only proves that the command was accepted.
- **BLE reconnection and long-duration stability:** automatic reconnection and
  stability over long runs were not validated. Bursts using
  write-without-response lose frames; use write-with-response for reliable
  transport (measured 200/200, ~90-100 ms round-trip).
- **Display modes:** portrait orientation, recondition mode, automatic display
  blanking and the console/update screens were not validated.
- **On-device firmware update display:** the RNode display path shown during
  firmware updates was not validated. The host-side `rnodeconf --update` path
  is tested.
- **Wi-Fi / RNode Remote:** RNode's Wi-Fi Remote transport (TCP KISS on port
  `7633`, AP/STA mode) is disabled for this board (`HAS_WIFI=false`); it is not
  implemented or tested.
- **Deep sleep / power-off:** not implemented for this board.
- **KEY2, Grove and other expansion features:** not mapped or implemented.
- **Battery details:** voltage, charge current and charging behavior were not
  validated under different power conditions. The 100% reading was observed on
  USB.
- **ESP32-C6 temperature:** not exposed by this port.
- **Long-term stability:** a single interrupt-watchdog panic was observed once
  after a USB/RTS-triggered reset while the board was attached to USB. It did
  not reproduce in later boot, provisioning, display or command tests. A useful
  reproduction attempt would repeat USB/RTS resets and capture the serial log;
  behavior under battery-only power or other reset sources is unknown.

## Changes in 1.86.1

`1.86.1` contains fixes to this port on top of RNode firmware `1.86`. The `1.86`
images are affected by these problems, which were found by source review and not
reproduced on hardware:

- **Possible hang while receiving:** the radio interrupt accessed the SPI bus it
  shares with the display. A packet arriving during a display refresh could hang
  the device. A related path could access I2C with interrupts disabled.
- **Unintended outputs after an I2C error:** a failed read from a GPIO expander
  could be written back as `0xFF`, switching on unrelated outputs, including the
  power-off line.
- **Charging state:** on external power, a charging battery could be reported as
  fully charged.

The `1.86.1` image was tested on a physical Nesso N1: boot, provisioning, USB
KISS (389/389 `DETECT` replies in 60 s, no reboot), display buffer readout, BLE
advertising and two transmissions at 2 dBm without modem errors. No LoRa packet
was received and the battery was at 100%, so the receive and charging-state fixes
are **not yet confirmed** on hardware.

## Reticulum compatibility

Status: **interface bring-up verified**, no end-to-end peer traffic yet.

- Tested with Reticulum `1.5.7` using a separate temporary instance, so the user
  configuration and system `rnsd` were not modified.
- USB: `RNodeInterface` on the serial port at `869.525 MHz`, bandwidth
  `125 kHz`, spreading factor `8`, coding rate `5`, TX power `2 dBm`.
  `rnstatus` reported the interface `Up` at `3.12 kbps`, MTU `508`, noise floor
  about `-95 dBm` and battery `100%` (charged). On the first initialization RNS
  logged `Radio state mismatch` and reconnected automatically; the interface was
  then `Up`.
- BLE: `port = ble://<address-or-name>` with the `bleak` Python module. The BLE
  connection opened, the same radio parameters were validated, and the
  interface was `Up` at `3.12 kbps`, MTU `508`, noise floor about `-97 dBm`,
  battery `100%`.
- Not yet tested: end-to-end LoRa traffic with another RNode/Reticulum node (no
  peer available).
- Upstream `rnodeconf` does not know the Nesso N1 product/model IDs
  (`0xEC`/`0xEF`). Apply `tools/rnodeconf_nesso.patch` to add detection,
  configuration and the firmware-update path; the update path is
  hardware-tested.
- Manual configuration may be required; do not assume the device is detected as
  an official RNode.

If you test the integration, please open a
[hardware test report](https://github.com/chinderdelis/rnode-arduino-nesso-n1/issues/new?template=hardware_test_report.yml).

## Display implementation

The Nesso N1 display path is intentionally different from the small OLED boards:

- The standard 128x64 RNode UI is composed into a static `240x135` RGB565 frame
  buffer.
- Landscape: the 128x64 logical UI is upscaled 1.875x with nearest-neighbor
  sampling to `240x120`, then centered. The remaining 15 rows are split 7 px
  above and 8 px below.
- Portrait: the 64x128 logical UI is upscaled 1.875x to `120x240`, centered with
  7 px on the left and 8 px on the right. The code exists but has not been
  visually tested.
- No bilinear filtering is applied; each output pixel takes the nearest source
  pixel and the background stays black.
- The panel is updated with one full-frame `drawRGBBitmap()` call per refresh,
  which avoids partial-region tearing and flicker.
- The LCD reset and backlight are controlled through the I2C GPIO expander.

## Build

Two build paths are supported. The Arduino CLI path is the one verified with
the ESP32 core version currently used for testing; the PlatformIO path is the
one that produced the published images. They use different partition
layouts, so do not expect byte-identical output.

### Arduino CLI (verified build)

The Arduino CLI build uses ESP32 core `3.3.11`, which ships the built-in
`esp32:esp32:arduino_nesso_n1` board definition. The `make` targets below exist
only in the source fork, on branch `nesso-n1`; the `Makefile` in this repository
does not contain them. Clone the fork and build from its root:

```bash
git clone -b nesso-n1 https://github.com/chinderdelis/RNode_Firmware.git
cd RNode_Firmware
make prep-esp32-nesso
make firmware-nesso_n1
make upload-nesso_n1
make release-nesso_n1
```

- `prep-esp32-nesso` installs the core and the required libraries.
- `firmware-nesso_n1` compiles with this FQBN:

  ```text
  esp32:esp32:arduino_nesso_n1:PartitionScheme=no_ota,UploadSpeed=460800
  ```

  and the extra flags `-DBOARD_MODEL=0x43 -DMODEM=0x03`.
- `upload-nesso_n1` flashes over `/dev/ttyACM0`; edit the port in `Makefile` if
  yours is different.
- `release-nesso_n1` copies the image and writes
  `Release/rnode_firmware_nesso_n1.zip`.

Build output is written to `build/esp32.esp32.arduino_nesso_n1/`:

| File | Purpose |
|------|---------|
| `RNode_Firmware.ino.bin` | application image, offset `0x10000` |
| `RNode_Firmware.ino.bootloader.bin` | ESP32-C6 bootloader, offset `0x0` |
| `RNode_Firmware.ino.partitions.bin` | partition table, offset `0x8000` |
| `boot_app0.bin` | OTA selector, offset `0xe000` |

This configuration uses `PartitionScheme=no_ota`, so the partition table has a
single `0x200000`-byte application slot instead of the OTA slots used by the
published images. Flash the same file names at the offsets above if you need to
write them manually.

### PlatformIO (published images)

The published firmware assets were produced with
[PlatformIO](https://platformio.org/). Run this path from the root of this
repository, which contains `platformio.ini`,
`boards/arduino_nesso_n1.json` and `variants/arduino_nesso_n1/`:

```bash
pio run -e nesso_n1
pio run -e nesso_n1 -t upload
```

Build output is written to `.pio/build/nesso_n1/`:

| File | Purpose |
|------|---------|
| `bootloader.bin` | ESP32-C6 bootloader, offset `0x0` |
| `partitions.bin` | partition table, offset `0x8000` |
| `boot_app0.bin` | OTA selector, offset `0xe000` |
| `firmware.bin` | application image, offset `0x10000` |
| `firmware.factory.bin` | complete merged image, offset `0x0` |

The PlatformIO configuration maps the local home directory to `/home/user` in
embedded debug strings (`-ffile-prefix-map` and `-fmacro-prefix-map`), so local
usernames and source paths are not included in those firmware images.

### Why the two builds differ

The two paths do not produce the same binary. The main differences are:

- **HAL log level.** The Arduino CLI build uses the core `DebugLevel=none` menu
  option, so it compiles with `-DCORE_DEBUG_LEVEL=0` and drops the ESP32 HAL log
  calls. The PlatformIO build does not set `CORE_DEBUG_LEVEL`, so the framework
  falls back to its `sdkconfig` default
  (`CONFIG_ARDUHAL_LOG_DEFAULT_LEVEL=1`, error level). The published image
  therefore keeps the HAL error-log strings and their formatting code, which
  contributes to its larger size.
- **Partition layout.** The Makefile uses `PartitionScheme=no_ota` (one
  `0x200000`-byte app slot). PlatformIO uses the board's Arduino `default` 4 MB
  layout (two `0x140000`-byte app slots), which is what the published images
  contain.
- **Library resolution.** `platformio.ini` pins Adafruit GFX to `1.13.0`,
  resolves `Crypto` and the Adafruit ST7735/ST7789 library from ranged
  dependencies and does not pin the
  `espressif32` platform version. The Arduino CLI path installs whatever
  versions are current at prep time. Neither path is fully reproducible on its
  own.

Both paths use ESP32 core `3.3.11`; the differences above are build
configuration. The bootloader also embeds the build date of the core package
used, so its bytes can differ between builds.

## Flash prebuilt binaries

The repository includes ready-to-flash images in
[`firmware/nesso_n1/`](./firmware/nesso_n1/).

### Web flasher (application update only)

> The web flasher does not update the stored firmware hash. After flashing a
> version different from the installed one, run `tools/provision_nesso.py` with
> the new `firmware.bin`, or the device reports an invalid firmware and the radio
> does not start.

Open [nesso-rnode-flasher.pages.dev](https://nesso-rnode-flasher.pages.dev) in
Chrome or Edge, select `Arduino Nesso N1`, leave the file input empty to use the
bundled image, click `Flash Now` and choose the serial port. The flasher
writes only `0x10000` and leaves the bootloader, partition table and
provisioning intact.

The flasher may bundle an older image than the latest release. To flash `1.86.1`
explicitly, select `rnode_firmware_nesso_n1.zip` from that release in the file
input.

This path is for a device that already runs RNode and is provisioned. To convert
a device from another firmware, use the full factory image below and then
provision it. The flasher is a community fork of
[liamcottle/rnode-flasher](https://github.com/liamcottle/rnode-flasher); source
is [chinderdelis/rnode-arduino-nesso-web-flasher](https://github.com/chinderdelis/rnode-arduino-nesso-web-flasher).

### Recommended: full factory image

This writes the bootloader, partition table, OTA selector and application:

```bash
esptool --chip esp32c6 -p /dev/ttyACM0 -b 460800 \
  write_flash 0x0 firmware/nesso_n1/firmware.factory.bin
```

Replace `/dev/ttyACM0` with the correct port.

### Application update only

This preserves the bootloader and partition table and writes only the
application:

```bash
esptool --chip esp32c6 -p /dev/ttyACM0 -b 460800 \
  write_flash 0x10000 firmware/nesso_n1/firmware.bin
```

### Manual component flashing

```bash
esptool --chip esp32c6 -p /dev/ttyACM0 -b 460800 write_flash \
  0x0     firmware/nesso_n1/bootloader.bin \
  0x8000  firmware/nesso_n1/partitions.bin \
  0xe000  firmware/nesso_n1/boot_app0.bin \
  0x10000 firmware/nesso_n1/firmware.bin
```

### Provisioning persistence

Provisioning, saved radio configuration and the firmware-hash target are stored
in the NVS partition, not in the application image.

- **Factory image at `0x0`:** the merged image writes `0xFF` filler over the NVS
  and OTA-metadata regions, so provisioning is erased. Re-run the provisioning
  helper afterwards.
- **Application-only image at `0x10000`:** leaves NVS intact, so an existing
  provisioning survives. If the application hash changed, re-run the helper to
  update the firmware-hash target.
- **Full-flash backup/restore:** restores the complete NVS state, including
  provisioning.

### rnodeconf update

Apply the patch from the RNS package root, then update the device:

```bash
patch -p1 < /path/to/rnode-arduino-nesso-n1/tools/rnodeconf_nesso.patch
rnodeconf /dev/ttyACM0 --update
```

The patch makes `rnodeconf` use the downstream `release.json` and
`rnode_firmware_nesso_n1.zip` assets. It requires `esptool` 4.6 or newer in
`PATH` because the ESP32-C6 needs the `esp32c6` target. To use an explicit
release base URL:

```bash
rnodeconf /dev/ttyACM0 --update \
  --fw-url https://github.com/chinderdelis/rnode-arduino-nesso-n1/releases/
```

With the `1.86` release, this update path was tested on a physical Nesso N1 with `rnodeconf` 2.5.0 and
`esptool` 4.7.0, both with the default latest release and with the explicit
`--fw-url` above. The update preserved provisioning and the firmware-hash
target. It has not been repeated with `1.86.1`. `--fw-version 1.86.1` is rejected
because `rnodeconf` only accepts a decimal number there; omit it to get the latest
release. Because the device reports `1.86`, `--update` never considers it up to
date with `1.86.1` and reflashes each time. The device is unsigned, so `rnodeconf` still prints its
“Device signature validation failed” warning; that is expected for a local
build without a signing key.

### Provision after flashing

Upstream `rnodeconf` does not know the Nesso N1. Use the included helper, or
apply the patch above before provisioning:

```bash
python3 tools/provision_nesso.py \
  --port /dev/ttyACM0 \
  --firmware firmware/nesso_n1/firmware.bin \
  --yes
```

The helper writes the Nesso info block, the default radio configuration, the
EEPROM lock byte, and the expected firmware SHA-256 ("target"). On boot the
firmware hashes the running application image and compares it with this target; a
mismatch makes the firmware report an invalid image. Re-run the helper whenever
the application image changes. On an already-provisioned Nesso the helper keeps
the existing info block and only updates the firmware-hash target; `--force`
erases the EEPROM and rewrites the info block and the default radio
configuration, so any customized settings are lost. Without `--yes` the helper
asks for confirmation before erasing or writing.

Check the result with:

```bash
python3 tools/provision_nesso.py --port /dev/ttyACM0 --dump
```

## Before flashing an original device

If the Nesso N1 still runs its factory firmware, make a complete flash backup
first:

```bash
python3 tools/nesso_flash_backup.py backup --out-dir ~/nesso_backup
```

Restore it with:

```bash
python3 tools/nesso_flash_backup.py restore ~/nesso_backup/nesso_backup_XXXX.bin --yes
```

The repository does **not** contain full-flash dumps, device-specific
credentials, Wi-Fi passwords, private keys or MAC-address data.

## Protocol notes

- KISS commands with no payload need at least one dummy byte in the frame to be
  dispatched by this firmware.
- `CMD_DISP_READ` returns 1024 bytes: the first 512 bytes of the display canvas
  followed by the first 512 bytes of the status canvas.
- `CMD_STAT_TX` currently returns `00000000`. Its counter is not a reliable
  transmit confirmation in this build.
- `CMD_DISP_INT` with `0xFF` unblanks the display and stores the intensity.
- `CMD_DISP_RCND` enables display reconditioning until the next reboot.

## Contributing

Issues, test reports and pull requests are welcome, especially from people who
can test the remaining items with a second LoRa node or a BLE host.

Before contributing, read [`CONTRIBUTING.md`](./CONTRIBUTING.md). Report security
problems privately as described in [`SECURITY.md`](./SECURITY.md). Project
participation follows [`CODE_OF_CONDUCT.md`](./CODE_OF_CONDUCT.md).

The upstream project remains the authoritative source for generic RNode behavior:

- Upstream firmware: <https://github.com/markqvist/RNode_Firmware>
- Upstream README: [`README_UPSTREAM.md`](./README_UPSTREAM.md)
- Reticulum: <https://reticulum.network>

## License

This project is licensed under the **GNU General Public License v3.0 or later**
(`GPL-3.0-or-later`), the same license family as the upstream RNode Firmware.
See [`LICENSE`](./LICENSE) for the full text.

Nesso N1 board support, build files and tools are Copyright (C) 2026
chinderdelis. Upstream RNode Firmware is Copyright (C) 2024 Mark Qvist /
unsigned.io; the SX126x and SX127x drivers are MIT-licensed. See
[`NOTICE`](./NOTICE) and [`THIRD_PARTY_NOTICES.md`](./THIRD_PARTY_NOTICES.md)
for attributions and third-party license texts.

## Credits

Nesso N1 port by [Antonino Albanese (chinderdelis)](https://github.com/chinderdelis), based on [RNode Firmware](https://github.com/markqvist/RNode_Firmware) by Mark Qvist.

## Italiano

Port sperimentale del firmware RNode per Arduino Nesso N1 (ESP32-C6 + SX1262),
basato su [RNode Firmware](https://github.com/markqvist/RNode_Firmware) di Mark
Qvist. Non è una release di produzione: usarlo con cautela.

Verificato su hardware fisico: avvio ed enumerazione USB, KISS/HDLC su USB,
provisioning, display in landscape, `KEY1`, inizializzazione SX1262 e comando
TX (senza prova RF), batteria, update con `rnodeconf` patchato, pairing BLE con
bond MITM, KISS bidirezionale su BLE (`DETECT` e batteria) e bring-up di
Reticulum 1.5.7 con `RNodeInterface` sia su USB sia su BLE (3.12 kbps).
**Non** verificati: collegamento LoRa end-to-end con un peer, riconnessione
automatica e stabilità BLE su tempi lunghi, sleep/power-off, `KEY2`, Grove e
display portrait.

Il README documenta due build non identiche: Arduino CLI (core 3.3.11,
`PartitionScheme=no_ota`, da compilare nel fork `chinderdelis/RNode_Firmware`,
branch `nesso-n1`) e PlatformIO (usata per le immagini pubblicate,
layout OTA). I binari pronti sono in `firmware/nesso_n1/`.

La release `1.86.1` aggiunge al firmware RNode `1.86` tre correzioni del port:
possibile blocco in ricezione, uscite attivate per errore dopo un errore I2C e
stato di carica errato. L'immagine è stata avviata su un Nesso N1 fisico; le
correzioni di ricezione e stato di carica non sono ancora confermate su hardware.
Il device continua a riportare la versione `1.86`.

Aggiornamento da browser: <https://nesso-rnode-flasher.pages.dev>, fork di
`liamcottle/rnode-flasher` con sorgente in
`chinderdelis/rnode-arduino-nesso-web-flasher`. Dopo l'aggiornamento va eseguito
`tools/provision_nesso.py` per aggiornare l'impronta del firmware. Scrive solo l'app a `0x10000`:
il device deve già eseguire RNode ed essere provisionato. Per la prima
installazione usare l'immagine factory e il provisioning descritti sopra.

Licenza `GPL-3.0-or-later`. Copyright del port: chinderdelis; firmware
originale: Mark Qvist / unsigned.io.
