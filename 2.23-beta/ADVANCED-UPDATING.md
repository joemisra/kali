# Alternative update paths — KALI 2.23.0-beta.2

Use START-HERE first. These are alternatives for testers comfortable with Terminal or the supplied macOS updater. No developer toolchain is needed to use the firmware.

## macOS updater app

The optional Apple Silicon DMG is ad-hoc signed and not notarized. It requires **dfu-util** separately. On a Mac with Homebrew installed, use `brew install dfu-util`. Launch the updater from Terminal with `PATH="/opt/homebrew/bin:/usr/local/bin:$PATH" "/Applications/KALI Firmware Updater.app/Contents/MacOS/KALI Firmware Updater"` so Homebrew tools are visible. Finder-launched apps may not inherit that PATH.

For first upgrade, keep the module powered and USB connected. Hold BOOT, press/release RESET, release BOOT. Expand **Bootloader Update** and click **Flash Bootloader (v6.4)**. Wait for success. Then press/release RESET alone and tap BOOT alone during the breathing window. Browse to the pack's `firmware/Kali-2.23.0-beta.2.bin`, check **Device is already in DFU (skip MIDI reset)** and click **Update Firmware**. Wait for success, then RESET alone.

For later beta updates, close the editor first. You can use manual Daisy DFU as above, or choose both MIDI ports and use the running firmware's MIDI reset. MIDI-assisted updating has not yet been qualified end to end on this beta. Do not reinstall the bootloader for routine updates.

## Direct dfu-util

Run commands from the extracted test-pack root. The examples show the two memory destinations explicitly. `dfu-util -l` is a read-only way to inspect the current device.

Install the official bootloader only in factory ROM DFU (hold BOOT, RESET, release BOOT):

```sh
dfu-util -a 0 -s 0x08000000:leave -D bootloader/dsy_bootloader_v6_4-intdfu-2000ms.bin -d ,0483:df11
```

Install the beta only in Daisy DFU (RESET alone, then tap BOOT while breathing):

```sh
dfu-util -a 0 -s 0x90040000:force:leave -D firmware/Kali-2.23.0-beta.2.bin -d ,0483:df11
```

Wait for completion, then RESET alone. A wrong DFU mode is not fixed by changing the destination address. Re-enter the appropriate mode instead. Rollback uses the separate instructions in ROLLBACK.md.

## Checksums

On macOS, from the pack root: `shasum -a 256 -c CHECKSUMS.sha256`. On Linux: `sha256sum -c CHECKSUMS.sha256`. Both commands check all listed files. GitHub also hosts an outer checksum file covering the downloadable assets.
