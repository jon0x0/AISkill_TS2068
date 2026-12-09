# Current PicoVideo programming: 4.6

Verified against upstream README, features and source on **9 December 2026**. Upstream identifies **4.6** as current stable; `firmware/macros.h` defines `SOFTWARE_VER=0x46`. Recheck upstream when targeting a newer installation. Preserve [4.2 experience](picovideo-80-column.md) as historical guidance, not the current release contract.

PicoVideo is J. Burrell's TS2068 **VGA** expansion board, published by Timex Sinclair Projects. Core 0 services the bus; core 1 generates VGA. It is separate from TSPico storage and PicoCart acceleration. A possible future processor-equipped HDMI accelerator is a different architecture; current PicoVideo does not run APC/APV modules or serve cartridge-mapped PUSH code.

## Register contract

Use full 16-bit BF3B selector / FF3B data ports. Read version register 7F; 46 hex identifies this source version, 42 identifies 4.2, and older V4 may report 10. Version and capabilities are separate: unknown versions require verification, not an assumed ordered comparison.

| Register (hex) | Current behavior |
|---|---|
| 00–3F | Read/write ULA+ palette, GGGRRRBB |
| 40 | ULA+ enable; nonzero enables |
| 41 | Mode policy: zero follows FF; 80 forces normal mode 0; other values force low-nibble mode |
| 42 | Speccy Black: nonzero suppresses bright black; write-only in the inspected handler |
| 43 | DF2-through-DF1 mirror, zero ordinary mapping; readable |
| 44 / 45 | Low/high streaming index; shared by font/table/video read operations |
| 46 | Font data, 2,048-byte wrapping auto-increment, read/write |
| 47 | Four-entry quad-colour table, wrapping auto-increment, read/write |
| 48 | Captured video-memory read, auto-increment; not a write-to-HOME interface |
| 7F | Version, 46 hex |

When ULA+ is disabled, FF controls the mode. When enabled, **41=0 now follows FF**; old code that used zero to force normal mode must use 80 instead. Preserve FF through the application's software shadow, including ink/video/interrupt bits; do not adopt example code that assumes reliable FF readback. Coordinate selector/index use and save/restore readable registers; retain application shadows of write-only controls you own. Reg 48 reads the board's display copy, not arbitrary HOME/DOCK/Megabank memory.

## Display modes and memory

| Mode | Meaning |
|---|---|
| 0 / 1 | Normal display from DF1 / DF2 |
| 2 | Native extended colour, bitmap plus 8×1 attributes |
| 3 | Quad-colour, two planes combined into four-entry lookup; linear mapping |
| 5 | 80×24 character/attribute text, installed font |
| 6 | Native 512×192 / 64-column bitmap display |
| 7 | 64-column display with individual attributes |

Use [ULA+ guidance](ulaplus.md) for palette/cell encoding. Mode 5 uses HOME 4000–477F for 1,920 row-major character codes and 4780–4EFF for attributes; offset is `row*80+column`. Font storage is 256 glyphs × eight rows. Read the upstream mode-specific renderer/manual before implementing mode 3 or 7; neither is the same layout as ECM. Macro names can be misleading: the current source labels mode 5 `VID_64C`, while documentation and renderer describe 80 columns.

Register 43 redirects captured DF1 writes to the board's DF2 copy. CPU reads of DF1 still read ordinary CPU-visible memory; mirroring is not a CPU read/write bank mapping. Keep it zero unless deliberately using that write path. Reserve actual HOME ranges and preserve BASIC/ROM workspace whenever native video uses DF2.

## Capture, Megabank and timing

The handler tracks F4. It captures DF1 only while chunk 2 is HOME, DF2 only while chunk 3 is HOME. It also snoops FD/FCh to track Megabank OWN2/OWN3: values 1–253 mean a bank owns the chunk and suppress display capture; 0/FE/FF mean no bank. This prevents bank writes appearing on screen; it does not grant PicoVideo access to bank contents. Megabank ports are low-byte decoded, whereas ULA+ ports are full-address decoded.

Version 4.6 precomputes read replies to fix stale/mixed 46–48 readback seen with 4.5 on one board. The capture path is timing-sensitive, including paired PUSH writes. Preserve its compiler/timing requirements when modifying firmware; upstream supplies ARM/static timing and behavioral tests. Do not infer that this source inspection verifies accelerator output on every physical board.

Upstream reports one-board tests of a build differing from released 4.6 only in version. The released image itself, mode 1, F4/Megabank paging, other boards and nondefault builds were explicitly not tested in that report. Preserve those limits rather than describing complete hardware validation. 4.6's photo palette is a default-palette choice, not a change to the eight-bit ULA+ encoding.

For upgrades use the upstream release and preserve an exact installed-firmware backup; [the older guide](picovideo-80-column.md#upgrade-with-an-exact-rollback-path) describes picotool backup/BOOTSEL mechanics. Substitute the intended current image, not the historical 4.2 ZIP. Do not flash automatically as a side effect of software integration.

## Maintained sources

- [Repository and current validation status](https://github.com/timex-sinclair-projects/PicoVideo)
- [4.6 release](https://github.com/timex-sinclair-projects/PicoVideo/releases/tag/v4.6)
- [Features and changed mode policy](https://github.com/timex-sinclair-projects/PicoVideo/blob/main/docs/features.md)
- [Bus/register handler](https://github.com/timex-sinclair-projects/PicoVideo/blob/main/firmware/coreB/busMain.c), [version/constants](https://github.com/timex-sinclair-projects/PicoVideo/blob/main/firmware/macros.h), [video decode](https://github.com/timex-sinclair-projects/PicoVideo/blob/main/firmware/video_decode.h)
- [Manual and examples](https://timex-sinclair-projects.github.io/PicoVideo/manual/PicoVideo%20Manual.html)
