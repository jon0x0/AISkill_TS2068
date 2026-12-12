# ARM+TS2068 AI in-browser development emulator workflow

Download the [ARM+TS2068 AI in-browser development emulator and launch guide](https://jon0x0.github.io/ts2068/accelerator/picocart/simulator.html) and extract the simulator ZIP, which includes source, ELF/BIN firmware fixtures, generic Z80 client BIN/SYM and unbound APC examples. Use Linux or WSL, Python 3.9+, Git, Node 18+, Rust 1.88+ and a host C/linker toolchain.

1. Run `python3 tools/setup_simulator.py` to obtain the pinned picoem and TSRun checkouts and apply the bundled ARM instruction-support patch. Preserve dependency licenses and local changes.
2. Run `bash tools/build_cycle_runner.sh`, then `python3 emulator/simulator.py --fire` for Fireplace Sim or omit `--fire` for Terrain. On Windows, build in WSL and run the server with `--wsl --node "C:\path\to\node.exe"`.
3. Open `http://127.0.0.1:8069/` in the user's browser or the AI tool's browser window, click Start, exercise the relevant controls and capture the displayed result. The local workers must remain running; the GitHub page itself cannot run the Rust worker.
4. Use `--module build/my-module.apc` for a compatible unbound ABI-2 module and generic ECM client. Module payload starts at input byte one. Adapt the harness driver for custom packets, outputs or Z80 clients; changing an extension is not a conversion.
5. Run `python3 tests/test_simulator_http.py`. The worker checks both display planes byte-for-byte after Z80 execution. Validate custom client upload, ROM boot, restoration and AY register behavior with separate integration tests as needed.

The ARM worker loads deployed firmware, activates/relocates the module and executes the PUSH compiler. TSRun executes the HOME copy routine and cartridge-mapped drawing stream. Model clocks are 150 MHz ARM and 3.528 MHz Z80 with explicit overlap. Report first-fill and steady-state costs separately; distinguish ARM render, compile, Z80 transfer, modeled pipeline period and host display fps. The harness does not boot the whole dual-core board or Timex ROM, synthesize AY audio, or fully model bus/display/XIP contention. Treat its figures as estimates pending hardware validation.

Fire controls are Q/A select, O/P adjust, Space stoke, S sound metadata; scene is parameter six. The photo fixture uses the bounded runtime input service, driven by the host. This does not test the cartridge's Z80 uploader. The separate `tools/fire_preview.py` on port 8070 executes host C and approximates audio; use it for visual iteration, not ARM timing evidence.

The maintained [full guide and implementation](https://github.com/jon0x0/ts2068/tree/main/accelerator/picocart/source/emulator) records dependency revisions, protocol and limitations. The HTTP `/frame` endpoint accepts JSON keys 0–255 and quality 1–4; output is palette64 + bitmap6144 + attributes6144 + render-time-u32 with timing headers. For automation, keep requests serialized and avoid hidden extra frames advancing the simulation.

## Keyboard and interface reference

Document the controls alongside screenshots or a delivered demo. In the cycle browser, click Start to enable keys; Stop halts frame requests and clears keyboard input; Start resumes state. Window blur releases keyboard input. There is no reset button; restart the server for a fresh module state. H is not implemented by this function-level browser.

| Application | Keyboard |
| --- | --- |
| Fire | Q previous parameter, A next (wrap); O decrease / P increase; hold for numbers, tap for scenes; Space stoke without revealing the overlay; S cycle Off / Ember pops / Crackle + pops |
| Fire arrows | Left/Right = O/P; Up = A (next parameter), Down = Q (previous), following shared joystick bits |
| Terrain | O/P or Left/Right bank and turn; Q or Down pitch up; A or Up pitch down; Space adds throttle |

Fire bars are Draft (default +0.5, range −2..2), Fuel (1, 0..2), Air (1, 0..2), Turbulence (4, 0..8), Speed (2×, 0.5..4×), Scene (Standard → Original castle → Generated castle → Stone/snow → Festive). Draft starts selected. Labels/values and six bars hide after three seconds without adjustment; S shows a message for about 2.5 seconds. Sound starts off. The cycle browser does not synthesize AY audio.

The interface offers Start/Stop, stock-module selector (Fast=4, Detail=3, Pattern=1, Fast compatibility=2; hidden for Fire), loaded-module identification, pixel display, and separate RP render / compile / Z80 milliseconds, modeled fps and host fps. Module selection reloads on the next request; a custom `--module` keeps its APC fixed. The first browser gamepad uses stick/D-pad directions and buttons 0–7 as stoke/throttle; mappings vary.

The desktop Fire page on 8070 instead exposes five sliders, Scene, Stoke, Pause/Resume and Sound. Its shortcuts are Space/S, not Q/A/O/P or arrows; its audio is approximate. The real cartridge uses Q/A/O/P, Space/S and H to return to BASIC, with AY audio. Do not advertise browser-only buttons as cartridge keys. See the [complete controls reference](https://jon0x0.github.io/ts2068/accelerator/picocart/simulator.html#keyboard-and-browser-interface).
