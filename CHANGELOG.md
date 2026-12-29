# Changelog

## v14.42-1.9.7
- Patched `orbit_store.elf` 1.9.7 for PS5 firmware 14.42 (`0x14420000`) in both primary and embedded runtime CRT blocks.
- Patched the native TV app image `PPSA99177-14.42.ffpkg` (both embedded service CRT blocks) — boots and starts its service without a separate patched ELF.
- Added `orbit_store-14.42-multifw.elf`, rebuilt from the unmodified official 1.9.7 source with SDK commit `dfcd88c` CRT, supporting FW 13.60–14.42.
- Added `payloads.json` for Payload Manager source installation, `tools/verify.sh`, a release CI workflow, issue template, GPL-3.0 license and corresponding-source notes.
