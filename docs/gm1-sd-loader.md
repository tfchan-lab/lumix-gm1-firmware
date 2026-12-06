# GM1 SD-card loader: first probe

**Status:** probe package built, camera test pending.

## Goal

Build a NOVA-style loader for the DMC-GM1: a small patch in the camera
firmware that loads a payload from the SD card into RAM and runs it. The
payload can then install runtime hooks, load LUTs/config from the card, and
keep all mutable state on the card instead of writing the camera's flash.

This is GM1-specific. NOVA itself is ARMv7 and cannot be ported directly to
the GM1's MN103/AM33 firmware.

## First milestone: prove the native file API

The B9 LUT module already enters the LUT adjustment page through
`op_title_seed` (hook `0x4010ab73`). The probe adds one call at that point:

1. once per boot (state byte `0xb30017f0`);
2. open `A:\GM1LDR.VLT` with the native file API;
3. read the first 16 bytes;
4. close the file;
5. log the results in the LUT library tail.

No payload is executed and no flash is written.

### Native file API

| Function | Address | Calling convention |
|---|---|---|
| open | `0x407b40b9` | `A0` path, `A1` 32-byte object, `D0` max size, `D1` mode (`1` = 8.3) |
| read | `0x407b4153` | `A0` object, `A1` buffer, `D0` length (1..4096) |
| close | `0x407b41df` | `A0` object |

The object is zeroed before open. The path must be a FAT path such as
`A:\GM1LDR.VLT`; the stock validator accepts `.cube` and `.vlt` extensions, and `.vlt` is 8.3-safe.

The first probe used `A:\GM1LDR.CUB` and returned open result `-1`. The
native path validator does not accept `.cub`; it accepts `.cube` and `.vlt`
only. The probe now uses `GM1LDR.VLT`.

### Trace addresses

| Address | Meaning |
|---|---|
| `0xb30017f0` | probe state (0 = not run, 1 = tried) |
| `0xb30017f4` | open result (0 = success) |
| `0xb30017f8` | read result (16 expected) |
| `0xb30017fc` | first four bytes read (expected `47 4d 4c 31`, "GML1") |

## Probe package

- `work/opacity-native/slider-package-20261206T093954Z/GM1__V11.bin`
- package SHA-256 `db0c6a1cf299cf2a68abe35c07bfddc6fdbb56bd34ca39eff03b3563073159e5`
- program component `328edad7dcbfbf672cdb3323c59cc1ae083092d77de3eac239fe3e1d47f89d2f`
- B9 restore `85792aba1fbd283427dd89d1ba8b13d7f968f1de279f840bdbfc0f203f24bfd3`

The C3 marker save is disabled in this package. The marker validator patch is
retained so a bank written by the failed C3 test can still load.

## Test file

`work/sd-loader/GM1LDR.VLT` (64 bytes, SHA-256
`c8bba6cf3a8a1bd067ba01b9a7d4a99d73a0d2fc3e816b5e691a215b78bb11e0`).

Header:

- `GML1` magic at +0;
- version `1` at +4;
- declared size `64` at +8;
- placeholder CRC at +12;
- ASCII `NOVA-GM1-PROBE` at +16.

Copy it to the root of the 16 GB FAT32 card with an 8.3 name.

## Test procedure

1. Flash the probe package from the 128 GB card as usual; verify the hash.
2. Swap to the 16 GB FAT32 card with `GM1LDR.VLT` in the root.
3. Enter the LUT adjustment page (Setup -> LUT Library -> adjust).
4. Read the trace with `work/dump_draw_state.py` through service USB.
5. Expected: state `1`, open result `0`, read result `16`, first word
   `0x314c4d47`.

If the open result is negative, the path or the file API context is wrong.
If the camera freezes, power-cycle and try the hook at the LUT import action
instead of the adjustment entry.

## Next after a successful probe

1. Load the payload into RAM at `0x70800000` through the uncached alias
   `0xb0800000`.
2. Verify a `GML1` payload header, version, size and CRC.
3. Call the payload entry as a subroutine and let it install runtime hooks.
4. Move the trigger from the adjustment entry to a boot-time card-mount hook.
5. Store settings and LUTs in `GM1.CFG` / `LUTS` on the card.
