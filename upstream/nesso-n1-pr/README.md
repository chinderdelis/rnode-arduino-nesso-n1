# Upstream patch series: Arduino Nesso N1

Curated patch series for the Arduino Nesso N1 port, kept here as a reference
for upstreaming. The upstream repository
[`markqvist/RNode_Firmware`](https://github.com/markqvist/RNode_Firmware) is a
public read-only mirror (see its `MIRROR.md`), so a pull request cannot be
opened there. This directory preserves the minimal, buildable series.

- Base: `56775c5`
- Patches: `0001` to `0006`, apply in order
- Source branch: `chinderdelis/RNode_Firmware` `nesso-n1-pr` (head `2c1c90a`)
- Author email addresses were removed from the patch headers.

## Scope

Included:

- board definitions and pin map for ESP32-C6 + SX1262;
- PI4IOE5V6408 GPIO expander and BQ27220 battery driver;
- NimBLE BLE serial support (ESP32-C6 core uses NimBLE);
- ST7789 display, input and power integration;
- SX1262 radio support;
- firmware integration.

Excluded (downstream-only):

- PlatformIO board definition and environment;
- Makefile and release targets;
- `variants/` and `boards/` files;
- `.gitignore`;
- licensing notices.

## Build status

- Application build verified with Arduino CLI and ESP32 core `3.3.11`, FQBN
  `esp32:esp32:arduino_nesso_n1:PartitionScheme=no_ota,UploadSpeed=460800`,
  extra flags `-DBOARD_MODEL=0x43 -DMODEM=0x03`. Application image: 843408
  bytes.
- The legacy Bluedroid code path for other ESP32 boards was not compile-tested
  here (only core `3.3.11` is installed, which uses NimBLE for all targets).
  This does not affect the Nesso N1 itself, whose NimBLE BLE path was
  hardware-tested. The NimBLE changes are gated by `CONFIG_NIMBLE_ENABLED`.
- Hardware tests of the same firmware sources: boot, USB KISS, provisioning,
  display, battery, BLE pairing and bidirectional KISS (`DETECT` and battery),
  Reticulum over USB and BLE. LoRa end-to-end was not tested (no peer).

## Apply

```bash
git switch -c nesso-n1-pr 56775c5
git am /path/to/upstream/nesso-n1-pr/*.patch
```

## Italiano

Serie di patch minima per il port Nesso N1, conservata come riferimento per
l'upstream. Il repository upstream è un mirror pubblico in sola lettura, quindi
non è possibile aprire una PR. Le patch `0001`-`0006` si applicano in ordine su
`56775c5`. Sono esclusi gli strumenti downstream (PlatformIO, Makefile,
varianti, licensing).
