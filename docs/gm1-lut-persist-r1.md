# GM1 LUT blend persistence — r1

**Release date:** 2026-12-06
**Camera:** Panasonic DMC-GM1, official firmware 1.1, internal `0110`
**Status:** test release; per-cell persistence works, known B9 held-key traversal bug
**Tag:** `gm1-lut-persist-r1`

r1 adds per-cell blend persistence to the B9 LUT opacity build. It stores the
ten cell strengths in the camera's backup settings block, so the normal
settings save persists them without writing the LUT bank or the marker journal.

The SD-card payload loader is present in the module but is **not called** from
the title-seed hook in this release. The loader experiments remain separate.

## Tested behavior

| Area | Result |
|---|---|
| Stock profile switching | working, but see the held-key bug below |
| Stock adjustment sliders | working |
| LUT blend | working |
| LUT bar | working |
| LUT numeric readout | working, native `-5..+5` scale |
| Per-cell blend persistence | working; LUT A=50 and LUT B=70 stayed independent |
| Power-cycle persistence | working for both cells |
| LUT bank writes | none; no marker journal writes |

## Persistence format

- magic `0x5A` at `0x7000D7BC` in the backup settings block;
- ten per-cell strengths at `0x7000D7BD..0x7000D7C6`;
- if the magic is absent, all ten are seeded to 100;
- the slider writes only the current cell;
- the camera's normal settings save persists the block.

## Package

| Item | Value |
|---|---|
| Package | `work/opacity-native/slider-package-20261206T125616Z/GM1__V11.bin` |
| Package SHA-256 | `f9cb0caaa533044ce4cbde22c908c8ca9913cda38e61d1fd6fac3b1691588b44` |
| Package size | 23,987,712 bytes |
| Program SHA-256 | `aa9b13a7052681fbb44b6da1a946c13194df9dc336beec74a1447a3da588d7a7` |
| guires SHA-256 | `9fa9f03ca4a2cc665d32d56537ed03cabd9094e623e8a978177be5fad594e321` |
| program2 SHA-256 | `21b5cdae4fd4ee66892028a611f345a7eab985f56c4ac30f27cd39c643479cbc` |
| B9 restore SHA-256 | `85792aba1fbd283427dd89d1ba8b13d7f968f1de279f840bdbfc0f203f24bfd3` |
| Stock restore SHA-256 | `cad4ea2739407f3d59d919e87830fde4e1bad03cb3c26d87c53f7e734a45c007` |
| Stock restore size | 24,512,000 bytes |

## Install

1. Copy `GM1__V11.bin` to the root of the SD card.
2. Verify the SHA-256 before flashing.
3. Flash through the normal GM1 1.1 update flow.
4. After reboot, verify a stock profile first.
5. Open a loaded LUT style, set a blend value, leave the page, power-cycle,
   and re-enter the page. The value should return.

LUT import still requires a FAT32 card and short 8.3 filenames. The firmware
package itself can be flashed from the exFAT card.

## Known bug: held-key profile/LUT traversal

Holding the left or right direction button in the profile/LUT list can crash
back to the preview at the stock/LUT boundaries:

- holding right: Portrait -> Custom, including after wrapping through the LUTs;
- holding left: Vivid -> Standard, including the reverse wrap;
- single-step traversal is stable through many loops;
- the same crash reproduces on the B9 release, so it is a pre-existing B9
  fault, not a persistence regression.

**Workaround:** traverse the profile/LUT list one step at a time; do not hold
the direction button in that list. If the crash happens, the camera returns to
preview; no power-cycle is needed. Re-enter the adjustment menu and continue
one step at a time. The LUT context may return to Standard; reselect the LUT
style if needed.

## Known limitations

- The LUT adjustment row label still reads `Contrast`.
- The blend is stored in 0..100 strength with 10% steps; the numeric display
  uses the native `-5..+5` scale.
- The held-key traversal bug above.
- The SD loader is inert in this release.

## Rollback

Use B9 (`85792aba…4bfd3`) to keep LUT opacity without persistence, or the
stock restore (`cad4ea27…c007`).

## Source and artifacts

The module source, build scripts, package builder and test dumps live under
`work/opacity-native/slider/` and are kept out of Git by the repository
policy. The release identity is the package and component hashes above.
