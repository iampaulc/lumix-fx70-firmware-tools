# Panasonic Lumix DMC-FX70 - Reverse Engineering & Modding Blueprint

- **Firmware**: `FX70_V11.bin` (v1.10, 10831360 bytes)
- **MD5**: `73fb03d8a60fce069bbf20805ec97f2f` (verified)
- **SHA-256**: `03ee31c4f8c66a397bbc19cbffb6ea78a6a04cdcd42aeae2ad0840ff9137035c`
- **SDRAM VMA**: `0x77880000`
- **Ghidra 12.2 C**: **13,230 functions** (99.82% clean, 567,491 lines, 13.72 MB)

## Partitions (15)

| # | Name | File Offset | Size | Flash Address |
| :--- | :--- | :--- | :--- | :--- |
| `00` | `boot` | `0x600` | `0x4000` (16 KB) | `0x00000000` |
| `01` | `program` | `0x4600` | `0x4d8000` (4960 KB) | `0x00010000` |
| `02` | `storage` | `0x4dc600` | `0x0` (0 KB) | `0x00600000` |
| `03` | `eep_ow_a` | `0x4dc600` | `0x2000` (8 KB) | `0x00600000` |
| `04` | `eep_ow_b` | `0x4de600` | `0x2000` (8 KB) | `0x00604000` |
| `05` | `eep_adj` | `0x4e0600` | `0x3000` (12 KB) | `0x00608000` |
| `06` | `eep_fix` | `0x4e3600` | `0x5000` (20 KB) | `0x0060b000` |
| `07` | `history` | `0x4e8600` | `0x10000` (64 KB) | `0x00610000` |
| `08` | `opedata` | `0x4f8600` | `0x28000` (160 KB) | `0x00620000` |
| `09` | `osdover` | `0x520600` | `0x240000` (2304 KB) | `0x00648000` |
| `10` | `osddata` | `0x760600` | `0x280000` (2560 KB) | `0x00888000` |
| `11` | `ninsho_fc1` | `0x9e0600` | `0x4000` (16 KB) | `0x01234000` |
| `12` | `ninsho_fc2` | `0x9e4600` | `0x1c000` (112 KB) | `0x01238000` |
| `13` | `frame_pack` | `0xa00600` | `0x50000` (320 KB) | `0x01254000` |
| `14` | `avchd_info` | `0xa50600` | `0x4000` (16 KB) | `0x012a4000` |

## X-Ray Scan

```text
=== LUMIX FIRMWARE X-RAY: FX70 v1.10 ===
Partitions: 15
Program VMA (detected): 0x77880000
Free Code Cave (0xFF) : 0x4c742c..0x4d7fff (67.0 KB)
  DMC-          -> 0xff10:"DMC-FX70", 0x39b4b4:"DMC-GF1"
  .upd          -> 0x3df729:"A:\\FX70e.upd", 0x3df735:"A:\\FX70.upd"
  .AHX          -> 0x3df73f:"\\FX70.AHX", 0x3df74a:"\\FX70E.AHX"
  FIRMWARE.BIN  -> 0x3aba45:"B:\\FIRMWARE.BIN", 0x3aba55:"A:\\FIRMWARE.BIN"
  ROMDATA.BIN   -> 0x3aba27:"wB:\\ROMDATA.BIN", 0x3aba36:"A:\\ROMDATA.BIN"
  SETUP.ADJ     -> 0x378903:"wB:\\SETUP.ADJ", 0x378911:"A:\\SETUP.ADJ"
  .RW2          -> 0x3b04e6:".RW2", 0x3df84c:".RW2"
  .RAW          -> 0x3b04ec:".RAW", 0x3df846:".RAW"
  AVCHD         -> 0x3665dc:"wAVCHD_ROOT", 0x366cc1:"w\\PRIVATE\\AVCHD", 0x366cc8:"\\AVCHD"
OSD Magic / Battery   : 0x12345678 / lockout @ 0x104244
```
