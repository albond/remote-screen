# Privacy policy

Effective date: December 18, 2026

Product: Remote Screen (iPad and Mac)

Maintainer: albond

Contact: [albond.dev@proton.me](mailto:albond.dev@proton.me)

## In short

Remote Screen has no account, no advertising, no analytics and no tracking. The maintainer runs no server for
the app and receives nothing from it: not your computers, not your passwords, not what is on your screens.

## Your computers and passwords

The computers you save (their names, addresses, ports, user names, cards and groups) and your settings are
stored on your device. Passwords are kept in your device's Keychain, never in the list of computers.

## The connection

Remote Screen connects directly from your device to the computer you choose, over your own network or a VPN
you set up. The picture of the screen, the sound, your keystrokes, the pointer, the clipboard and the files you
drag travel only between your device and that computer. The screen is drawn on your device and never saved.

- **Local network.** The app asks for Local Network access to find Macs nearby (Bonjour) and to connect to them.
- **Clipboard.** Depending on the clipboard setting you choose, text and images you copy are sent to the
  connected computer, and what you copy there is received on your device.
- **Files.** Files and folders you drag between your device and a Mac are copied directly between the two.
- **Accessibility on the Mac.** If you allow it, the Mac app uses Accessibility access only to switch the remote
  keyboard layout with the Fn key while the remote screen has focus.

## Sync you choose

If you turn on sync, your saved computers with their passwords, your keyboard layouts and key repeat are copied
to the place you pick, and only there:

- **iCloud** — the app's private CloudKit database and its iCloud Drive folder in your own Apple Account.
  Apple handles this data under its own privacy policy; the maintainer cannot read it. To learn about changes
  made on your other devices, the app receives silent notifications from iCloud; it shows none.
- **A folder, an SMB share or a WebDAV server** — storage whose address you choose. The WebDAV password is
  kept in your device's Keychain.

The app adds no encryption of its own to what it syncs: the passwords in it are as private as the place you
sync to. With "This device only", nothing is synced.

## Language packs

Language packs you make or add stay on your device, in the app's own storage.

## Crash reports

If you share analytics with Apple, Apple may provide anonymous crash reports to the developer through App
Store Connect. The app itself sends no reports.

## Children

The app collects no personal data from anyone, including children.

## Changes

Changes to this policy are published in this file in the project's repository, with a new effective date.

## Contact

Questions about privacy: [albond.dev@proton.me](mailto:albond.dev@proton.me).
