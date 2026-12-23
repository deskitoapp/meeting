<p align="center"><img src="assets/icon.png" width="112" alt="Deskito Meeting icon"></p>

<h1 align="center">Deskito Meeting</h1>

<p align="center"><strong>Meeting minutes written while you talk: offline speech-to-text on your device, with no audio saved.</strong><br>
<em>Relax, we've got this.</em></p>

<p align="center">
<a href="https://github.com/deskitoapp/meeting/releases/latest"><img alt="Latest Windows release" src="https://img.shields.io/github/v/release/deskitoapp/meeting?label=windows&color=F26B3A"></a>
<img alt="Android and Windows" src="https://img.shields.io/badge/platforms-Android%20%7C%20Windows-444">
<img alt="Works offline" src="https://img.shields.io/badge/works-offline-2e7d32">
<img alt="No account" src="https://img.shields.io/badge/account-not%20needed-2e7d32">
<img alt="Free for personal use" src="https://img.shields.io/badge/personal%20use-free-1565c0">
</p>

<p align="center">
<a href="#download"><b>Download</b></a> ·
<a href="#features">Features</a> ·
<a href="docs/faq.md">FAQ</a> ·
<a href="docs/privacy-and-permissions.md">Privacy</a> ·
<a href="https://www.deskito.app/en/meeting">Website</a>
</p>

<p align="center"><img src="assets/windows.png" width="860" alt="Deskito Meeting running on Windows 11"></p>

Deskito Meeting transcribes speech in real time on your phone or PC and turns it into structured minutes: agenda items, decisions, votes and to-dos. Transcription runs locally, sound stays in memory for at most 30 seconds and is never written to disk, and the app has no network permission. Built for meetings that cannot go to the cloud.

## At a glance

| Topic | Details |
| :--- | :--- |
| **Platforms** | Android (Google Play) · Windows 10/11 x64 (installer or portable ZIP) |
| **Account** | Not needed. No sign-up, no ads, no tracking, no analytics. |
| **Network** | None. Network permissions are removed from the Android app. |
| **Your data** | On the device, in an encrypted archive. No audio is stored. |
| **Languages** | Transcription in English, Italian, German, Spanish, French and Portuguese |
| **Price** | Free for personal and educational use |

## Who it's for

- Law and accounting firms, doctors and HR teams bound by confidentiality
- Boards, condominium and association meetings, school councils
- Public bodies and unions
- Teams that want minutes without uploading a private conversation

## Download

