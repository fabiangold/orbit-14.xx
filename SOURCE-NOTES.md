# Corresponding source & license notices

This repository distributes binary patches of GPL-3.0-or-later software. The complete corresponding source of the unmodified upstream releases is available at:

- Orbit Store 1.9.7 source bundle: https://github.com/saawant12/orbit-store-ps5/releases/download/v1.9.7/orbit-store-1.9.7-source-bundle.zip
  - `orbit_store.elf` upstream SHA-256: `4e62fd3f7ab9f81686b22d0f641048ea8a044206fa6a00dc1c87ad7a2ad97f99`
  - `PPSA99177.ffpkg` upstream SHA-256: `71424fb71b112912292aad7b5d230d9197258e421fa1bb2aa17b1051a020b4c1`
- PS5 Payload SDK (14.42 kernel offsets, commit `dfcd88c5b30c6afd60a8ee771e46fef23e6a6aa0`): https://github.com/ps5-payload-dev/sdk

Changes applied to the upstream binaries are fully described and reproducible via `tools/patch-1442.py` (six `__kernel_init` immediates: `0x13600000` → `0x14420000`, `TEXT_BASE -0xCE0000`, `ALLPROC +0x28D9EA0`, `SECURITY_FLAGS +0xDA4064`, `ROOTVNODE +0x315B510`, `BUS_DATA_DEVICES +0x20A8878`). The multi-firmware ELF is rebuilt from the unmodified source tree with that SDK CRT; the only source change needed for PacBrew libraries is adding `-lpsl -lzstd` to `ARCHIVE_LIBS` in `Makefile`.

Copyright of the upstream code remains with its respective authors. See `LICENSE` (GPL-3.0-or-later) and the upstream `THIRD-PARTY-NOTICES.md` included in the source bundle.
