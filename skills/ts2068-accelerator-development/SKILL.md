---
name: ts2068-accelerator-development
description: Build or adapt TS2068 programs using PicoCart ARM accelerator modules, ABI-2 APC packaging, Z80 mailboxes, resource discovery, arena memory, storage leases, firmware or module-generated PUSH, and ARM/Z80 simulation. Use for accelerator firmware/API integration and module development; distinguish legacy and experimental capabilities, Megabank transport and reserved PicoVideo APV support.
---

# TS2068 accelerator development

Identify the installed PicoCart build and query its capabilities before selecting an API. Native ABI 2 remains current; v2.1 is the 16 KiB baseline, while the experimental fork adds 32 KiB loading, SYSTEM/MEMORY and optional storage/presentation services. Read [current firmware and API](references/current-firmware-api.md) for build profiles, discovery and extension ownership rules. Keep application algorithms in loadable modules, not custom application firmware. A compatible runtime UF2 is installed once; module updates use matching DCK/APC pairs. Runtime/ABI changes may still require a firmware update.

## Establish the integration

1. Inspect the existing Z80 program, memory/chunk map, performance bottleneck and exact board/runtime. Choose a bounded operation worth offloading and define its input/output, persistent state and fallback behavior. Respect the requested scope; acceleration does not imply rewriting the application or installing firmware.
2. Read [the programming interface](references/programming-interface.md) for the C ABI, complete minimal module, build commands, packet protocol and PUSH configuration. The reference is bundled so this skill remains portable. Consult the linked maintained source before relying on a changed runtime.
3. Use the supplied graphics client for standalone ECM modules, or adapt a HOME-resident bridge for an existing program. Keep code, stack and HOME display destinations visible through every DOCK mapping. Do not depend on F4/FF readback to restore mappings.
4. Compile with the published Cortex-M33/Thumb/softfp settings and relocation-preserving linker script. Validate MBN2, wrap as APC, and bind it to the intended DCK. Do not upload ELF/UF2 as module data or rename target extensions to convert packages.
5. Verify initialized data/BSS, repeated calls, input bounds, request/ack sequencing, exact output, palette/frame matching, restoration and failures. Use actual ARM and Z80 execution where available; desktop previews alone do not establish deployed execution or physical timing. Report hardware tests separately.

## Reuse the common firmware services

Read [shared runtime services](references/runtime-services.md) when choosing
ARM helpers, a display format, PUSH drawing, clipping or a pipeline. The ARM
table provides clock, memory and single-precision math functions. The PicoCart
mailbox provides input packets, compute-only calls, raw results and shared
PUSH compilation/presentation. These are separate interfaces: there is no
PUSH function in `ac_services`.

Keep rendering and application algorithms in the module; reuse the firmware
compiler instead of bundling a Terrain-specific copy. The module fills its
result buffer. The Z80 client checks feature bits, negotiates command 11,
and executes the published stream using a HOME saved-SP cell/return stub.
Format 0 writes two planes; format 1 writes one bitmap and leaves the other
plane untouched. Set the video mode and matching palette in the client.
The clip is a logical scanline range, not an arbitrary rectangle. If the
application changes the display independently, reconfigure command 11 before
the next publication to invalidate previous-frame comparison.

Legacy PUSH support is not an arbitrary-buffer API. New MODULE_PUSH is a separate, trusted-code extension; do not mix its ownership model with legacy commands.
Preserve stream ownership across commands 9/10, keep the saved-SP cell and
stub outside drawing, and restore the application's mapping and interrupt
policy. The proposed upstream mainline integration includes the compiler,
but a proposal is not evidence that installed stock firmware supports it;
inspect the actual version, source layout and advertised capabilities.

## Run the ARM+TS2068 AI in-browser development emulator

Read [the simulator workflow](references/simulator.md) when developing or visually reviewing a module without hardware. The published simulator runs the deployed ARM module/compiler in picoem and the actual generated drawing code in TSRun, with a local browser interface usable by AI tools. The reference also records keyboard mappings, browser controls, parameter ranges and timing readouts; include the applicable controls with a delivered demo. Use it for ECM output, control and transfer validation. Keep host fps, modeled pipeline timing and physical measurements separate. Custom client protocols, full cartridge boot and AY sound require their own tests; the function-level browser harness does not establish those paths. A native desktop preview alone does not exercise ARM execution.

