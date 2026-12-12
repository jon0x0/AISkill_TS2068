---
name: ts2068-accelerator-development
description: Build or adapt TS2068 programs to use loadable ARM accelerator modules on PicoCart, including ABI-2 APC modules, Z80 mailbox bridges, input packets, ECM output, generated PUSH transfers, pipelining and combined ARM/Z80 browser simulation. Use for accelerator integration and module development; distinguish Megabank AMB register transport and reserved future PicoVideo APV support from implemented PicoCart features.
---

# TS2068 accelerator development

Use the current generic PicoCart runtime v2.1 and native ABI 2 unless the user's installed target specifies otherwise. Keep application algorithms in loadable modules, not custom application firmware. A compatible runtime UF2 is installed once; module updates use matching DCK/APC pairs. Runtime/ABI changes may still require a firmware update.

## Establish the integration

1. Inspect the existing Z80 program, memory/chunk map, performance bottleneck and exact board/runtime. Choose a bounded operation worth offloading and define its input/output, persistent state and fallback behavior. Respect the requested scope; acceleration does not imply rewriting the application or installing firmware.
2. Read [the programming interface](references/programming-interface.md) for the C ABI, complete minimal module, build commands, packet protocol and PUSH configuration. The reference is bundled so this skill remains portable. Consult the linked maintained source before relying on a changed runtime.
3. Use the supplied graphics client for standalone ECM modules, or adapt a HOME-resident bridge for an existing program. Keep code, stack and HOME display destinations visible through every DOCK mapping. Do not depend on F4/FF readback to restore mappings.
4. Compile with the published Cortex-M33/Thumb/softfp settings and relocation-preserving linker script. Validate MBN2, wrap as APC, and bind it to the intended DCK. Do not upload ELF/UF2 as module data or rename target extensions to convert packages.
5. Verify initialized data/BSS, repeated calls, input bounds, request/ack sequencing, exact output, palette/frame matching, restoration and failures. Use actual ARM and Z80 execution where available; desktop previews alone do not establish deployed execution or physical timing. Report hardware tests separately.

## Run the ARM+TS2068 AI in-browser development emulator

Read [the simulator workflow](references/simulator.md) when developing or visually reviewing a module without hardware. The published simulator runs the deployed ARM module/compiler in picoem and the actual generated drawing code in TSRun, with a local browser interface usable by AI tools. The reference also records keyboard mappings, browser controls, parameter ranges and timing readouts; include the applicable controls with a delivered demo. Use it for ECM output, control and transfer validation. Keep host fps, modeled pipeline timing and physical measurements separate. Custom client protocols, full cartridge boot and AY sound require their own tests; the function-level browser harness does not establish those paths. A native desktop preview alone does not exercise ARM execution.

## Preserve the interface invariants

- ABI means Application Binary Interface. Native ABI 2, transport ABI 1 and firmware v2.1 describe separate contracts. Use `firmware/accelerator_v2.h` from the runtime source as authoritative.
- The module receives INIT/RUN, 64 input bytes, a 12,288-byte result buffer and 64 palette bytes. Byte zero of input is overwritten by runtime keys; application payload begins at byte one. Image plus BSS is limited to 208 KiB; complete packaged APC is limited to 16 KiB. Account separately for stack and runtime buffers.
- Calls are cooperative and trusted: return after bounded work, do not seize interrupts/peripherals/cores, and do not assume sandboxing or a watchdog. Use persistent state and multiple requests for long work.
- Commit mailbox arguments and command before the request sequence; wait for its matching acknowledgement and check errors before consuming results. One request is outstanding. Command 12 stages input; 13 runs without publication; 3 runs/publishes; 9/10 prepare/publish. Do not overwrite prepared input or a live output stream.
- The firmware adapter, not the native module, compiles returned images into PUSH code. The module has no direct pointer into the cartridge image. PUSH execution needs the negotiated HOME saved-SP cell/return stub, safe mapping and interrupt handling; reuse the proven host client.
- Pipeline only when the client implements stable-stream ownership: render next while drawing current, then publish after both finish. Do not apply that throughput model to a serialized client.
- Four-gray/eight-shade ECM palettes still allow two endpoints per 8×1 cell. Detect enhanced video or provide a normal-display fallback when the application requires it.

## Board and performance boundaries

PicoCart serves processor-prepared data or executable Z80 code directly from cartridge-mapped SRAM. It does not DMA into HOME. Generated PUSH full-ECM transfers are approximately 28–38 ms in tested workloads at 3.528 MHz, excluding compilation and physical contention. Ordinary LDIR and Megabank INIR cost roughly 73 ms for 12 KiB. Do not present transfer ceilings as sustained application fps.

Megabank uses FDh selector/FCh data registers and internal processor SRAM. Its current adapter lacks PicoCart's generic packet and mapped-PUSH interface; porting VU-3D requires adapter and bridge work, not only an AMB wrapper. APV is reserved; no PicoVideo accelerator runtime exists. A future video-hosted accelerator must budget HDMI service and bus resources. Simultaneous boards require exclusive selection; no automatic accelerator discovery/arbitration is implemented.

## Maintained implementation

- [Article, firmware, examples and source](https://jon0x0.github.io/ts2068/accelerator/picocart/)
- [Readable programming guide](https://jon0x0.github.io/ts2068/accelerator/picocart/programming.html)
- [Runtime headers, adapter, tools and examples](https://github.com/jon0x0/ts2068/tree/main/accelerator/picocart/source)
- [David Anderson's PicoCart](https://github.com/timex-sinclair-projects/2068PicoCart) and [Megabank](https://github.com/timex-sinclair-projects/TS-2068-Megabank)

The source download includes module builders and validation tests. Terrain Flight and Pattern demonstrate standalone modules; VU-3D demonstrates cached model uploads and an existing Z80 application bridge. Preserve original software and upstream license notices.

For ULA+ palette programming and current PicoVideo display capabilities, use the independent `ts2068-graphics-animation` skill when available. It distinguishes current VGA PicoVideo 4.6 from the future HDMI/APV accelerator concept; enhanced display hardware does not itself implement this native accelerator ABI.
