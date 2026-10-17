# KALI beta test presets

24 generated starting points for the beta.3 firmware. These have passed file and SysEx validation; they still need listening and hardware testing. Each name starts with its intended bank slot. Slots 8, 16, 26, 27, 28, 29, 30, 31 are intentionally empty.

## First session

1. With your existing bank loaded from hardware using **Read Bank**, save a backup file. Keep that file separate from this test bank.
2. Turn **Live Preview off**, then open **KALI-Beta-Test-Bank.kali** in the editor. Opening replaces the editor document. With Live Preview on, opening or editing can send a preview automatically.
3. Use **Read Globals** to retain your device's global settings before saving a working copy. This bank contains default globals, not your personal clock, gain or reverb settings.
4. Choose T02 Sine Choir, enable Live Preview, and try it with an input signal. Start with moderate physical feedback and mix. Delay time, cutoff, feedback and mix still depend on physical controls; stored knob snapshots are references for soft takeover, not guaranteed fixed sound settings.
5. For a first persistent test, choose a populated test-bank slot whose corresponding hardware slot you are happy to overwrite, change the preset name or a visible parameter, use **Save to Hardware Slot**, wait for its success acknowledgement, then **Read Slot** and compare. Back up its existing hardware contents first.
6. Power-cycle, recall the saved slot on KALI, and read it back. Check the name, all six LFO rows, DSP P1–P4 and macro routes. Active-sound reads can differ after turning macro knobs because macros update their target parameters.

## Bank and file checks

- **Save File / reopen:** Keep this bank in bank format. Edit one value and name, save under a new filename, reopen and check that all 32 positions and the empty entries survived.
- **Read Bank:** This replaces the editor bank with the actual hardware contents. Save your edited test bank to disk first.
- **Save Bank:** Writes all 24 populated positions, overwriting those hardware slots. Use only after the backup. Empty entries are skipped; they do **not** erase hardware presets. Globals require the separate **Save Globals** action.
- **End slots:** Compare slot 1 and slot 32 independently, using T32's DSP values 11/22/33/44 and six distinct LFO rows to spot indexing or partial-load problems.
- **Individual JSON versus binary:** The two singles directories contain equivalent hardware payloads. Open each version of the same preset and compare. Single files import into editor slot 1, regardless of the slot prefix in their name. JSON retains editor descriptions; binary and hardware reads do not. Save to a chosen hardware slot explicitly.
- **Legacy import:** Open legacy-import/T01-Init-v1.kali and compare its LFO and DSP values with T01's current-format single. Its absent macros should become three unmapped defaults. This checks legacy import only; it does not establish compatibility with every historical bank or firmware upgrade.
- **Macros:** T22–T25 cover linear, logarithmic, exponential and S-curve responses. Their three routes follow Meta 1, Meta 2 and LFO Rate. T25 has a reversed depth range (75 to 25). Check that routes, endpoints and curve selections survive save, power-cycle recall and rereading the saved slot.
- **Gate Garden:** T06 requires gates on inputs 1 and 2. Silence or still envelopes without gates is not a load failure.

## Preset map

| Slot | Name | Focus | Starting point |
| --- | --- | --- | --- |
| 1 | T01 Init | Baseline | Default LFOs; linked delay baseline. |
| 2 | T02 Sine Choir | LFO | Six sine channels at different ratios. |
| 3 | T03 Phase Wheel | LFO | Six triangles separated by 60 degrees. |
| 4 | T04 Step Ladder | LFO | Sample-and-hold modes and pulse shapes. |
| 5 | T05 Random Walk | LFO | Random reset, random shape and jitter. |
| 6 | T06 Gate Garden | LFO | ADSR envelopes; gate inputs 1 and 2 required. |
| 7 | T07 Cross Flow | LFO | Cross-channel FM and AM with signed amounts. |
| 9 | T09 Reson Bells | DSP | Resonator: rate, depth, damp, mix. |
| 10 | T10 ChorusGlass | DSP | Chorus: rate, depth, mix, color. |
| 11 | T11 FlangeSweep | DSP | Flanger: rate, depth, mix, feedback. |
| 12 | T12 PhaserDrift | DSP | Phaser: rate, depth, mix, feedback. |
| 13 | T13 KnuthThread | DSP | Knuth: modulation, color and smoothing. |
| 14 | T14 Grain Cloud | DSP | Granular: modulation, neutral pitch, smooth. |
| 15 | T15 Octave Mist | DSP | Granular octave: a positive pitch setting. |
| 17 | T17 TextureWeav | DSP | Granular texture: gentle depth and blend. |
| 18 | T18 ShimmerHalo | DSP | Granular shimmer: moderate depth and blend. |
| 19 | T19 CrystalRain | DSP | Crystals: grain rate, size, color, edge. |
| 20 | T20 Fluid Pool | DSP | Fluid: flow, viscosity, coupling, turbulence. |
| 21 | T21 Soft Fold | Distortion | Wet-path fold distortion with reduced trim. |
| 22 | T22 MacroLinear | Macros | Linear routes: DSP P1, P2 and LFO1 attenuation. |
| 23 | T23 Macro Log | Macros | Log routes: grain P1, P4 and LFO2 adjust. |
| 24 | T24 Macro Exp | Macros | Exponential routes: fluid P1, P2, LFO3 phase. |
| 25 | T25 MacroSCurve | Macros | S-curve routes including a reversed depth range. |
| 32 | T32 End Marker | Sentinel | Last-slot marker with distinctive values on every row. |

Reverse and SpectralBlur are omitted: Reverse currently maps to the basic DSP engine, and SpectralBlur is disabled in this firmware build. The manifest records exact P1–P4 values and macro entries. A successful save/load test checks data persistence; auditioning the sounds and checking every parameter remain separate tasks.

Regenerate with:

```sh
node scripts/generate-beta-test-bank.cjs /absolute/output/directory
```
