# Biscuit Flash Utility

Customer-facing tool to download and flash the latest Biscuit firmware to your Biscuit in case it losts it's flash or whatever.

This is not for the DIY Biscuit. DIY Biscuit flasher here: https://flasher.biscuitshop.us

## Requirements

- Python 3.7 or later
- USB C cable
- Windows or Mac Computer
- Drivers!!! https://sparks.gogo.co.nz/ch340.html

## Quick Start

1. Install the drivers and then, Connect Biscuit device via USB
2. Hold the boot buttons on the PCB while clicking the reset buttons. Then release boot. This will place both modules in download mode. Sometimes you will need to hold the boot buttons.
3. Run the flash utility:
   ```
   python biscuit_pro_flash.py
   OR
   python biscuit_ultra_flash.py
   OR
   python biscuit_crumb_flash.py
   ```
4. Follow the on-screen prompts

## What It Does

The utility automatically:
1. Downloads the latest firmware from the cloud
2. Detects your connected Biscuit device
3. Flashes both the C5 (scanner) and WROOM (BLE gateway)

The Crumb has a single ESP32-C5 and no WROOM, so `biscuit_crumb_flash.py` only flashes the C5. Crumb uses native USB, so no CH340 driver is needed.

## Troubleshooting

### Device Not Detected

If a device isn't detected:
- Ensure the USB cable is connected
- Try a different USB port
- Check that drivers are installed (CH340 or CP210x)

### Flash Failed - Not in Download Mode

If flashing fails with "device not in download mode":
1. Locate the BOOT and RESET buttons on the device
2. Hold down the BOOT button
3. Press and release the RESET button
4. Release the BOOT button
5. Press Enter to retry

### Permission Denied

If you see "permission denied" errors:
- Close any serial monitors (Arduino IDE, PuTTY, etc.)
- Ensure no other program is using the COM port

## Controls

During the flash process:
- `Enter` - Retry the current operation
- `E` - Erase flash and retry (use if flash is corrupted)
- `S` - Skip this device and continue
- `R` - Rescan for devices
- `Q` - Quit the utility

## Support

If you continue to have issues, contact support with:
- The error message shown
- Your Windows version
- The COM port numbers detected
