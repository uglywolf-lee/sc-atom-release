# SC-Atom — Star Citizen voice commands

> 🏠 **Home: https://sc.uglywolf.org/atom-en** — downloads, the guide, the command list and news are on our site (this page stays updated for a while).

**English** · [한국어](README.ko.md)

Say **"Atom"** to turn it on, then just say the command — Atom presses the key for you and answers in a short ship-AI voice.

**0.3.0 is built on Star Citizen 5.0 game telemetry.** Scan the QR code in the Atom window with a phone or tablet and it becomes an instrument panel: live ship and body status, your current mission, and buttons that fit the situation — all from the values the game itself sends.

Command reference & guide (open it on your phone/tablet while you learn):
https://sc.uglywolf.org/atom-en

## Download

Get `SC-Atom-<version>.zip` from [our download page](https://kochat.uglywolf.org/#atom) and unzip it. Nothing to install (Windows 10/11 64-bit).

Double-click `SC-Atom.exe` to start. Everything else is inside the Atom window.

| Button | What it does |
|---|---|
| Choose microphone | Speak and click the row whose bar moves |
| Add & test keys | Once, with the game closed: add a spare Left Alt combination to actions that have no default key (a backup is made, and you can take the added keys out again). Also tests the keys in the cockpit, no talking |
| Voice training | Mainly for Korean. You can close it and continue later |
| MFD telemetry | Scan the QR code with a phone or tablet on the same Wi-Fi for ship info and buttons |
| Update | Shown only when a new version is out. Settings and voice profile are kept |

Atom starts in English unless Windows is set to Korean; switch at the bottom of the window.

Atom finds the game wherever you installed it (any drive or folder). If it still can't, type the game folder on the “Add & test keys” screen (e.g. `D:\Games\StarCitizen`).

### Turning on MFD telemetry

1. In the game settings, turn on **Game Telemetry** and **Game Telemetry Actions**. You don't need to copy the passphrase.
2. In the Atom window, press “Turn on” under **MFD telemetry**. If Windows asks, allow **Private networks**.
3. Scan the QR code with a phone or tablet on the same Wi-Fi.

Guide with screenshots: https://sc.uglywolf.org/atom-guide-en

## Key timing

Some commands need the key held, not tapped. Atom holds them a little longer than the game's minimum so they still register on a laggy server.

- Quantum mode (B): 0.47 s

We tried 0.30–0.60 s on EU and US servers (ping 40–210 ms, 120 presses each). Below 0.40 s the game missed 6% of presses when ping was above 150 ms; at 0.47 s it missed none.

## If something goes wrong

Open an [issue](https://github.com/uglywolf-lee/sc-atom-release/issues) and attach `atom_log.txt` from the Atom folder (drag the file into the issue box).
It records what Atom heard, which keys it sent, the keybinding file it found, and the full error if it stopped.
The log shows folder paths (which may include your Windows user name) and your microphone name — feel free to blank them out before posting.

## License

Freeware. Free for personal use, and you may share the original zip unchanged and free of charge. Modifying it or extracting its data is not allowed. Full terms: `LICENSE` in the zip.
Third-party components (whisper.cpp, Vosk, egui …) and the reply voices (Kokoro-82M) are listed in `THIRD-PARTY-NOTICES.txt` inside the zip.

Unofficial fan tool. Star Citizen is a trademark of Cloud Imperium Games.

Developed by uglywolf, co-developed with Claude (Anthropic AI) — design, in-game testing and tuning by uglywolf; code written together.

© 2026 uglywolf
