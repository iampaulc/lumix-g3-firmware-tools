# Panasonic Lumix DMC-G3 - Full Firmware Reverse Engineering, Decompilation & Modding Toolkit

Complete reverse engineering, decryption, re-signing, and full **Ghidra MN103S C decompilation (6,645 functions / 268,192 lines of C)** for the **Panasonic Lumix DMC-G3** (Micro Four Thirds, Venus Engine FHD (MN103S / AM33), uITRON RTOS), powered by our universal **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`lumix_fw_tool.mjs`).

## Highlights

- **UPD `encMode=2` Encryption Verified Bit-for-Bit**:
  - Block cipher: **AES-128-CBC** (per-model 128-bit key, 16-byte IV at `@0x080..0x08F`).
  - MD5 verified (`@0x040`): `07a55d1b05011d0b4f92b57d1718b662`.
  - Roundtrip verified: `SHA-256 = 470a2e7facb75985e2a1a993096f18aafc1fb043792dbea4c9d94b66fe27ec9a`.
- **Full C Decompilation Included (`decompiled/g3_program_all.c`)**:
  - `00_program.bin` mapped at exact SDRAM execution base **`0x40000000`** (`mn10300:LE:32:default`).
  - **6,645 functions** decompiled (**99.94% clean**, **268,192 lines of C**, ~6.29 MB) + searchable index (`decompiled/functions_index.txt`).
- **All 2 Partitions Extracted (`decrypted_partitions/`)** (`00_program.bin` + `01_eep.bin`).

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `lumix_fw_tool.mjs` | Universal zero-dependency CLI ([open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)) |
| `decompiled/g3_program_all.c` | Full Ghidra 12.2 C decompilation of `00_program.bin` (`@0x40000000`) |
| `decompiled/functions_index.txt` | Address, size, and name index of all discovered functions |
| `decrypted_partitions/` | All 2 extracted partitions + `partitions.json` |
| `G3___V12.bin` / `G3___V12_DECRYPTED.bin` | Official & decrypted v1.20 firmware images |
| `G3_MODDING_BLUEPRINT.md` | Partition table, SDRAM base, service files & modding targets |
| `HANDOFF.md` | Quick-start guide to resume modding on any PC |
| `ghidra_scripts/ExportAllC.java` | Headless Ghidra 12.x C export script |

---

## Quick Usage

```bash
node lumix_fw_tool.mjs info G3___V12.bin
node lumix_fw_tool.mjs decrypt G3___V12.bin G3___V12_DECRYPTED.bin
node lumix_fw_tool.mjs scan G3___V12_DECRYPTED.bin
node lumix_fw_tool.mjs unpack G3___V12_DECRYPTED.bin decrypted_partitions
node lumix_fw_tool.mjs repack G3___V12_DECRYPTED.bin decrypted_partitions G3_MOD_DEC.bin
node lumix_fw_tool.mjs encrypt G3_MOD_DEC.bin G3_CUSTOM.bin --version 9.99
node lumix_fw_tool.mjs wrap-elf decrypted_partitions/00_program.bin g3_program.elf auto
```
