# Orbit Store for PS5 Firmware 14.42

Patched **Orbit Store 1.9.7** payload (browser / download service) and the official **Orbit Store TV app 1.13.7** (`PPSA99177.ffpkg`), working on PS5 firmware **14.42**. Download all binaries from **[Releases](../../releases/latest)**.

## Why a patch is needed

ELFs built with PS5 Payload SDK ≤ v0.43 (including the stock `orbit_store.elf` 1.9.7) crash **before `main()`** on 14.42 with `SIGILL` (`privileged instruction fault`). `__kernel_init()` in `crt/kernel.c` only knows firmware IDs up to `0x13600000` (13.60). On 14.42 (`0x14420000`) it returns `-ENOSYS` (`0xffffffb2`), leading to `payload_terminate()` → `__builtin_trap()` (`ud2`) → SIGILL.

The patched ELF uses the verified 14.40/14.42 kernel offsets from `ps5-payload-dev/sdk` commit `dfcd88c5b30c6afd60a8ee771e46fef23e6a6aa0` (`case 0x14420000`). Both the primary and the embedded runtime CRT block are patched.

## How to install & use

**Requirements:** jailbroken PS5 on 14.42 with `elfldr` on port **9021**, kstuff-ng / ElKerninoStuff 0.1.3+ (14.42 profile), and ShadowMountPlus for the TV app.

### Browser / download service (`orbit_store-14.42.elf`)

1. Download `orbit_store-14.42.elf` from **Releases** and upload it to Payload Manager (e.g. as `orbit_store-14.42.elf`), or copy it to `/data/pldmgr/payloads/local/orbit_store/orbit_store-14.42.elf`.
2. Launch it from Payload Manager (`local/orbit_store`). If another store service already holds port **34177**, stop it first (`Stop Orbit to restart` in the old UI), otherwise the listener fails.
3. Open `http://<ps5-ip>:34177/` in your browser. Verify `/data/orbit-store/startup-status.json` shows `"phase":"ready","status":"ok"`.

### TV app (`PPSA99177.ffpkg`)

1. Download `PPSA99177.ffpkg` from **Releases** (check against `SHA256SUMS`).
2. Copy it to **`/data/homebrew/PPSA99177.ffpkg`** on the PS5 (FTP or your file manager).
3. Wait for ShadowMountPlus to register it (auto-scan every 15 s), then open **Orbit Store** from the **Games** row.
4. Leave the patched `orbit_store-14.42.elf` service running (or keep `elfldr` on port 9021) so the TV app can start its download service. On first launch, choose your sources in **Discover**.

## Patch another ELF yourself

```sh
python3 tools/patch-1442.py input.elf output.elf
```

The script locates every 13.60 `__kernel_init` block, verifies the opcode/immediate signatures, and writes the 14.42 values: firmware `0x14420000`, `TEXT_BASE -0xCE0000`, `ALLPROC +0x28D9EA0`, `SECURITY_FLAGS +0xDA4064`, `ROOTVNODE +0x315B510`, `BUS_DATA_DEVICES +0x20A8878` (`VMSPACE` offsets unchanged). Running it on the stock `orbit_store.elf` reproduces the exact checksum in `SHA256SUMS`.

## Credits & license

Based on GPL-3.0-or-later sources of [saawant12/orbit-store-ps5](https://github.com/saawant12/orbit-store-ps5) and [ps5-payload-dev/sdk](https://github.com/ps5-payload-dev/sdk). Original copyright and license notices remain with their respective projects.
