# Install KALI 2.23.0-beta.6

[Start here](START-HERE.md) · [Incompatible binary](#incompatible-binary) · [Other errors](#other-errors) · [Mac updater](#macos-updater-app) · [Terminal](#direct-dfu-util)

Record settings first. The beta editor cannot back up v2.22. Mute monitoring, isolate CV, unplug SYNC and FREEZE, close MIDI apps and use a direct USB data cable. Keep power and USB connected while writing. Use the small buttons on the Daisy board.

## Browser update

Open the [Daisy Programmer](https://flash.daisy.audio/) in desktop Chrome or Edge. This browser procedure still needs end-to-end testing with beta.6. Stop if the expected device or bootloader variant is missing.

| Current setup | Start at |
|---|---|
| Public v2.22 | Step 1, then Step 2 |
| Daisy v6.4 already installed | Step 2 only |
| Unknown firmware or bootloader | Check the startup version and [ask for help](https://github.com/joemisra/kali/issues/new) before writing |

### Step 1 · Install the bootloader once

This replaces the old internal-flash application.

1. Hold **BOOT**, press and release **RESET**, then release **BOOT**.
2. Open the **Bootloader** tab. Select **v6.4**, **Built-in** USB and **2000 ms**.
3. Click **Flash** and choose **DFU in FS Mode** (STM32 factory DFU). Wait for success. The bootloader alone does not run KALI.

### Step 2 · Install the KALI application

1. Press and release **RESET alone**. During the two-second breathing LED window, **tap BOOT alone**. The LED should keep breathing.
2. Open **File Upload**. Select `firmware/Kali-2.23.0-beta.6.bin` from the extracted pack or the identical standalone BIN (140,184 bytes).
3. Click **Flash**. Choose **Daisy Bootloader**. If the chooser only offers **DFU in FS Mode**, cancel and repeat the button sequence in Step 2.
4. Wait for success. Press **RESET** alone and check for **2.23.0-beta.6** on startup.

## Incompatible binary

Read the second sentence of the error. It tells you which mode the programmer expects for the file you selected.

| What the Daisy Programmer says | What to do |
|---|---|
| “Try entering the Daisy bootloader” | For the beta.6 app, use Step 2. If still running v2.22, complete Step 1 first. |
| “Try entering the normal bootloader” | For the one-time bootloader install, use Step 1. For an intentional v2.22 downgrade, follow [Rollback](ROLLBACK.md). **If you selected the beta.6 app, stop.** Verify the filename and size. Do not force it into factory DFU. |

## Other errors

- **No USB device or “No DFU capable USB device available”** — check the data cable, close other USB tools and repeat the correct button sequence. Check the programmer’s Windows driver guidance if applicable.
- **Device busy or access denied** — close competing apps and browser tabs. Check USB permissions before retrying.
- **No MIDI response** — a board waiting in DFU will not appear as running KALI. For an installed v6.4 bootloader, use Step 2 or the Mac updater’s manual Daisy mode. On v2.22 start with Step 1.
- **“Expected a BOOT_SRAM beta image” or invalid file** — extract the ZIP. Choose the KALI application BIN from the firmware folder. The bootloader and rollback files serve separate purposes.
- **Transfer failed or version unchanged** — wait for the transfer to stop. Keep the log. Avoid switching modes at random or changing the destination address.

[Send a report](https://github.com/joemisra/kali/issues/new) with the full error, previous firmware, selected filename, USB device name, operating system and browser. Include a screenshot or the updater’s **Copy log** output.

## macOS updater app

The optional Apple Silicon DMG is ad-hoc signed and not notarized. It requires **dfu-util** separately. On a Mac with Homebrew installed, use `brew install dfu-util`. Launch the updater from Terminal with `PATH="/opt/homebrew/bin:/usr/local/bin:$PATH" "/Applications/KALI Firmware Updater.app/Contents/MacOS/KALI Firmware Updater"` so Homebrew tools are visible. Finder-launched apps may not inherit that PATH.

Follow [Start here](START-HERE.md) for the two update paths.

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
