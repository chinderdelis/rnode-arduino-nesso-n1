# Upstream patch series: Arduino Nesso N1

Curated patch series for the Arduino Nesso N1 port, kept here as a reference
for upstreaming. The upstream repository
[`markqvist/RNode_Firmware`](https://github.com/markqvist/RNode_Firmware) is a
public read-only mirror (see its `MIRROR.md`), so a pull request cannot be
opened there. This directory preserves the minimal, buildable series.

- Base: `56775c5`
- Patches: `0001` to `0009`, apply in order. `0001`-`0006` add the port;
  `0007`-`0009` fix problems found later by source review
- Source branch: `chinderdelis/RNode_Firmware` `nesso-n1-pr` (head `62c24f1`)
- Author email addresses were removed from the patch headers.

## Scope

Included:

- board definitions and pin map for ESP32-C6 + SX1262;
- PI4IOE5V6408 GPIO expander and BQ27220 battery driver;
- NimBLE BLE serial support (ESP32-C6 core uses NimBLE);
- ST7789 display, input and power integration;
- SX1262 radio support;
- firmware integration;
- fixes: LoRa packets are read from the main loop instead of the radio interrupt
  (`0007`), expander registers are tracked locally so an I2C error cannot switch
  on unrelated outputs (`0008`), battery charging state (`0009`).

Excluded (downstream-only):

- PlatformIO board definition and environment;
- Makefile and release targets;
- `variants/` and `boards/` files;
- `.gitignore`;
- licensing notices.

## Build status

- Application build verified with Arduino CLI and ESP32 core `3.3.11`, FQBN
  `esp32:esp32:arduino_nesso_n1:PartitionScheme=no_ota,UploadSpeed=460800`,
  extra flags `-DBOARD_MODEL=0x43 -DMODEM=0x03`. Application image: 843648
  bytes with all nine patches.
- The legacy Bluedroid code path for other ESP32 boards was not compile-tested
  here (only core `3.3.11` is installed, which uses NimBLE for all targets).
  This does not affect the Nesso N1 itself, whose NimBLE BLE path was
  hardware-tested. The NimBLE changes are gated by `CONFIG_NIMBLE_ENABLED`.
- Hardware tests of the port before `0007`-`0009`: boot, USB KISS, provisioning,
  display, battery, BLE pairing and bidirectional KISS (`DETECT` and battery),
  Reticulum over USB and BLE. LoRa end-to-end was not tested (no peer).
- Hardware test with the fixes, using a PlatformIO build of the downstream
  sources that carry the same changes: boot, provisioning, USB KISS, BLE
  advertising and five low-power transmissions without modem errors. No packet
  was received and the battery was at 100%, so `0007` and `0009` are not yet
  confirmed on hardware.

## Apply

```bash
git switch -c nesso-n1-pr 56775c5
git apply --index /path/to/upstream/nesso-n1-pr/*.patch
git commit -m "Add Arduino Nesso N1 support"
```

`git am` rejects these files because the author email was removed from the
headers. To keep the separate commits, use the source branch listed above.

## Italiano

Serie di patch minima per il port Nesso N1, conservata come riferimento per
l'upstream. Il repository upstream è un mirror pubblico in sola lettura, quindi
non è possibile aprire una PR. Le patch `0001`-`0009` si applicano in ordine su
`56775c5` con `git apply` (non `git am`, perché le intestazioni sono senza
email). Le `0007`-`0009` sono correzioni; ricezione e stato di carica non sono
ancora confermati su hardware. Sono esclusi gli strumenti downstream (PlatformIO, Makefile,
varianti, licensing).
