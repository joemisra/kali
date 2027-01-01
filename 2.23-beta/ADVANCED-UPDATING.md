# Alternative update paths — KALI 2.23.0-beta.6

Use START-HERE first. These are alternatives for testers comfortable with Terminal or the supplied macOS updater. No developer toolchain is needed to use the firmware.

## macOS updater app

The optional Apple Silicon DMG is ad-hoc signed and not notarized. It requires **dfu-util** separately. On a Mac with Homebrew installed, use `brew install dfu-util`. Launch the updater from Terminal with `PATH="/opt/homebrew/bin:/usr/local/bin:$PATH" "/Applications/KALI Firmware Updater.app/Contents/MacOS/KALI Firmware Updater"` so Homebrew tools are visible. Finder-launched apps may not inherit that PATH.

Follow [Start here](START-HERE.md) for the two update paths.

## Browser update

This alternative has not been tested end to end with beta.6. Follow the precautions in [Start here](START-HERE.md), close the updater and use the [Daisy Programmer](https://flash.daisy.audio/) in desktop Chrome or Edge. Stop if the expected device or variant is missing.

1. **Only for the first upgrade from v2.22**, hold BOOT, press and release RESET, then release BOOT. In the Bootloader tab select v6.4, built-in USB, 2000 ms. Click Flash, choose the STM32 **DFU in FS Mode** device and wait for success. Skip this step if already using the v6.4 bootloader.
2. Press and release RESET alone, then tap BOOT alone while the LED breathes. Choose File Upload and select `firmware/Kali-2.23.0-beta.6.bin`. Click Flash and select **Daisy Bootloader**. If only the factory DFU device appears, cancel and repeat the button sequence for this step.
3. Wait for success. Press RESET alone and check the startup version.

## Direct dfu-util

Run commands from the extracted test-pack root. The examples show the two memory destinations explicitly. `dfu-util -l` is a read-only way to inspect the current device.

Install the official bootloader only in factory ROM DFU (hold BOOT, RESET, release BOOT):

```sh
dfu-util -a 0 -s 0x08000000:leave -D bootloader/dsy_bootloader_v6_4-intdfu-2000ms.bin -d ,0483:df11
```

Install the beta only in Daisy DFU (RESET alone, then tap BOOT while breathing):

```sh
dfu-util -a 0 -s 0x90040000:force:leave -D firmware/Kali-2.23.0-beta.6.bin -d ,0483:df11
```

Wait for completion, then RESET alone. A wrong DFU mode is not fixed by changing the destination address. Re-enter the appropriate mode instead. Rollback uses the separate instructions in ROLLBACK.md.

## Checksums

On macOS, from the pack root: `shasum -a 256 -c CHECKSUMS.sha256`. On Linux: `sha256sum -c CHECKSUMS.sha256`. Both commands check all listed files.
