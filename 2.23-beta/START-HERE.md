# KALI · New Year’s Eve beta

**2.23.0-beta.6 · December 31, 2026**

This beta brings more predictable Chorus, Flanger, Phaser and Fluid controls, corrected CV polarity and attenuation, and a fix for squares turning into narrow pulses after Clocks. The editor groups LFO, DSP, Macros and Details into tabs and shows the mapped effect values.

## Which update do I need?

**v2.22 → beta.6 takes two writes.** First install the Daisy bootloader, then switch USB modes and install KALI. If you already run a BOOT_SRAM beta with Daisy v6.4, install only the KALI app. If unsure, check the startup version and ask before writing.

[Browser update](ADVANCED-UPDATING.md#browser-update) · [Mac updater](#install-the-firmware) · [“Incompatible binary” help](ADVANCED-UPDATING.md#incompatible-binary)

Use the [complete test pack](https://github.com/joemisra/kali/releases/download/v2.23.0-beta.6/KALI-2.23.0-beta.6-Test-Pack.zip). The GitHub source code archives do not contain the installer kit.

## Before you update

1. Extract the entire ZIP. Read [Known issues](KNOWN-ISSUES.md) and keep the [rollback guide](ROLLBACK.md) handy. **Old patches can produce different voltages and sounds.** Disconnect sensitive CV destinations and mute monitoring.
2. Record important settings. On a compatible beta, use the editor with Live Preview off, **Read Bank**, then **Read Globals**. Choose Bank under Load/Save, save a copy and reopen it to check it. The editor cannot back up public v2.22. Photograph settings on that version. Postpone testing if you cannot risk losing a patch.
3. Unplug SYNC and FREEZE before resets. Both high at startup can reset settings. Keep KALI powered normally and use a direct USB data cable. Close the editor, DAW and any other MIDI clients before updating.
4. **Mac updater only.** On an Apple Silicon Mac, copy both apps from the **Mac** disk images into Applications. These test apps are ad-hoc signed and unnotarized. If a trusted copy is blocked as unidentified, use Privacy & Security → Open Anyway if offered. Stop if macOS warns of malware. The updater also needs **dfu-util**. With Homebrew, run `brew install dfu-util`. See [alternative update methods](ADVANCED-UPDATING.md) for browser or Terminal instructions.

## Install the firmware

Use the small BOOT and RESET buttons on the Daisy board. If uncertain which firmware or bootloader is installed, check with the sender before proceeding. Keep power and USB connected until each write finishes.

**Already on a BOOT_SRAM beta with Daisy v6.4**

1. Open KALI Firmware Updater. Click **Use included** and confirm `Kali-2.23.0-beta.6.bin`.
2. Select **Daisy Seed Built In** for both MIDI ports. Click **Check connection**, then **Update Firmware**. Leave the manual checkbox clear. Wait for success in the log.
3. If automatic entry fails, wait for the updater to stop. Follow “Manual app update” below. Leave the bootloader alone.

**Coming from public v2.22**

1. This one-time step replaces the internal application. Hold **BOOT**, press and release **RESET**, then release **BOOT**. This enters factory ROM DFU.
2. In the updater expand **Bootloader Update** and click **Flash Bootloader (v6.4)**. Wait for success. Continue with the manual app update.

**Manual app update**

Press and release **RESET** alone. Tap **BOOT** alone while the LED breathes during the first two seconds. In the updater select **Use included**, check **Already in Daisy Bootloader mode**, then **Update Firmware**. Wait for success. If the device is missing, check the cable and button sequence. Stop after repeated failures and send the log.

**After either route** press RESET alone and allow the module to start. Quit the updater. Connect the editor to both Daisy MIDI ports and confirm **2.23.0-beta.6**. Try **Read Current Sound**. Check settings and signal levels before reconnecting your patch.

## First session · try a sound without saving

Keep Live Preview off. Open `test-presets/KALI-Beta-Test-Bank.kali` in Bank mode. Choose one populated slot and click **Preview in RAM**. This immediately changes the running sound. Recall your original slot to return to it. Back up any unsaved edits first.

- **T02 Sine Choir** — compare the six rates. Try a denominator of 128 on one channel.
- **T06 Gate Garden** — after boot, connect gates to SYNC and FREEZE. Their usual sync and freeze functions remain active. Try changing polarity, offset and attenuation on one envelope. Compare the jack with the live scope.
- **T10–T12** — try a bright loop at low monitoring level, Cutoff open, main Mix wet and Feedback low. Use these approximate physical knob percentages with no custom macro assignments.

| Preset | Meta 1 | Meta 2 | Time L | Time R | Listen for |
|---|---:|---:|---:|---:|---|
| T10 Chorus | 35 | 40 | 60 | 80 | A moving stereo double |
| T11 Flanger | 30 | 70 | 60 | 55 | A resonant comb sweep |
| T12 Phaser | 35 | 65 | 60 | 40 | Moving notches on each side |

Meta 1 and 2 control rate and depth. Time L sets the internal blend and Time R sets Chorus width or Flanger/Phaser feedback. The knobs can override saved values. Read Current Sound to inspect the active settings after saving any local edits.

- **T20 Fluid** — select Prec, set Time L halfway and Time R near one quarter. Try P1–P4 at **35, 40, 50, 25**. Raise Coupling to hear more pitch motion. Longer delay ranges take time to answer.

Unplug both gate inputs again before restarting KALI. **Save Bank to Hardware overwrites all 24 populated positions** in this test bank. Empty entries are skipped. Globals save separately. For an optional persistence test, back up a spare slot, save only that slot, then recall it after a power cycle and compare with Read Slot.

## Tell us what you hear

Send the person who gave you the beta your previous firmware, Mac and OS, preset file or slot, knob positions, patch connections, steps, expected result and actual result. Include a short recording or screenshot if useful. For update problems, include the updater log.
