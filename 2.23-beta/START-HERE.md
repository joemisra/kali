# KALI 2.23.0-beta.3 — start here

This is an early public beta for people who want to help test. The firmware includes new DSP modes and preset macros. The optional preset editor adds USB editing, bank files and a live mirror of the OLED. **The preset editor is experimental and is not ready for prime time.** You can update and use the firmware without installing it.

Basic reads, a few LFO/DSP previews, one preset save/power-cycle/recall, and a stable screen connection have been confirmed on one module. Full bank restore, all parameters/macros, migration from 2.x, installation on other modules, rollback and extended audio tests remain unqualified. Keep your original firmware and record important settings before starting. The beta editor cannot back up the older public firmware.

This beta adds rotary controls, macro range arcs, live/offline LFO scopes and an experimental 2 kHz firmware update rate. Initial development-build CPU measurements peaked at about 83%; heavy presets and long-running stability need testing. Read [KNOWN-ISSUES.md](KNOWN-ISSUES.md) before updating. The release binary is a version-updated rebuild, not the exact hardware-tested development artifact.

## 1. Download and get ready

1. Download **KALI-2.23.0-beta.3-Test-Pack.zip** from the [GitHub prerelease](https://github.com/joemisra/kali/releases/tag/v2.23.0-beta.3). Extract the ZIP completely. Open **START-HERE.html** for this guide in your browser.
2. Have a USB **data** cable that fits firmly. A poor cable caused intermittent connections during our initial testing. Connect directly to your computer for the first attempt.
3. Locate the small **BOOT** and **RESET** buttons on the Daisy board. These instructions refer to the Daisy buttons, not KALI's front-panel controls. Keep the module powered normally while programming. Keep USB and power connected during writes.
4. Close the preset editor, DAW, Max, MIDI utilities and other programming tabs. Use one programming application at a time.
5. Open the [official Daisy Programmer](https://flash.daisy.audio/) in desktop Chrome or Edge. Allow USB access when prompted. Safari and Firefox do not provide the WebUSB workflow used here. On Windows, a USB driver setup may be needed; the programmer's Getting Started page links to the current Windows instructions.

The firmware and recovery files work independently of the desktop apps. The supplied desktop apps are **macOS Apple Silicon only**, ad-hoc signed and **not notarized**. Intel Mac, Windows and Linux desktop packages are not supplied in this release. The browser update route is documented from Electrosmith's procedure but has not been bench-tested end to end for this pack.

## 2. Choose your starting point

- **Running public v2.22 or an older 2.x release, or unsure:** install the official v6.4 bootloader below, then install the beta firmware. This replaces the old internal-flash firmware. It does not constitute a verified preset/settings migration.
- **Already running this BOOT_SRAM beta with the official v6.4 bootloader:** skip section 3 and go to section 4. You do not need to reinstall the bootloader for normal beta updates.

## 3. Install the bootloader once

The bootloader is a small program that installs and starts the larger beta firmware. This release uses the official **v6.4, built-in USB, 2000 ms timeout** variant.

1. With USB connected, **hold BOOT** on the Daisy.
2. While continuing to hold BOOT, **press and release RESET**.
3. **Release BOOT**. You are now in the STM32 factory programming mode (ROM DFU). The screen may be blank; a breathing LED is not required in this mode.
4. In the Daisy Programmer, select the **Bootloader** tab.
5. Select **v6.4**. The page may default to **v5.4**: change it. Choose the ordinary v6.4 entry with **Built-in** USB and **2000ms** timeout, rather than the external-USB or short-timeout entries.
6. Click **Flash**, choose **DFU in FS Mode** / the STM32 DFU device in the USB chooser, and connect. Wait for the programmer to report success. If no DFU device appears, repeat steps 1–3 and check the cable.
7. Continue to section 4. Installing the bootloader alone does not install KALI.

The exact official image is also included at `bootloader/dsy_bootloader_v6_4-intdfu-2000ms.bin`. For a pinned-file installation or if the browser's version choices change, use the supplied updater or the command-line steps in **ADVANCED-UPDATING.md**. Do not guess a different variant.

## 4. Install the beta firmware

This step uses a different button sequence. **Do not hold BOOT while pressing RESET here.**

1. **Press and release RESET alone** on the Daisy.
2. Watch for its LED to slowly brighten and dim (the breathing pattern). During that roughly two-second window, **tap BOOT alone**. The breathing should continue while the bootloader waits for programming. If you miss the window, repeat RESET, then tap BOOT.
3. In the Daisy Programmer, select **File Upload**. Choose **firmware/Kali-2.23.0-beta.3.bin** from the extracted pack. Do not choose the bootloader or rollback file.
4. Click **Flash**. In the device chooser select **Daisy Bootloader**, then connect. If you see only **DFU in FS Mode**, cancel: you are in the factory mode from section 3. Repeat RESET alone, then BOOT alone, and try again.
5. Wait for success, then **press and release RESET alone**. KALI should start. Do not hold BOOT during normal startup.
6. Check audio at a moderate level, then power-cycle normally and confirm KALI starts again. Record any changed settings or missing presets rather than assuming they were migrated correctly.

For future beta firmware updates, repeat this section. Dragging a file onto a USB disk is **not** implemented. Firmware is stored in QSPI flash, then copied into SRAM to run; this is not a QSPI-executed build.

## 5. Optional: try the experimental editor

1. On an Apple Silicon Mac, download **KALI-Preset-Editor-2.23.0-beta.3-macOS-arm64.dmg** from the same release, open it and copy the app into Applications. For a trusted download blocked as an unidentified developer, use macOS System Settings → Privacy & Security → Open Anyway if offered. If macOS instead reports malware, stop and report the message. The updater app is optional; browser updating does not require either app.
2. Close the web programmer tab and open **KALI Preset Editor**. Connect USB and select KALI's input and output, normally **Daisy Seed Built In**. Some systems use another Daisy Seed MIDI label; choose the matching input/output pair.
3. Click **Connect**, then **Read Current Sound**. The virtual OLED should update while **Mirror Screen** is enabled. Physical changes appear on the mirror; read the current sound again to refresh the editable values.
4. Click **Read Bank**, select **Bank** file format and **Save As** to back up the beta's current slots and globals. Keep that file separate from the generated test bank.
5. Turn **Live Preview off** before opening `test-presets/KALI-Beta-Test-Bank.kali`. Opening replaces the editor document. Click **Read Globals** to keep your module's own clock/gain/global settings in that document.
6. Select **T02 Sine Choir**, then click **Preview in RAM**. This auditions the preset without saving it. Live Preview sends edits automatically when enabled. Physical time, cutoff, feedback and mix controls still affect the sound.
7. To test persistence, choose a populated slot whose existing hardware contents you are happy to replace, click **Save to Hardware Slot**, and wait for the verified-save message. Power-cycle, recall that slot on KALI and use **Read Slot** to check it.

**Save Bank to Hardware overwrites every populated slot. Empty editor entries leave existing hardware slots untouched; they do not erase them.** Globals have a separate save action. Do not use the generated bank as a backup of your existing presets. The pack includes 24 starting points, individual JSON/binary presets, a legacy import sample and a detailed test guide in `test-presets/README.md`. These sounds are generated test fixtures, not a finished or fully auditioned factory bank.

## If something goes wrong

- **Nothing in the USB chooser:** check power, use a known data cable, try a direct port, close competing apps/tabs, and repeat the correct button sequence. Windows may need the USB driver setup linked from the official programmer.
- **Only DFU in FS Mode appears when uploading KALI:** use RESET alone followed by BOOT alone during breathing. The beta application needs **Daisy Bootloader** mode.
- **Firmware upload fails or the display stays blank:** keep the files and error text. Try entering Daisy Bootloader mode again and repeat the app upload. After a successful write, press RESET alone. The factory ROM loader remains accessible with BOOT held during RESET for bootloader reinstallation or rollback.
- **Editor says no response, disconnects, or stops mirroring:** close the programmer, DAW and other MIDI apps, check the data cable, select both ports, reconnect, then read again. Firmware needs to be running, not in a DFU mode. Do not keep clicking Save when the connection is uncertain.
- **Need the old version back:** follow `ROLLBACK.md`. This uses the original v2.22 image in factory ROM mode. It replaces the Daisy bootloader. Preset/settings behavior across rollback is not yet qualified.

## Help us test

Start with normal startup/audio, one RAM preview, one explicitly saved slot and power-cycle recall. Then try bank files, macros, the virtual display and your normal MIDI/clock setup. See **KNOWN-ISSUES.md** for the limits of this release.

Report problems at [joemisra/kali Issues](https://github.com/joemisra/kali/issues) with **2.23.0-beta.3**, your module/board revision if known, computer OS, USB/MIDI port names, the exact steps, expected and actual result, and whether Live Preview/Mirror Screen were enabled. Attach the error log and a relevant bank file if you are comfortable sharing it. Include the firmware checksum from `CHECKSUMS.sha256` if asked.

The procedures above were checked against the [current Electrosmith programmer](https://flash.daisy.audio/) and [official bootloader documentation](https://github.com/daisyaudio/DaisyBootloader). Both distinguish factory ROM programming from Daisy bootloader programming.
