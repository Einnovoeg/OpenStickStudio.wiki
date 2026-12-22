# Security and Privacy

## No telemetry

OpenStick Studio has no analytics, crash reporting or remote logging. Nothing
is sent to the author or a third party. All commands run on the stick through
SSH, or through the upstream installer on the Mac.

## Stored credentials

- **macOS:** saved devices live in
  `~/Library/Application Support/OpenStick Studio/devices.json` with mode 0600.
  They are not in the Keychain because ad-hoc signed builds cannot reliably
  answer the Keychain prompt. Remove saved devices in Settings before sharing
  a Mac.
- **Android:** connection details live in the app's private DataStore. Android
  backup is disabled so they are not copied by cloud backup. Storage is
  plain text inside the app sandbox, not hardware-backed encryption.

## Temporary password helpers

macOS SSH commands and file transfers pass the password through a temporary
`SSH_ASKPASS` script with mode 0700. The script is deleted after each command.
The Android app passes passwords directly to the JSch library; no helper file
is written.

## Host keys

SSH host-key verification is disabled
(`StrictHostKeyChecking=no`). Reflashing a stick changes its host key, and no
onboarding prompt exists yet. This means a machine in the middle of the link
could impersonate the stick. Use USB or a trusted hotspot network, and do not
manage sticks over untrusted networks. Host-key pinning is a planned
improvement.

## Commands and logs

Commands, output and passwords are not written to log files. The in-app
activity console shows the same command text the app runs, so you can audit
every action.

## Radio and pentest tools

The Bluetooth and Wi-Fi pages run standard, unmodified tools installed on the
stick (`bluetoothctl`, `btmon`, `btmgmt`, `iw`, `aircrack-ng`, `reaver`/`wash`).
The app contains no exploits and no packet-injection code. Only test devices
and networks you own or have written permission to test. Local law applies.

## Repository hygiene

The published repository contains no passwords, keystores, local IPs, SSIDs,
device serials, IMEIs or build outputs. Release APKs are signed with the local
ad-hoc key; no private key is committed.

## Reporting

Report a security issue with a private GitHub security advisory on the
repository, not a public issue.