| Platform | Get it |
| :--- | :--- |
| **Windows 10/11 (x64)** | [**Installer (.msi)**](https://github.com/deskitoapp/meeting/releases/latest/download/DeskitoMeeting-windows-x64.msi) — recommended. Installs for your user only, no administrator rights, Start menu entry. |
| | [Portable ZIP](https://github.com/deskitoapp/meeting/releases/latest/download/DeskitoMeeting-windows-x64-portable.zip) — unzip anywhere and run `Deskito Meeting.exe`. |
| **winget** | `winget install Deskito.Meeting` — available once the package is approved in the winget catalog. |
| **Android** | [Get it on Google Play](https://play.google.com/store/apps/details?id=com.DataChasky.DeskitoMeeting) |

All versions, release notes and `SHA256SUMS`: [Releases](https://github.com/deskitoapp/meeting/releases). **Updating:** run the new installer over the old one, or replace the portable folder; your data lives in your user profile and is kept. **First launch:** the Windows build is not code-signed yet, so Windows may show an "unknown publisher" warning; compare the file's SHA-256 with `SHA256SUMS` on the release page.

<p align="center">
<img src="assets/01-home.png" width="190" alt="Deskito Meeting on Android: home">
<img src="assets/02-live.png" width="190" alt="Deskito Meeting on Android: live">
<img src="assets/03-prepare.png" width="190" alt="Deskito Meeting on Android: prepare">
<img src="assets/04-minutes.png" width="190" alt="Deskito Meeting on Android: minutes">
</p>

<a id="features"></a>

## Features

### No audio recording

- Sound stays in RAM for 30 seconds at most, just long enough to become text, then it is deleted.
- A live bar shows how many seconds of audio are in memory at that moment.

### Offline speech-to-text

- Real-time transcription on the device in six languages.
- Voice separation ("Voice 1", "Voice 2"…): name each speaker and the minutes update.
- Clean copy without filler words, and the verbatim transcript one tap away.
- Uncertain words are underlined for review; add names and acronyms beforehand to reduce errors.
- Two quality levels: Balanced for mid-range devices, Maximum for PCs and recent phones; a speed meter warns if the device struggles.

### Structured minutes

- Tap stamps as things happen: New item, Decided, Voted, To do.
- Templates for boards, condominiums, school councils, teams, associations and more.
- Export to HTML or Markdown, print or save to PDF, or copy the text.
- Ed25519 seal to verify the minutes were not altered after closing.

### Archive and privacy tools

- Encrypted archive for each meeting, unlocked with your fingerprint on Android.
- Optional helper to prepare text for an external assistant: names are masked as "Person A, B…" before copying and restored when pasting back.

## How your data moves

```mermaid
flowchart LR
  you(["You"]) --> app["Deskito Meeting<br/>on your phone or PC"]
  app --> files[("Files on your device<br/>PDF · exports · backups")]
  app -.-x|"no network permission"| net(("Internet"))
```

The Android app has no network permission: it cannot send audio, text or anything else anywhere.

## Technical details

| Item | Specification |
| :--- | :--- |
| **Languages** | English, Italian, German, Spanish, French, Portuguese |
| **Audio** | In memory only, at most 30 seconds, never saved |
| **Export** | HTML, Markdown, PDF (print), plain text |
| **Integrity** | Ed25519 seal on closed minutes |

## On Windows

- Transcribes from the PC microphone. The Maximum quality level is designed for PCs.
- Speech recognition runs on the CPU; a recent processor gives the best live speed.
- The archive is protected on the PC; fingerprint unlock is on Android.
- Data folder: `%LOCALAPPDATA%\DeskitoMeeting`. Back it up to keep your work; it is not removed when you update or uninstall.

## Frequently asked questions

<details><summary><b>Does Deskito Meeting record the meeting?</b></summary>

No. Audio stays in memory for at most 30 seconds while it is transcribed, then it is erased. Nothing is written to disk.

</details>

<details><summary><b>Does it send anything to the cloud?</b></summary>

No. The Android app has no network permission, no account and no server. Transcription runs on the device.

</details>

<details><summary><b>Which languages are supported offline?</b></summary>

English, Italian, German, Spanish, French and Portuguese.

</details>

<details><summary><b>Can it tell speakers apart?</b></summary>

Yes, within a meeting: voices are labelled "Voice 1", "Voice 2" and so on, and you can give them names.

</details>

<details><summary><b>How accurate is it?</b></summary>

In our tests the Balanced level made about 6 errors per 100 tokens; Maximum, for PCs and recent phones, less than half. Uncertain words are underlined for review.

</details>

All 10 answers: [docs/faq.md](docs/faq.md)

## Good to know

- Text is transcribed automatically: review it before signing the minutes.

**This page in other languages:** [de-DE](docs/i18n/README.de-DE.md) · [es-ES](docs/i18n/README.es-ES.md) · [fr-FR](docs/i18n/README.fr-FR.md) · [id](docs/i18n/README.id.md) · [it-IT](docs/i18n/README.it-IT.md) · [nl-NL](docs/i18n/README.nl-NL.md) · [pl-PL](docs/i18n/README.pl-PL.md) · [pt-BR](docs/i18n/README.pt-BR.md) · [tr-TR](docs/i18n/README.tr-TR.md)

## License and support

- Free for personal and educational use. Business use: see the [terms](https://www.deskito.app/en/terms) or write to [licenze@deskito.app](mailto:licenze@deskito.app).
- Privacy policy: [www.deskito.app/en/privacy](https://www.deskito.app/en/privacy) · details for this app: [privacy and permissions](docs/privacy-and-permissions.md).
- Questions and feedback: [deskitoapp@gmail.com](mailto:deskitoapp@gmail.com).
- Source code is not public. This repository hosts the Windows releases, documentation and changelog.

## More Deskito apps

| App | What it does |
| :--- | :--- |
| [Deskito Factory](https://github.com/deskitoapp/factory) | Read machine and PLC tags from your phone — no heavy vendor suites. |
| [Deskito Flow](https://github.com/deskitoapp/flow) | Plan a real project with Gantt and deadlines without a steep course. |
| [Deskito Notes](https://github.com/deskitoapp/notes) | Do the inspection and hand over the PDF report before leaving. |
| [Deskito Print](https://github.com/deskitoapp/print) | Print labels, barcodes and packing forms right from the warehouse. |
| [Deskito Diff](https://github.com/deskitoapp/diff) | Return to the exact spot and see what changed between two photos. |
| [Deskito Space](https://github.com/deskitoapp/space) | Walk through a room and get a 2D floor plan and a 360° tour in one file. |
| [Deskito Measure](https://github.com/deskitoapp/measure) | Count and measure parts in seconds from a single photo. |
| [Deskito Send](https://github.com/deskitoapp/send) | Move files and notes between phone and PC — no cables, no cloud. |
| [Deskito Pulse](https://github.com/deskitoapp/pulse) | Hear if a machine is unhealthy with your phone — before it breaks. |
| [Deskito MQTT](https://github.com/deskitoapp/mqtt) | Local MQTT broker, live topic inspector, bridge and IoT dashboards offline. |
| [Deskito Expenses](https://github.com/deskitoapp/expenses) | Offline expense reports: receipts, mileage and trips ready in PDF and XLSX. |
| [Deskito Net](https://github.com/deskitoapp/net) | Your network explained on a live map: devices, open ports and checks offline. |

<p align="center"><sub>Deskito Meeting is part of <a href="https://www.deskito.app/en">Deskito</a>: simple apps for field and office work that run on your device, with no account and no cloud.</sub></p>
