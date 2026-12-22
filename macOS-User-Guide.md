# macOS User Guide

The macOS app puts the upstream installer and SSH management in one window.
Each sidebar row is a top-level page.

## Install

1. Open **Install** and choose the board: UZ801, HMUF02 or HM-MIFIB.
2. Choose the image and confirm calibration backup. Keep the backup safe; it
   is the only way back from a failed flash.
3. Set post-install options: user and root passwords, VNC, desktop, swap
   (none, swapfile or ZRAM), servers and tools, Bluetooth, USB gadgets,
   Wi-Fi hotspot (SSID, password, WPA2/WPA3/open), timezone, NTP, LED triggers,
   button action, app pack and pentest packages.
4. Run the flow. Do not unplug the stick while flashing.

## Device and Hardware

**Device** shows what is connected and the live state read back from the stick:
address, user, kernel, hostname, uptime, memory, swap, storage and interfaces.
**Hardware** adds CPU, mounts, `lsusb`, temperature, LEDs, USB gadget state and
services.

Use **Refresh** to re-read the state. Saved devices keep the address, port,
user and password so you do not retype them.

## Features, SIM Card and Display

- **Features** toggles Bluetooth, modem, USB network, mass storage, HID and
  hotspot. It also holds the swap planner, LED and button settings.
- **SIM Card** reads modem and SIM information through `mmcli`.
- **Display** probes framebuffer, DRM outputs and X displays, and offers a VNC
  probe. **Open in Screen Sharing** opens the stick's desktop.

## Files, Packages and Updates

- **Files** browses the stick over SSH/SCP. Upload copies a local file to the
  current folder. Download copies a remote file to a local location.
- **Packages** installs and removes packages on the stick and shows storage use.
- **Updates** runs package updates and shows the log.

## Keyboard, HID and Console

- **Keyboard** runs commands on the stick and shows the result.
- **Console** is an interactive shell. Quick commands and control keys are
  beside the output.
- **HID** makes the stick act as a USB keyboard for the computer it is plugged
  into. Type text, send per-OS shortcuts or run Ducky Script. Pick a speed from
  20 to 400 characters per second, press the action button, then focus the
  target window during the three-second countdown. The app detects the HID
  endpoint the host reads; a charge-only port reports that no host is reading.

## Bluetooth and Wi-Fi

These pages use the stick's own tools: BlueZ (`bluetoothctl`, `btmon`,
`btmgmt`), `iw`, `aircrack-ng` and `reaver`/`wash`.

- Bluetooth: controller information, scan, pair/forget, GATT enumeration,
  legacy PIN attempts and HCI capture.
- Wi-Fi: monitor interface, access-point scan, handshake capture with optional
  deauthentication, and WPS PIN test.

If a tool is missing, the page says what will be installed with `apt` and asks
before installing. Monitor mode is one virtual interface on the same radio, so
the uplink and SSH session stay up.

Only test devices and networks you own or have written permission to test.

## Field Guide, Tools and Settings

- **Field Guide** is a searchable list of common problems and fixes.
- **Tools** holds installer helpers: network scan, backups, image sanitising,
  custom-image flashing and the installer folder choice.
- **Settings (⌘,)** changes accent colour, glass/opaque panels, stats layout,
  console colour and text size. It also lists and removes saved devices.
- The sidebar monitor shows per-core CPU, RAM, swap, disk and network rates
  every 2.5 seconds.

## Safety notes

- Back up before flashing. Never unplug the stick during a flash.
- The app is not notarized.
- SSH host keys are not verified. Use trusted USB or hotspot links.
- Saved passwords live in a local 0600 file, not the Keychain.
