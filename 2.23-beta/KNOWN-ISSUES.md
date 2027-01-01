# What to watch for · 2.23.0-beta.6

This is a listening and compatibility beta. Keep a backup and test one spare slot before writing a bank.

## CV and clocks

- Polarity and attenuation now affect the excursion around zero before offset and clipping. Check levels before reconnecting pitch, gain or other sensitive destinations. The scope shows commands sent towards the DAC. A moving trace cannot confirm a moving jack voltage.
- **Four outputs have occasionally frozen together** on earlier builds (1L, 2L, 3L and 1R). The cause remains unconfirmed. If it happens, record the SPI2 frame, error, timeout, restart and age readings and check 2R/3R. Isolate the patch before trying **Restart external CV** once. This restarts the transfer and can jump the outputs. Tell us whether it helped.
- The six LFOs use the left base clock. Test long divisions, short gates, one-shot envelopes and retriggers in your own patch. AM behavior is incomplete. Offline scopes cannot reproduce external gates, physical knob motion or every random sequence.

## Sound and storage

- Mode 14 is Fluid. Older editors could show the wrong name. Use the matching editor. Earlier modulation presets can sound different at identical stored values. Time knobs can still change clocks. Reverse uses the basic engine. Spectral Blur and the reverb return are disabled.
- The supplied presets are generated starting points. Their transfer format was checked on a computer. They still need listening tests. Opening files or reading from hardware can replace editor work. Save a copy first. Live Preview can change the running sound immediately.
- Migration from v2.22, complete bank restoration, rollback, extended stress, and other hardware revisions need more testing. [Rollback](ROLLBACK.md) replaces firmware and cannot recover lost presets.

## Test coverage

The exact release image was sent to one KALI using MIDI-assisted USB DFU and the module reported beta.6. Focused ES-9 checks cover stereo audio. Earlier development builds provided the physical CV, gate and longer soak evidence. Those checks have not all been repeated on beta.6. Report glitches with the callback load and skipped-write counters if possible.

The bundled apps target Apple Silicon macOS only and are unnotarized. The updater includes the firmware but needs dfu-util installed separately. The browser recovery route has not been tested with this pack. [Return to the guide](START-HERE.md).
