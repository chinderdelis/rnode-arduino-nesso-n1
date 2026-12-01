# Nesso N1 prebuilt firmware

**Hardware-tested on a physical Arduino Nesso N1.** This is an experimental
port, not a production release. See the main
[`README.md`](../../README.md) for validated features and
remaining limitations.

## Contents

| File | Flash offset | Size | Purpose |
|------|--------------|------|---------|
| `firmware.factory.bin` | `0x0` | 1043664 | Complete factory image |
| `firmware.bin` | `0x10000` | 978128 | Application image |
| `bootloader.bin` | `0x0` | 20720 | ESP32-C6 bootloader |
| `partitions.bin` | `0x8000` | 3072 | Partition table |
| `boot_app0.bin` | `0xe000` | 8192 | OTA selector |
| `rnode_firmware_nesso_n1.zip` | — | 587847 | Package used by `rnodeconf --update` |
| `release.json` | — | — | Version and hash metadata for `rnodeconf` |
| `SHA256SUMS` | — | — | SHA-256 checksums |

## Version

- RNode firmware: `1.86` (`0x0156`, hexadecimal)
- Compile-time board ID: `0x43` (selects the Nesso pin/peripheral map; not the EEPROM value)
- EEPROM product/model: `0xEC` / `0xEF` (868/915 MHz); `0xF1` is the 433 MHz model
- App image SHA-256: `d952dc9a19f38227f9ea64acaf822d9c9b1960c0835f949a25ec4bd99c420589`
- Embedded firmware hash: `127d0a5026b57f2913bbec5a975646f5036788058a04244e17a152c89aa13dfb`

The app image SHA-256 covers the whole `firmware.bin`, including its final
32 bytes. The embedded firmware hash is the SHA-256 of the image **excluding**
those final 32 bytes; that is the value stored as the RNode firmware-hash
target during provisioning.

After flashing the factory image, NVS (provisioning) is erased, so provision the
device again. Flashing only `firmware.bin` at `0x10000` preserves an existing
provisioning.

## Flash

Full factory image:

```bash
esptool --chip esp32c6 -p /dev/ttyACM0 -b 460800 \
  write_flash 0x0 firmware/nesso_n1/firmware.factory.bin
```

Application update only:

```bash
esptool --chip esp32c6 -p /dev/ttyACM0 -b 460800 \
  write_flash 0x10000 firmware/nesso_n1/firmware.bin
```

Then provision the device:

```bash
python3 tools/provision_nesso.py \
  --port /dev/ttyACM0 \
  --firmware firmware/nesso_n1/firmware.bin \
  --yes
```

## rnodeconf update

Apply `tools/rnodeconf_nesso.patch` from the RNS package root, then run:

```bash
rnodeconf /dev/ttyACM0 --update
```

This requires `esptool` 4.6 or newer in `PATH`. The update path uses
`release.json` and `rnode_firmware_nesso_n1.zip`. It was tested on a physical
Nesso N1 with `rnodeconf` 2.5.0 and `esptool` 4.7.0, both with the default latest
release and with an explicit `--fw-url`; provisioning and the firmware-hash
target were preserved. The unsigned local build still triggers the expected
“Device signature validation failed” warning.

Verify the result:

```bash
python3 tools/provision_nesso.py --port /dev/ttyACM0 --dump
```

## Verify checksums

From the repository root:

```bash
cd firmware/nesso_n1
sha256sum -c SHA256SUMS
```

## License

The firmware is distributed under `GPL-3.0-or-later`. See
[`../../LICENSE`](../../LICENSE), [`../../NOTICE`](../../NOTICE) and
[`../../THIRD_PARTY_NOTICES.md`](../../THIRD_PARTY_NOTICES.md).
