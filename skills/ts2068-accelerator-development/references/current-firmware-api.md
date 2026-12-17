# PicoCart firmware and API selection

Bundled API snapshot: firmware commit
[`688b4f4`](https://github.com/jon0x0/2068PicoCart/commit/688b4f464e94001777aa77348b58c6f5e32cd5a5).

Verified against the experimental `feature/loadable-accelerator-abi2` branch
of [jon0x0/2068PicoCart](https://github.com/jon0x0/2068PicoCart/tree/feature/loadable-accelerator-abi2).
It incorporates local QL extensions through the v2.10 experiment and the C64
v2.7.1 USB-reload fix. These version labels identify development profiles;
they do not make every optional feature available on every board. Upstream
[PR #4](https://github.com/timex-sinclair-projects/2068PicoCart/pull/4) remains
a proposal. Never treat the stock installer as proof of extension support.

## Pick the contract before building

| Runtime/profile | Contract |
|---|---|
| Original v2.1 | Native ABI 2, 16 KiB complete APC, 208 KiB arena, legacy mailbox/PUSH |
| Extended baseline | 32 KiB complete APC, SYSTEM/MEMORY v1, discovery commands 19/20 |
| Extended I/O/presentation | Optional STORAGE, private MODULE_PUSH, generic presenter and attribute streams |
| Optional resident CPU | Private experimental 68000 service; not a portable ACX requirement |

All preserve the legacy 64-byte service prefix, 48-byte call structure,
INIT/RUN, 64 input bytes, 12,288 result bytes and 64 palette bytes. Byte zero
of input is overwritten with keys. Arena capacity is 212,992 bytes including
image, BSS and allocations; a larger APC limit does not enlarge RAM or stack.

The bundled [ABI header](../assets/api/accelerator_v2.h),
[extension header](../assets/api/accelerator_ext.h),
[I/O header](../assets/api/accelerator_io.h) and
[presenter wire header](../assets/api/presenter_mailbox.h) can be copied into
a module project. Match them to the installed firmware and query support.

```c
const acx_services *ext = acx_services_available(services);
uint32_t bytes = 0;
const acx_memory_v1 *mem = ext ? ext->query(ACX_MEMORY, 1, &bytes) : 0;
if (!mem || bytes < sizeof(*mem) || mem->base.size < sizeof(*mem) ||
    mem->base.version != ACX_VERSION) {
    /* Report unsupported or use the application's explicit fallback. */
    return;
}
```

The query pointer is appended at offset 64; the ARM extended table is 68
bytes. Check the legacy size before reading it. Initialize descriptor sizes,
use each table's context pointer and check all results. ASSETS, public VIDEO,
DRAW, AUDIO, INPUT and STATE are absent. SYSTEM ticket operations return
UNSUPPORTED. The 2 ms deadline is advisory; execution remains cooperative
and trusted. SYSTEM simulation-time validity is not set.

## Memory, resource discovery and packaging

SYSTEM reports limits and invocation/session IDs. MEMORY exposes one pool
(enumeration index 0, pool ID 1), FAST|MAPPABLE. Its capacity is
`212992 - align16(module_image_and_bss_bytes)`. It supports 16 live zeroed
allocations, alignment 1/2/4/8/16, checked synchronous copies and direct native
mapping leases. Free while mapped is BUSY. Unmap the exact pointer. Successful
module replacement invalidates handles; rejected updates retain allocations.
Leases may persist across RUN calls. They are ARM pointers, never Z80 addresses.

After MBSTART, check B107 bit 6 before command 19: ACL1 at DOCK 8000 contains
LE32 descriptor version/size at 4/8, file and arena capacities at 12/16,
legacy input/output/palette lengths at 20/24/28, ACX version at 32, interface
mask at 36 and advisory slice at 40. Bit 7 gates command 20 (MEM1 pool report).
Use the standard request/ACK handshake and respect output ownership. These
descriptors do not replace native queries for optional STORAGE/MODULE_PUSH.

In the fork, `tools/extended/package.py module.elf module.apc --extended`
supports the 32 KiB envelope. `--memory` adds required 0x100 and 0x200 bits;
older firmware then rejects the requirement before execution. Optional MEMORY
users may query and fall back. `package.wrap` supports a DCK binding hash;
preserve required pairing. Historical `tools/module_v2.py` and `algorithm.py`
are the 16 KiB v2.1 workflow, not interchangeable larger-file packers.

## Three presentation routes

1. Legacy command 11: runtime compiles the module frame; 3 or 9/10 publish.
   Preserve its existing saved-SP/clipping contract and client.
2. Optional generic presenter: probe 21 (GPC1 at B130), configure 22 with
   an 80-byte PPD1 record at B200, prepare with 9, begin with 23. Execute each
   GP01 page and ACK with 24 using generation/page copied from B136/B138 to
   B116/B118. ACK the LAST page too; 25 aborts. Do not mutate/reuse the frame
   while active. See the [wire guide](https://github.com/jon0x0/2068PicoCart/blob/feature/loadable-accelerator-abi2/docs/presenter-mailbox.md).
3. Optional native MODULE_PUSH: query private ID 0x50555348, major 1. During
   RUN, submit an immutable arena code buffer of 8–16,368 bytes. Code begins
   with DI and ends with `LD SP,(saved_sp); JP saved_sp+2`; saved_sp must be
   HOME C000–DFFE. The body is trusted Z80 code, not validated or sandboxed.
   Use input 12 then unpublished RUN 13. Command 26 copies the batch to DOCK
   0000 and publishes MP01 at B130. Execute with the supplied HOME trampoline;
   copy the LE32 token B136–B139 to B116–B119, then ACK 27. Command 28 aborts.
   No further RUN or code-buffer reuse until matching ACK/abort. Republish 26
   does not advance. Status exposes pending/completed/aborted tokens.

Generic presentation accepts up to four planes, 12,288 source bytes, code
pages up to 16,368 bytes, linear or TS bitmap layouts and HOME 4000–7FFF
destinations. It is a mailbox protocol, not ACX VIDEO. No route gives PicoCart
DMA into HOME; the Z80 executes the writes. Do not apply the legacy overlap
pipeline blindly to an extension that locks the frame/module until ACK.

## STORAGE v1 and USB reload

Query ID 4, major 1. It supplies limits, claim/release, list/stat, open,
read/write, flush and close. Limits: one logical file, 512-byte transfers,
95-character paths, 256 directory records. Files and guest formats remain
application policy; there is no guest-specific disk controller in this API.

Claim READ, optionally WRITE, after USB eject/disconnect. Mounted-PC ownership
returns BUSY. A native lease excludes MSC traffic and loader rescans. Handle
short counts, EOF (OK with zero bytes), RANGE, STALE and disk-full NO_SPACE.
CREATE is exclusive and does not truncate. Writes may overwrite or append,
not create holes. No delete/rename/mkdir service exists. Flush/close/release
durability and flash latency matter; bounded byte count is not real-time I/O.
The v2.9 implementation retains a FIL/cache while leased, remounts lazily after
LIST/STAT, and synchronizes writes before returning. Replacement releases
storage and invalidates handles.

The merged USB fix fingerprints complete root DCK/BIN/ROM candidates, detects
same-size/date overwrites and refreshes next-boot staging after scans. APCs and
subdirectory media are not boot candidates. It does not hot-swap the running
bus image; use next startup or explicit menu selection. Copy matching pairs
and eject normally. Firmware is installed through RP2350 BOOTSEL, not copied
onto the normal PICOCART volume.

## Build and verify

The fork's [current build guide](https://github.com/jon0x0/2068PicoCart/blob/feature/loadable-accelerator-abi2/docs/accelerator-current.md)
documents SDK/toolchain setup. `tools/build_picocart_runtime.sh` builds the
extended baseline; `tools/build_extended_runtime.sh` enables I/O/presentation,
with `--cpu` explicitly enabling the resident CPU experiment. No built-in
cartridge is the default. Build profiles have separate experimental UF2 names.

Run `tests/run.sh` and `tests/run_extended.sh` with PICO_SDK_PATH. Verify the
exact ELF/UF2 and module/client pairing, old-module compatibility, upload
rejection, leases and ACK ownership. ARM/Z80 emulation and hardware tests are
separate evidence. The legacy browser simulator does not automatically test
new storage, discovery or module-PUSH paths. Do not infer hardware endurance,
USB concurrency or interrupt-inclusive stack safety from a native test pass.
