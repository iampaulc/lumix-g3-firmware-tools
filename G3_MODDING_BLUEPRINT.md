# Panasonic Lumix DMC-G3 - Reverse Engineering & Modding Blueprint

- **Firmware**: `G3___V12.bin` (v1.20, 15599104 bytes)
- **MD5 (@0x040)**: `07a55d1b05011d0b4f92b57d1718b662` (verified)
- **SHA-256 roundtrip**: `470a2e7facb75985e2a1a993096f18aafc1fb043792dbea4c9d94b66fe27ec9a`
- **SDRAM VMA**: `0x40000000`
- **Ghidra 12.2 C**: **6 645 functions** (99.94% clean, 268 192 lines, 6.29 MB)

## Partitions (2)

| # | Name | File Offset | Size | Flash Address |
| :--- | :--- | :--- | :--- | :--- |
| `00` | `program` | `0x600` | `0xe80000` (14848 KB) | `0x00000000` |
| `01` | `eep` | `0xe80600` | `0x60000` (384 KB) | `0x00fa0000` |

## X-Ray Scan

```text
=== LUMIX FIRMWARE X-RAY: G3 v1.20 ===
Partitions: 2
Program VMA (detected): 0x40000000
Free Code Cave (0xFF) : 0xe7f8c2..0xe7ffff (1.8 KB)
  DMC-          -> 0x2375ec:"DMC-GF1"
  .upd          -> 0xa348c9:"{a:\\%s.upd", 0xa348d4:"a:\\%se.upd"
  .AHX          -> 0x2232a5:"A:\\G3.AHX", 0x2232b0:"A:\\G3E.AHX"
  FIRMWARE.BIN  -> 0x246d81:"B:\\FIRMWARE.BIN", 0x246d91:"A:\\FIRMWARE.BIN"
  ROMDATA.BIN   -> 0x246d63:"@B:\\ROMDATA.BIN", 0x246d72:"A:\\ROMDATA.BIN"
  SETUP.ADJ     -> 0x221053:"@B:\\SETUP.ADJ", 0x221061:"A:\\SETUP.ADJ"
  .RW2          -> 0x2159b4:".RW2", 0x24bca3:".RW2", 0x24c16e:".RW2"
  .RAW          -> 0x2159ba:".RAW", 0x24bca9:".RAW", 0x24c174:".RAW"
  AVCHD         -> 0x5d17f4:"PRIVATE\\AVCHD\\BDMV\\STREAM\\", 0xa18111:"Lumix.AVCHD.DSC.", 0xa1831c:"{AVCHD_ROOT"
```
