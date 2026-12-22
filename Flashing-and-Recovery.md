# Flashing and Recovery

## Before flashing

1. Use a USB data cable, not a charge-only cable.
2. Close other programs that use the modem or a serial port.
3. Back up the stick. The upstream installer dumps the full eMMC image and
   extracts calibration partitions (`modemst1`, `modemst2`, `fsg`, `fsc`,
   `persist`, `sec`, `misc`, `ssd`). Keep the backup safe and private.
4. Make sure the Mac has Python 3.9+, the installer dependencies and enough
   free disk.

## Flashing on macOS

Use **Install** in OpenStick Studio. Choose the board and image, confirm the
backup and post-install options, then run the flow. The app runs the upstream
`openstick-installer` and shows its output.

Do not unplug the stick, close the app or let the Mac sleep during a flash.

## Flashing from Android

Android cannot access Qualcomm EDL 9008 mode directly. The Install tab prepares
the upstream installer command for **Termux** or shares it so a computer can
run it. Follow the Termux permissions requested by the app; the installer must
be present on that device.

## After flashing

On first boot the stick starts an SSH server. Connect over its USB network
interface or Wi-Fi hotspot, then log in with the user and password chosen
during install. Check the Field Guide for board-specific notes such as:

- HMUF02 has no RTC battery; set the clock or connect NTP so `apt` signatures
  verify.
- On bus-powered boards, prefer `sudo systemctl halt` before unplugging.
- Some images start `usb-gadget.service` before configfs is ready. Rebind the
  gadget from the app or field guide.

## Recovery

If a flash stops or the stick does not boot:

1. Do not format or rewrite the calibration backup.
2. Enter Qualcomm 9008 mode again: unplug the stick, hold the reset or recovery
   button, then plug it in.
3. Use the installer's restore path with the full eMMC backup created before
   flashing.
4. If the bootloader or partition table is gone, look for the board-specific
   recovery steps in the [OpenStick documentation](https://openstick.org/) and
   ask in the community with clear details (no personal data).

## Sanitising an image

Before sharing a dumped image, run the upstream installer's sanitise option to
zero personal partitions and security keys:

```bash
python3 main.py --sanitize-image backups/<dump>/full_emmc.bin
```

Never publish a raw stick dump. It contains your IMEI and device keys.
