# Orbit Store for PS5 Firmware 14.42

Working **Orbit Store 1.9.7** payloads and the **native TV app 1.13.7** for PS5 firmware **14.42**. All binaries are in **[Releases](../../releases/latest)**.

| Release asset | What it is |
|---|---|
| `orbit_store-14.42-multifw.elf` | Official 1.9.7 source rebuilt with SDK `dfcd88c` CRT — supports **FW 13.60–14.42** (recommended) |
| `orbit_store-14.42.elf` | Stock `orbit_store.elf` 1.9.7 with 14.42 kernel offsets patched (both CRT blocks) |
| `PPSA99177-14.42.ffpkg` | Native TV app 1.13.7 with both embedded service CRT blocks patched — starts its own service on 14.42 |

## Why a fix is needed

ELFs built with PS5 Payload SDK ≤ v0.43 crash **before `main()`** on 14.42 with `SIGILL` (`privileged instruction fault`). `crt/kernel.c` → `__kernel_init()` only knows firmware IDs up to `0x13600000` (13.60). On 14.42 (`0x14420000`) it returns `-ENOSYS` (`0xffffffb2`), so `payload_terminate()` hits `__builtin_trap()` (`ud2`). The correct offsets are in `ps5-payload-dev/sdk` commit `dfcd88c5b30c6afd60a8ee771e46fef23e6a6aa0`.

## How to install & use

**Requirements:** PS5 on 14.42 with `elfldr` on port **9021**, kstuff-ng / ElKerninoStuff 0.1.3+ (14.42 profile), ShadowMountPlus for the TV app.

### Easiest: Payload Manager source
In Payload Manager: **Settings → Manage Sources → Add Source** → paste
`https://raw.githubusercontent.com/fabiangold/orbit-14.xx/main/payloads.json`.
Then install and launch **Orbit Store 14.42 (Multi-FW)**.

### Manual: browser / download service
1. Download `orbit_store-14.42-multifw.elf` (or `orbit_store-14.42.elf`) from Releases and upload it to Payload Manager, or copy it to `/data/pldmgr/payloads/local/orbit_store/`.
2. Launch the slot (`local/orbit_store`). If another store service already holds port **34177**, stop it first (see Troubleshooting).
3. Open `http://<ps5-ip>:34177/`. Check `/data/orbit-store/startup-status.json` for `"phase":"ready","status":"ok"`.

### Manual: TV app (native, Games row)
1. Download `PPSA99177-14.42.ffpkg` from Releases and verify against `SHA256SUMS`.
2. Copy it to **`/data/homebrew/PPSA99177-14.42.ffpkg`** (FTP or file manager). Keep only one Orbit FFPKG in `/data/homebrew/`.
3. ShadowMountPlus auto-scans every 15 s; then open **Orbit Store** from the **Games** row. Its bundled service is patched, so `elfldr` on port 9021 starts it directly.
4. On first launch, choose your sources in **Discover**.

## Troubleshooting

- **`SIGILL` / `reason=0x4` / `rbx=00000000ffffffb2`:** an unpatched ELF is being launched. Use one of the Release assets, or patch your own with `tools/patch-1442.py`.
- **`/data/orbit-store/startup-status.json` shows `"phase":"listener","status":"error","result":-1`:** port **34177** is already held by an older store service. Use **Stop Orbit to restart** in the old UI, or terminate the old `payload.elf` process and relaunch.
- **TV app still starts an old service:** remove `/data/homebrew/PPSA99177.ffpkg` so only `PPSA99177-14.42.ffpkg` remains, then reopen the app.
- **Verify downloaded files:** download `SHA256SUMS`, put the assets next to it and run `bash tools/verify.sh` (checks SHA-256 **and** the `0x14420000` CRT signature inside each binary).

## Patch another ELF yourself

```sh
python3 tools/patch-1442.py input.elf output.elf
```

The script finds every 13.60 `__kernel_init` block (including embedded runtime copies), verifies opcode/immediate signatures, and writes `0x14420000` plus the 14.42 kernel offsets (`TEXT_BASE -0xCE0000`, `ALLPROC +0x28D9EA0`, `SECURITY_FLAGS +0xDA4064`, `ROOTVNODE +0x315B510`, `BUS_DATA_DEVICES +0x20A8878`; `VMSPACE` offsets unchanged). It also works directly on UFS/FFPKG images.

## Development

- `.github/workflows/release.yml` rebuilds the patched ELF and TV app from upstream v1.9.7 on tag push, verifies checksums and signature, and publishes a Release automatically.
- See `CHANGELOG.md`, `SOURCE-NOTES.md` and `LICENSE`. Based on GPL-3.0-or-later works by [saawant12/orbit-store-ps5](https://github.com/saawant12/orbit-store-ps5) and [ps5-payload-dev/sdk](https://github.com/ps5-payload-dev/sdk); original copyright notices remain with their authors.
