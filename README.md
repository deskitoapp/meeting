<p align="center"><img src="assets/icon.png" width="96" alt="Deskito Meeting icon"></p>

<h1 align="center">Deskito Meeting</h1>

<p align="center"><strong>Real-time meeting minutes, offline and without recording. Nothing leaves the device.</strong><br>
Offline speech-to-text meeting minutes & live voice transcription. No cloud.<br>
<em>Relax, we've got this.</em></p>

<p align="center">
<a href="#download">Download</a> ·
<a href="#privacy">Privacy</a> ·
<a href="https://www.deskito.app/en/meeting">Website</a> ·
<a href="https://github.com/deskitoapp">More Deskito apps</a>
</p>

<p align="center"><img src="assets/feature-graphic-1024x500.png" width="720" alt="Deskito Meeting"></p>

<p align="center">
<img src="assets/01-home.png" width="200" alt="Deskito Meeting screenshot">
<img src="assets/02-live.png" width="200" alt="Deskito Meeting screenshot">
<img src="assets/03-prepare.png" width="200" alt="Deskito Meeting screenshot">
<img src="assets/04-minutes.png" width="200" alt="Deskito Meeting screenshot">
</p>

## Download

| Platform | How |
| :--- | :--- |
| **Android** | [Google Play](https://play.google.com/store/apps/details?id=com.DataChasky.DeskitoMeeting) |
| **Windows 10/11 (x64)** | [Download the installer](https://github.com/deskitoapp/meeting/releases/latest/download/DeskitoMeeting-windows-x64.msi) (recommended: for your user only, no administrator rights, Start menu entry) · [Portable ZIP](https://github.com/deskitoapp/meeting/releases/latest/download/DeskitoMeeting-windows-x64-portable.zip) — unzip anywhere and run `Deskito Meeting.exe`. All versions and checksums: [Releases](https://github.com/deskitoapp/meeting/releases) |

Updating on Windows: run the new installer over the old one (or replace the folder of the portable ZIP). Your data lives in your user profile, not in the app folder, and stays when you update or uninstall. The Windows build is not code-signed yet: Windows may warn about an unknown publisher on first launch; compare the file with `SHA256SUMS` on the release page.

## What it does

Meeting minutes written while you talk. Offline, on-device, no recording.

Deskito Meeting transcribes speech in real time right on your device and delivers tidy minutes at the end: agenda items, decisions, votes and to-dos. No Internet, no cloud, no audio saved.

### For meetings that can't go to the cloud

- Law and accounting firms, doctors, HR, boards, public bodies, unions: when company policy, professional secrecy or common sense rules out uploading a private meeting to an online service.
- Transcription runs locally on your device: no server, no account, no remote model.
- The app has zero Internet permission: it cannot send anything anywhere.

### No audio recording on disk

- Sound stays in RAM for 30 seconds at most, just long enough to become text, then is deleted. Never saved to storage.
- A live bar shows how many seconds of audio are in memory at that moment.
- No ads, no tracking, no data collected.

### Offline speech to text, in real time

- On-device transcription in English, Italian, German, Spanish, French and Portuguese.
- Voice separation: "Voice 1", "Voice 2"… name each speaker and the minutes update.
- Clean copy (without filler or repetitions) and verbatim transcript, always one tap away.
- Uncertain words are underlined so you know what to review; add names and acronyms beforehand to cut errors.

### Two quality levels, live speed

- Balanced: for mid-range phones and PCs (about 6 errors per 100 tokens in our tests).
- Maximum: for PCs and recent flagship phones, less than half the errors.
- Live speed meter warns you if the device struggles.

### Structured minutes, exportable & sealed

- Tap a stamp as it happens: New item, Decided, Voted, To do.
- Ready-made templates: board, condominium/HOA, school council, team, association and more.
- Export to HTML or Markdown, save or print to PDF, or copy the text.
- Ed25519 cryptographic seal: verifies the minutes were not altered after closing.

### Optional "ask your AI" & encrypted archive

- Optional local helper: pick a prompt template, mask names as "Person A, B…" before copying out, and restore names when pasting back.
- Encrypted per-meeting archive opened with your fingerprint; keeps listening with the screen off via a visible notification and calm screen mode.

The text is transcribed automatically: review it before signing the minutes.

### Frequently asked questions

**Does Deskito Meeting record audio or send data to the cloud?**
No. The app has zero Internet permission, no account and no cloud server. Audio stays in RAM for 30 seconds at most while transcribed locally, then is erased and never written to disk.

**How are voices separated and minutes exported?**
Voices are separated locally within the current meeting ("Voice 1", "Voice 2"…), structured with live stamps, and exported to HTML, Markdown or printable PDF with an Ed25519 integrity seal.

**Which languages work offline and how is the archive protected?**
On-device transcription supports English, Italian, German, Spanish, French and Portuguese. Saved minutes live in an encrypted local archive unlocked by your fingerprint.

Part of the Deskito suite (deskito.app): essential, local-first offline apps with no account and no cloud. Free for personal and educational use. Relax, we've got this.
Privacy: https://deskito.app/en/privacy/meeting

**Other languages:** [de-DE](docs/i18n/README.de-DE.md) · [es-ES](docs/i18n/README.es-ES.md) · [fr-FR](docs/i18n/README.fr-FR.md) · [id](docs/i18n/README.id.md) · [it-IT](docs/i18n/README.it-IT.md) · [nl-NL](docs/i18n/README.nl-NL.md) · [pl-PL](docs/i18n/README.pl-PL.md) · [pt-BR](docs/i18n/README.pt-BR.md) · [tr-TR](docs/i18n/README.tr-TR.md)

## Privacy

- Works offline. No account, no ads, no tracking, no analytics.
- Your files stay on your device, or travel only over your own local network when you send them.
- Privacy policy: [www.deskito.app/en/privacy](https://www.deskito.app/en/privacy) · Terms: [www.deskito.app/en/terms](https://www.deskito.app/en/terms)

## About

Deskito Meeting is part of [Deskito](https://www.deskito.app/en), a family of offline-first apps for Android and Windows. Source code is not public; this repository hosts the Windows releases, documentation and changelog.

Questions: [deskitoapp@gmail.com](mailto:deskitoapp@gmail.com) · Website: [www.deskito.app/en/meeting](https://www.deskito.app/en/meeting)
