# KALI 2.23.0-beta.2 — test status and limits

This is an early public prerelease. **The preset editor is experimental and not ready for prime time.** Keep independent backups and test one slot before a whole bank. The exact beta.2 firmware installed during the October 7–10 session is included, rather than a new firmware build.

## Confirmed on one module

- Stable editor connection and working virtual OLED after replacing a USB cable.
- Passive capture: 60 complete screen frames in 10 seconds, about 6 fps, with zero CRC/assembly errors.
- Read Current Sound and live preview for a few LFO and DSP controls.
- One explicit preset save, power-cycle, recall and readback retained edited values.

The hardware revision, installed bootloader revision, exact slot and parameter names were not recorded. These observations do not establish compatibility with every module or every parameter.

## Still needs tester coverage

- First upgrade from public 2.x, old preset/settings migration and rollback.
- Full bank backup/restore, empty-slot handling and all slot indices.
- All LFO/DSP parameters, macro routes/curves, globals and legacy imports.
- Preview without save followed by power-cycle, undo/redo and disconnect recovery.
- Remote encoder controls, MIDI-assisted updating, heavy MIDI/clock traffic and extended audio/display use.
- Browser programming on each host OS. Desktop packages were built and smoke-tested on Apple Silicon macOS only; they are not notarized.

## Known limits

- Reverb return and spectral blur are disabled in this build, although controls may be visible. Reverse currently maps to the basic DSP engine.
- USB mass-storage drag-and-drop updating is unfinished and is not supported by this beta.
- The editor requires the beta's protocol v2; it cannot read/back up the older public firmware.
- Save Bank writes populated entries only; empty entries do not erase existing device slots. Globals require a separate save.
- Physical knob positions affect the sound. Stored knob snapshots are soft-takeover references; a preset is not a guaranteed reproduction of every physical panel setting.
- Macro-controlled parameter values in Read Current Sound can differ from the stored base values after turning knobs. Compare saved slots for persistence tests.
- Editor descriptions and Easy Mode checkboxes are file metadata, not fields carried by the hardware preset payload. Binary/hardware reads cannot preserve that metadata.
- The test presets passed JSON/binary/SysEx checks. They have not been auditioned as a factory sound bank.
- Firmware SRAM use is 505,800 / 524,288 bytes (96.47%); performance and long-running stability still need hardware testing.

## Changes since the public release

Flanger/phaser modes and preset macro routing extend the earlier firmware work. The beta adds the native USB editor connection, protocol v2 data transfers with CRC and verified-save replies, separate RAM preview, bank/global operations, OLED mirroring and remote controls. Firmware is stored in QSPI and copied to SRAM for execution using the official bootloader. Easy Mode and main preset storage already existed before this beta.

Please report a reproducible issue at [joemisra/kali](https://github.com/joemisra/kali/issues), including the build label, host OS, module revision if known, actions, expected/actual result, Live Preview/Mirror Screen state, and any relevant logs or exported bank.
