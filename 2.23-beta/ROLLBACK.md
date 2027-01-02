# Return to public KALI v2.22

The pack includes the exact original public v2.22 executable as `rollback/Kali-v2.22.bin`. Downloading it again from the [v2.22 release](https://github.com/joemisra/kali/releases/tag/v2.22) is also possible. Keep a record of important settings; compatibility of saved presets/settings across this rollback is not qualified.

1. Close the editor, updater and DAW. Unplug SYNC and FREEZE, isolate CV and mute audio. Keep KALI powered and connect USB with a data cable.
2. On the Daisy, **hold BOOT**, press/release **RESET**, then release **BOOT**. This is factory **ROM DFU**; the browser chooser should show **DFU in FS Mode** / STM32 DFU.
3. Open the [Daisy Programmer](https://flash.daisy.audio/) in desktop Chrome or Edge. In **File Upload**, select `rollback/Kali-v2.22.bin`, click **Flash** and choose the factory DFU device. If you see **Daisy Bootloader**, cancel and repeat step 2; the old application must go into internal flash.
4. Wait for success, then RESET alone. Confirm KALI starts and test a normal power-cycle.

This replaces the Daisy bootloader with the old internal-flash application. To return to the beta, repeat both the bootloader installation and beta application steps in [Start here](START-HERE.md). Do not send the rollback file through the beta updater's application update action; it deliberately rejects it.

If using dfu-util, enter factory ROM DFU as above, then from the extracted pack root:

```sh
dfu-util -a 0 -s 0x08000000:leave -D rollback/Kali-v2.22.bin -d ,0483:df11
```

Wait for success and RESET alone. The image SHA-256 must be `88f0ea74e6ca43acae86ae0286fc92f9489d1bc005a4d8541d37771916a99ec8`. The recovery route is documented but has not been exercised end to end in the current beta test session.
