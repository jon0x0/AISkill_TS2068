# ULA+ palettes and TS2068 enhanced graphics

Read with [current PicoVideo](picovideo-current.md) when targeting that board. ULA+ is a palette/register interface, not proof of a particular PicoVideo version or an ARM accelerator. A stock TS2068 has native ECM and 512×192 modes but does not acquire a programmable ULA+ palette without suitable hardware.

## Ports and palette

Use the full 16-bit selector port **BF3B** and data port **FF3B**. `OUT (n),A` uses A as the high port byte and is not a general substitute for `LD BC,port; OUT (C),A`. Preserve selector ownership across callers/interrupts. On detected PicoVideo, the selector is readable; generic hardware requires its own documented readback contract.

Palette registers 00–3F hold 64 eight-bit colours. PicoVideo packs them as **GGGRRRBB**:

```c
unsigned char grb(unsigned r, unsigned g, unsigned b) {
    return ((g & 7) << 5) | ((r & 7) << 2) | (b & 3);
}
```

Red and green each have eight encoded intensity values; blue has four. A red ramp uses `r << 2`, green uses `g << 5`. The accelerator's four-gray ramp is 00, 49, B6, FF hex: four quantized grays under 3/3/2 precision, not a full 8-bit grayscale. Output intensity depends on hardware calibration; code values alone are not measured luminance.

For palette writes, select each entry and write its value; do not assume the palette index auto-increments. The font/quad-colour streaming registers on PicoVideo have different rules.

## Attributes and ECM

In the standard ULA+ attribute arrangement, bits 0–2 select ink, 3–5 paper, and 6–7 one of four eight-colour banks. Ink addresses the first eight entries of the selected 16-entry group, paper the second eight. For attribute `a`, use `bank=(a>>6)&3`, `ink=bank*16+(a&7)`, `paper=bank*16+8+((a>>3)&7)`. BRIGHT/FLASH bits have become palette-bank selectors while that palette mode is active; do not simultaneously promise stock flashing behavior.

Native TS2068 ECM has a 6,144-byte bitmap at HOME 4000–57FF and 6,144-byte per-scanline attributes at 6000–77FF. Both use Spectrum bitmap row ordering. Each 8×1 cell still permits only two endpoints. Four-gray or eight-shade ramps across an image do not mean four/eight unrestricted colours per pixel in each cell. Fitting and dithering must respect this restriction.

In native 512×192 mode the two display files contribute interleaved horizontal pixels, not bitmap plus ECM attributes. Use the selected renderer's exact mapping; do not reuse ECM data as highres. PicoVideo's quad-colour mode 3 is another encoding with its own linear mapping and four-entry table.

## Detection, restoration and fallbacks

Identify the video implementation and supported modes before enabling extensions. Palette readback alone does not prove PicoVideo's mode override, native ECM or highres support. On a documented readable palette, a reversible probe can save two entries and the selector, write distinct values, verify both, then restore them. Unknown/floating readbacks are not positive identification. Preserve enable/mode/palette state and HOME mappings on every exit and failed request; use software shadows where readback is absent.

For current PicoVideo, register 40 enables ULA+ and register 41 controls whether the mode follows FF or is overridden. The semantics changed from older builds: read [the current interface](picovideo-current.md). Do not copy an old mode-zero sequence without checking its intended behavior. Where an application must support plain hardware, keep a one-bit/Bayer rendering path rather than switching blindly into enhanced modes.

Validate pixel encoding, cell bank selection, palette bytes, full 16-bit port decoding, restored state and no-compatible-video fallback. Test CPU HOME contents separately from PicoVideo's captured display copy: banking errors can affect the latter without corrupting the former.

## Primary sources

- [PicoVideo ULAplus colour guide and palette builder](https://timex-sinclair-projects.github.io/PicoVideo/ulaplus-color-guide.html)
- [Current manual](https://timex-sinclair-projects.github.io/PicoVideo/manual/PicoVideo%20Manual.html)
- [Register/bus implementation](https://github.com/timex-sinclair-projects/PicoVideo/blob/main/firmware/coreB/busMain.c)
- [Accelerator guide: frame encoding and optional video](https://jon0x0.github.io/ts2068/accelerator/picocart/programming.html)