## Preserve the interface invariants

- ABI means Application Binary Interface. Native ABI 2, transport ABI 1 and firmware v2.1 describe separate contracts. Use `firmware/accelerator_v2.h` from the runtime source as authoritative.
- The module receives INIT/RUN, 64 input bytes, a 12,288-byte result buffer and 64 palette bytes. Byte zero of input is overwritten by runtime keys; application payload begins at byte one. Image plus BSS is limited to 208 KiB; complete packaged APC is limited to 16 KiB on v2.1 or 32 KiB on the extended runtime. Discover the limit; do not infer it from native ABI 2. Account separately for stack and runtime buffers.
- Calls are cooperative and trusted: return after bounded work, do not seize interrupts/peripherals/cores, and do not assume sandboxing or a watchdog. Use persistent state and multiple requests for long work.
- Commit mailbox arguments and command before the request sequence; wait for its matching acknowledgement and check errors before consuming results. One request is outstanding. Command 12 stages input; 13 runs without publication; 3 runs/publishes; 9/10 prepare/publish. Do not overwrite prepared input or a live output stream.
- Legacy command 11 compiles returned images in the firmware adapter. The optional MODULE_PUSH interface instead accepts module-generated code; its distinct submit/publish/ACK contract is documented in the current API reference. The module has no direct pointer into the cartridge image. PUSH execution needs the negotiated HOME saved-SP cell/return stub, safe mapping and interrupt handling; reuse the proven host client.
- Pipeline only when the client implements stable-stream ownership: render next while drawing current, then publish after both finish. Do not apply that throughput model to a serialized client.
- Four-gray/eight-shade ECM palettes still allow two endpoints per 8×1 cell. Detect enhanced video or provide a normal-display fallback when the application requires it.

## Board and performance boundaries

PicoCart serves processor-prepared data or executable Z80 code directly from cartridge-mapped SRAM. It does not DMA into HOME. Generated PUSH full-ECM transfers are approximately 28–38 ms in tested workloads at 3.528 MHz, excluding compilation and physical contention. Ordinary LDIR and Megabank INIR cost roughly 73 ms for 12 KiB. Do not present transfer ceilings as sustained application fps.

Megabank uses FDh selector/FCh data registers and internal processor SRAM. Its current adapter lacks PicoCart's generic packet and mapped-PUSH interface; porting VU-3D requires adapter and bridge work, not only an AMB wrapper. APV is reserved; no PicoVideo accelerator runtime exists. A future video-hosted accelerator must budget HDMI service and bus resources. Simultaneous boards require exclusive selection; no automatic accelerator discovery/arbitration is implemented.

## Maintained implementation

- [Firmware fork and API source](https://github.com/jon0x0/2068PicoCart/tree/feature/loadable-accelerator-abi2) and [open upstream PR #4](https://github.com/timex-sinclair-projects/2068PicoCart/pull/4). The fork is experimental; an open PR does not establish upstream support.


- [Article, firmware, examples and source](https://jon0x0.github.io/ts2068/accelerator/picocart/)
- [Readable programming guide](https://jon0x0.github.io/ts2068/accelerator/picocart/programming.html)
- [Runtime headers, adapter, tools and examples](https://github.com/jon0x0/ts2068/tree/main/accelerator/picocart/source)
- [David Anderson's PicoCart](https://github.com/timex-sinclair-projects/2068PicoCart) and [Megabank](https://github.com/timex-sinclair-projects/TS-2068-Megabank)

The source download includes module builders and validation tests. Terrain Flight and Pattern demonstrate standalone modules; VU-3D demonstrates cached model uploads and an existing Z80 application bridge. Preserve original software and upstream license notices.

For ULA+ palette programming and current PicoVideo display capabilities, use the independent `ts2068-graphics-animation` skill when available. It distinguishes current VGA PicoVideo 4.6 from the future HDMI/APV accelerator concept; enhanced display hardware does not itself implement this native accelerator ABI.
