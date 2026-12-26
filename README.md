# WIFI MIDI Bridge – support and downloads

*Unofficial companion app for [RaspiMIDIHub](https://github.com/wamdam/raspimidihub).*

A macOS menu-bar app that turns every device your hub exports over network MIDI into a MIDI port on your Mac.
Published by Sørby Service Senter. Website: https://wifimidibridge.superandreas.com

- **Problems and questions:** [open an issue](../../issues). Issues are public, so leave out passwords and personal details.
- **Download:** the first release is not published yet. It will appear under [Releases](../../releases).
- **[Privacy](PRIVACY.md)**

## Requirements

macOS 13 or later (Apple Silicon or Intel), and a RaspiMIDIHub on the same local network with network MIDI enabled.

## Install

1. Open the DMG and drag **WIFI MIDI Bridge** to Applications.
2. Start it and allow access to the local network when macOS asks.
3. Click the piano-keys icon in the menu bar. The app looks for the hub; you can also type its IP address.

## Uninstall

Turn off *Start at Login*, quit the app and move it to the Trash. To remove its data, delete
`~/Library/Logs/WIFI MIDI Bridge.log` and `~/Library/Application Support/WIFI MIDI Bridge/`,
and run `defaults delete com.superandreas.wifimidibridge` in Terminal.

---

Not made, endorsed or supported by the RaspiMIDIHub project or Raspberry Pi Ltd.
Raspberry Pi is a trademark of Raspberry Pi Ltd.
