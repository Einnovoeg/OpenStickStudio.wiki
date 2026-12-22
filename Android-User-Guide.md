# Android User Guide

The Android app is a phone companion for a flashed OpenStick stick. It talks to
the stick over SSH and does not write Qualcomm 9008 mode itself.

## Connect

1. Join the stick's Wi-Fi hotspot or plug its USB network interface into the
   phone with a suitable adapter.
2. Open the Device tab and tap **Connect to stick**.
3. Enter the address, port, user and password, then tap **Connect**.
4. **Find** tries the known stick addresses with the same credentials.

The connection sheet remembers the last address and login. Use **Disconnect**
before changing them.

## Tabs

The bottom bar (or side rail on wide screens) has Device, Commands, Files and
Console. Device opens the other pages.

### Device and Hardware

Device shows connection state, address, user, kernel, storage and quick checks.
Hardware opens Hardware, HID, Features, SIM card and Display.

- **Hardware** lists USB devices, X displays, framebuffer, modem and interface
  checks.
- **Features** toggles the hotspot and VNC server and shows Wi-Fi SSID and
  address.
- **SIM card** runs modem, port, interface and signal checks.
- **Display** runs framebuffer, DRM output and X display diagnostics, probes
  VNC and opens an installed VNC viewer.

Diagnostics print a short reason when a tool, device or connector is missing.

### Commands and Console

**Commands** has quick diagnostic commands and a command field for one-off
shell commands. The result opens in a shared output sheet.

**Console** opens an interactive shell. In landscape, controls sit beside the
output so the panel keeps the full height. With the keyboard open, extra rows
hide and the command field stays above the keyboard. Send with the button or
the keyboard Send key. When the session closes, tap **Open shell**.

### Files

**Files** browses folders over SFTP.

- **Upload** picks a file and copies it into the current folder. The upload
  writes to a temporary name and renames it when complete.
- **Download** from a file's menu picks a save location. The file downloads to
  the app cache first, then writes to the chosen location.
- If the SSH link drops while a picker is open, the app reconnects before the
  transfer. Failed downloads remove the empty or partial destination file.
- **New folder** creates a folder. **Delete** removes a file or empty folder.

### Packages, Updates and Install

- **Packages** shows installed packages and storage use, with install and
  removal actions on the stick.
- **Updates** runs `apt` updates on the stick.
- **Install** prepares the upstream installer command for Termux or shares it
  for a computer. Android cannot flash EDL directly.

### Keyboard, HID, Field Guide and Settings

- **Keyboard** has quick commands for the stick.
- **HID** types into the USB host: text, Return, hotkeys, quick actions and
  Ducky Script, with a speed limit and a three-second countdown.
- **Field Guide** shows troubleshooting answers.
- **Settings** stores the connection and installer folder settings.
- **About** shows version, credits, the Buy Me a Coffee link and the OpenStick
  project website.

## Safety and limits

- Back up calibration data before flashing with the upstream installer.
- Only test networks you own or have permission to test.
- Host keys are not verified.
- The app is sideloaded and not from a store.
