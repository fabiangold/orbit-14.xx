# PS5 Firmware 14.42 — Orbit Store / PS5 Library Payloads

Working, verified payloads for **PS5 firmware 14.42**, plus a universal patcher and the root-cause analysis of the `SIGILL` crash that affects older PS5 Payload SDK builds.

## The problem: `SIGILL` before `main()`

Every ELF built with **PS5 Payload SDK ≤ v0.43** — including `orbit_store.elf` 1.9.7 and `ps5-library.elf` 0.7.39 — aborts on firmware 14.42 with `SIGILL` (signal 4, *privileged instruction fault*) before `main()` runs. No notification appears and no port is opened.

### Root cause

`crt/kernel.c` → `__kernel_init()` reads the firmware ID from `libSceLibcInternal.sprx` via `SYS_dynlib_get_obj_member` (`0x289`) and masks it with `0xffff0000`:

| Firmware | Masked value |
|---|---|
| 13.60 | `0x13600000` (last case in SDK v0.43) |
| 14.42 | `0x14420000` (**missing**) |

The `default:` branch returns **`-ENOSYS` (`-78` = `0xffffffb2`)**. `__crt_start()` then calls `payload_terminate()`; if `exit` cannot be resolved via `kernel_dynlib_dlsym`, execution reaches `__builtin_trap()` = `ud2` → **SIGILL**. Other 14.42 crash logs show `rbx: 00000000ffffffb2` — the fingerprint of this exact path.

The correct 14.40/14.42 kernel offsets are in `ps5-payload-dev/sdk` commit `dfcd88c5b30c6afd60a8ee771e46fef23e6a6aa0` (`crt/kernel.c`, `case 0x14420000`), the same commit used by ElKerninoStuff / kstuff-ng 14.42.

## Solution A: Use the ready-made patched ELFs (recommended)

All files in `payloads/` are **fully patched**: both the primary `__kernel_init` block and the copy embedded in the bundled runtime ELF.

| File | Upstream original | SHA-256 (patched) |
|---|---|---|
| `payloads/orbit_store-14.42.elf` | `orbit_store.elf` 1.9.7 (`4e62fd3f…f99`) | `779f1c6a511748f25e4a1229c0a64a955997801c016c41dd94dbab64233bbac9` |
| `payloads/ps5-library-14.42.elf` | `ps5-library.elf` 0.7.39 (`d3e5b913…5ad`) | `a5bb4e57bb7f8aed9e23fe27d228305fd4382ab2527b77e157da148b295da472` |
| `payloads/BraStore.elf` | Rebranded store build from source, 14.42 CRT linked in | `c9e00cdeff7200dc7295b71366210e2c012586ea4abb061981a95fd114b02c02` |

See `payloads/SHA256SUMS` for all checksums.

### Installation (Payload Manager v0.6.6 by PLK)

1. Upload a payload as e.g. `orbit_store-14.42.elf` via the Payload Manager web UI (`POST /manage:upload?filename=…&mode=new`) or copy it over FTP to `/data/pldmgr/payloads/local/orbit_store/orbit_store-14.42.elf`.
2. Launch the slot (`POST /loadpayload:local/orbit_store`, or click **Launch** in the UI). The toast reads `<filename> launched`.
3. **Important if a service is already running:** free TCP port **34177** first, otherwise the listener fails with `phase: listener, status: error, result: -1`. Use **Stop Orbit to restart** in the Orbit UI, or terminate the old `payload.elf` process.
4. Verify:
   - Port **34177** serves `<title>Orbit Store</title>`
   - `/data/orbit-store/startup-status.json` → `"phase":"ready","status":"ok","result":0`
   - For PS5 Library: port **9999** and `/data/ps5-library/`

### Orbit TV app (`PPSA99177.ffpkg`)

The TV app starts its bundled download service through `elfldr` on port 9021. Because the service ELF embedded in the FFPKG still uses the old SDK CRT, start the patched `orbit_store-14.42.elf` service first (or rebuild the FFPKG with a patched service). The TV app will pick up the already-running service on port 34177.

## Solution B: Patch any other old-SDK ELF

`tools/patch-1442.py` finds every 13.60 `__kernel_init` block (including embedded copies), verifies all opcode/immediate signatures, and replaces the six kernel-offset immediates:

```sh
python3 tools/patch-1442.py orbit_store.elf orbit_store-14.42.elf
```

| Symbol | 13.60 | 14.42 |
|---|---|---|
| Firmware mask | `0x13600000` | `0x14420000` |
| `KERNEL_ADDRESS_TEXT_BASE` | `DATA_BASE - 0x0CC0000` | `DATA_BASE - 0x0CE0000` |
| `KERNEL_ADDRESS_ALLPROC` | `+0x28C9E80` | `+0x28D9EA0` |
| `KERNEL_ADDRESS_SECURITY_FLAGS` | `+0x0D9C064` | `+0x0DA4064` |
| `KERNEL_ADDRESS_ROOTVNODE` | `+0x314B510` | `+0x315B510` |
| `KERNEL_ADDRESS_BUS_DATA_DEVICES` | `+0x2098228` | `+0x20A8878` |
| `KERNEL_OFFSET_VMSPACE_P_ROOT` / `_VM_PMAP` | `0x1d0` / `0x2e8` | unchanged |

Reproducibility: running the script on the official `orbit_store.elf` produces exactly the checksum listed above.

## Solution C: Rebuild from source with a 14.42 SDK

Instead of binary patching, build `crt1.o` from `ps5-payload-dev/sdk` commit `dfcd88c5b30c6afd60a8ee771e46fef23e6a6aa0` (or newer, which already has `case 0x14420000`) and replace `target/lib/crt1.o`:

```sh
make -C crt LLVM_CONFIG=llvm-config-18 crt1.o
```

Then link the payload against PacBrew homebrew libraries; add `-lpsl -lzstd` to the link flags (PacBrew's `libcurl`/`libarchive` require them). Verify with `objdump -d payload.elf | grep 14420000`.

## Console requirements

- Jailbreak chain with `elfldr` listening on port **9021** (e.g. ElNino)
- **ElKerninoStuff / kstuff-ng 0.1.3+** with the 14.42 profile loaded
- **ShadowMountPlus** for the TV app
- No other service bound to port **34177**

## Credits & license

Patches and build work based on the GPL-3.0-or-later sources of [saawant12/orbit-store-ps5](https://github.com/saawant12/orbit-store-ps5), [deox1111/ps5-library](https://github.com/deox1111/ps5-library) and [ps5-payload-dev/sdk](https://github.com/ps5-payload-dev/sdk). Original copyright and license notices remain with their respective projects.
