# KALI 2.23.0-beta.3 — test status and limits

This is an experimental public prerelease. **The preset editor is experimental and not ready for prime time.** Back up your bank and test one slot before a whole-bank write. Stable v2.22 and the earlier beta.2 remain available.

## New in beta.3

- Compact rotary parameter controls with numeric entry; binary toggles and position markers for small discrete ranges.
- Macro assignment by selecting a source and clicking a parameter, with colored range arcs and reversible ranges. Existing three single-target macro entries are retained.
- Debug-only controls hidden by default, and numerator/denominator displayed as a fraction with timing explanations.
- Six selectable LFO scopes in hardware order, live output telemetry, selectable windows and fading trails. Aggregated windows show output ranges, not invented midpoint waveforms.
- Shared native C++ KALI oscillator engine for offline previews. Packaged editor includes the engine; no compiler is needed for the downloaded app.
- Phase Offset is now connected to the oscillator.
- Experimental 2 kHz LFO/CV-command cadence and gate-input polling, increased from 500 Hz; CPU callback-load and DAC diagnostics appear in the editor.
- Guard against overwriting the expansion DAC's DMA buffer while a transfer is active. Bank-save errors now identify the slot and preset.

## Hardware evidence and artifact identity

The preceding `2.23.0-beta.2-lfo-2k-dev` development binary was installed on one module through MIDI-assisted USB DFU. It reported 24-sample audio blocks at 48 kHz and advancing 500-microsecond scope updates. Thirty one-second readings showed 68.76–68.89% smoothed average callback load, a since-boot peak of 82.94%, zero measured over-budget callbacks and zero skipped/failed expansion DAC writes. These are callback occupancy measurements in one running configuration, not total CPU utilization or an all-preset stress test.

The beta.3 release firmware is a clean rebuild with the same 24-sample setting and updated release/version metadata. **The exact release binary has not been installed or hardware-qualified.** The tested development binary's SHA-256 is `7ac0c1afaaaffa7ddbea0bf1f5b9bf14ba7de2e51ddeaf0b1b26cd91b79a7afc`; the release binary's separate checksum is in VERSION.json and CHECKSUMS.sha256. No additional firmware processing changes were made during packaging.

Earlier beta testing confirmed a working OLED mirror, a few LFO/DSP live previews, and one slot save/power-cycle/recall/readback. Those observations are not blanket qualification of the new build. Hardware and bootloader revisions remain incompletely recorded.

## Highest-priority tester checks

- Heavy DSP presets, high FM, simultaneous OLED/live preview/MIDI clock, and long-running audio. CPU headroom is limited: the observed peak was already about 83%. Report growing over-budget or skipped-DAC counters and audible glitches.
- Physical CV and gate timing, narrow gate inputs, output skew, clock synchronization and waveform changes. Gate calculations in an audio loop do not imply hardware-timed GPIO edges.
- First upgrade from public 2.x, settings migration and rollback; full bank backup/restore and all slot indices.
- Every LFO/DSP parameter and macro route, persistence, preview without save, undo/redo, reconnect and dense MIDI traffic.
- Browser programming on each host OS. Desktop packages are Apple Silicon macOS only, ad-hoc signed and not notarized.

## Known limits

- The higher update rate preserves the legacy 64:1 oscillator timebase scaling to avoid accelerating ordinary patches. Some fixed per-update noise smoothing, FM interactions and block interpolation can change. This is not a completed timing redesign.
- All six firmware LFOs still use the left base clock. Several mode labels do not match DSP enum ordering. ADSR/one-shot/AM and some clock-event behaviors are unfinished. Large legacy denominator values do not behave like ordinary fractions.
- Offline scopes offer 48 kHz and explicitly labeled legacy 500 Hz processing; neither is a complete emulator of this 2 kHz firmware. External inputs, physical knob motion and hardware random sequences are not reproduced. Some visible controls are not implemented by the oscillator core.
- Live scopes show digital DAC command ranges, not measured voltages. Busy/error DAC writes can hold previous outputs; counters expose that condition. Binned scopes lose sample ordering within each bin.
- Reverb return and spectral blur are disabled; Reverse currently maps to the basic DSP engine.
- USB mass-storage drag-and-drop updating is unfinished. Use the documented updater or DFU procedure.
- Editor protocol v2 cannot back up the older public firmware. Save Bank writes populated entries only; empty entries do not erase device slots. Globals save separately.
- Physical knob positions and macros affect the running sound. Stored snapshots are soft-takeover references; compare saved slots for base-value persistence tests.
- Descriptions and Easy Mode checkboxes are file metadata and are not preserved by binary/hardware reads.
- The included 24 presets are structurally validated fixtures, not an auditioned factory sound bank.
- SRAM is nearly full (about 97%); see VERSION.json for the exact release build figures.

Please report issues at [joemisra/kali](https://github.com/joemisra/kali/issues), including build label, host OS, module revision if known, preset/bank, reproduction steps, Live Preview/Mirror Screen state, CPU/counter readings and expected versus actual behavior.
