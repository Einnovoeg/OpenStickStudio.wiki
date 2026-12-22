# Troubleshooting

## The app cannot find the stick

- Check that the stick is flashed and booted into Debian.
- Plug in the USB network interface, or join the stick's Wi-Fi hotspot.
- Try the known addresses with **Find**, or enter the address manually.
- The USB network address is commonly `192.168.5.1`; some images use
  `192.168.68.1` or `192.168.4.1` on the hotspot. The app tries these.
- If the link dropped while a picker or another app was open, reopen the app.
  It tries one reconnect before showing disconnected.

## SSH asks for the host key or refuses the connection

The app disables host-key checking. If a connection still fails:

- Confirm the stick address and port.
- Re-enter the user and password chosen during install.
- Reflashing resets the host key and file system; old credentials may no longer
  work.

## Flashing fails

- Install the Python requirements in the same environment the app uses.
- Confirm the installer folder contains `main.py`.
- On Windows, replace the Qualcomm driver with WinUSB or libusb-win32 using
  Zadig for `05c6:9008`. On macOS, check the cable and try another USB port.
- If Sahara reports an error after a dump, unplug the stick and enter 9008 mode
  again.
- On HMUF02, fix the clock before `apt` so signatures verify.

## Wi-Fi SSID is empty

The stock image lacks `iwgetid` and `iw`. The app falls back to `nmcli` and
then `wpa_cli`. If no SSID appears, check that `wlan0` is connected or run a
Wi-Fi status command in the console.

## DRM outputs reports no connectors

Some sticks boot headless. If `/sys/class/drm` has no `card*-*` entries, the
app reports that no DRM outputs exist. This is normal on a headless output;
use VNC or framebuffer diagnostics.

## File transfer fails after the picker

The app reconnects and retries once before a transfer. If the link is still
down, it shows a failure and removes the empty destination file. Try again
once the stick is back on the network. A partial upload uses a temporary name
and never replaces the target.

## HID typing does nothing

- The stick must be plugged into the computer that should receive keystrokes.
- A charge-only USB port cannot read the keyboard endpoint.
- Focus the target window during the three-second countdown.
- Some images take a moment to bind the gadget after boot; rebind it from the
  app if the gadget is missing.

## `usb-gadget.service` fails after reboot

Some images start the service before configfs is ready. Use the field guide or
the gadget controls in the app to rebind the existing gadget, or fix the
service order in the image.

## VNC does not open

- Start the VNC server from Features first.
- macOS uses Screen Sharing; Android needs an installed VNC viewer.
- Some images use display `:1` and port `5901`. The app reads the listening
  port from the device.

## Monitor mode or WPS test fails

- Monitor mode is a second interface on the same radio. The channel is tied to
  the uplink, so you may need to disconnect or accept one channel at a time.
- WPS PIN only works when the access point has WPS enabled. Many routers
  disable or rate-limit it.
