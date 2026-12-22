# FAQ

### Is OpenStick Studio free?

Yes. It is open source under the MIT License. You can
[Buy me a coffee](https://buymeacoffee.com/einnovoeg) if you want to support
development, but it is optional.

### Is this the official OpenStick app?

No. OpenStick Studio is an independent companion. The original port, kernel,
images and bootloader belong to the
[OpenStick project](https://openstick.org/) by HandsomeYingyan and the
OpenStick community. The installer belongs to Evgeny Basistiy. Both are
credited in the app and in `THIRD_PARTY_NOTICES.md`.

### Can I flash from Android?

Not directly. Android cannot write Qualcomm 9008 mode. The Android Install page
prepares the upstream installer command for Termux or shares it for a computer.

### Does the macOS app need the installer?

For flashing and backups, yes. It runs the upstream
[openstick-installer](https://github.com/Basistiy/openstick-installer) from a
local checkout. Management over SSH works without it.

### Where are my passwords stored?

macOS: a 0600 JSON file in Application Support. Android: app-private DataStore
with backup disabled. Neither is in a hardware-backed keystore yet. See
[Security and Privacy](Security-and-Privacy).

### Why does macOS warn on first launch?

The build is ad-hoc signed and not notarized. Right-click the app and choose
Open, or approve it in Privacy & Security.

### Why is host-key checking off?

Reflashing changes the stick host key and onboarding does not pin one yet. Use
a trusted USB or hotspot link. Pinning is planned.

### Is it legal to use the Bluetooth and Wi-Fi tools?

Only on devices and networks you own or have written permission to test. Laws
vary by country. The app contains no exploits; it runs standard tools already
on the stick.

### Can I use this with other MSM8916 sticks?

UZ801 was tested most. HMUF02 and HM-MIFIB are supported by the installer and
community reports; other boards may work with custom images. Please report
results.

### How can I help?

Test on real hardware, fix bugs, improve the wiki and field guide, and add
host-key pinning or encrypted credential storage. Open an issue or pull request
on [GitHub](https://github.com/Einnovoeg/OpenStickStudio). Do not paste
passwords, serials, IMEIs, SSIDs or local IP addresses.

### Does OpenStick Studio come with a warranty?

No. It is provided "as is", with no warranty. The author assumes no liability
for damage, data loss or legal issues caused by use of this software.
