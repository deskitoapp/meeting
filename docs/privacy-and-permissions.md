# Deskito Meeting: privacy and permissions

Deskito apps work on your device. There is no Deskito account, no advertising, no tracking and no analytics, and no usage data is collected. This page lists exactly what the app can access and why.

## Network

The Android app has no network permission: it cannot send audio, text or anything else anywhere.

```mermaid
flowchart LR
  you(["You"]) --> app["Deskito Meeting<br/>on your phone or PC"]
  app --> files[("Files on your device<br/>PDF · exports · backups")]
  app -.-x|"no network permission"| net(("Internet"))
```

## Android permissions

| Permission | Why |
| :--- | :--- |
| **RECORD_AUDIO** | To transcribe speech. Audio stays in memory for at most 30 seconds and is never written to storage. |
| **FOREGROUND_SERVICE, FOREGROUND_SERVICE_MICROPHONE, WAKE_LOCK** | To keep transcribing with the screen off, with a visible notification. |
| **POST_NOTIFICATIONS** | For the notification shown while listening. |
| **USE_BIOMETRIC** | To unlock the encrypted archive with your fingerprint. |

You can check them on your phone in **Settings → Apps → Deskito Meeting → Permissions**, or in the "About this app" section of the Google Play listing.

## Where your data is stored

- **Android:** in the app's private storage, readable only by the app.
- **Windows:** `%LOCALAPPDATA%\DeskitoMeeting`. The program itself is installed separately, so updating or uninstalling keeps your data. Delete this folder to reset the app.
- **Stored as:** On the device, in an encrypted archive. No audio is stored.

## What is never collected

- No account, e-mail or phone number.
- No analytics, crash reporting or advertising identifiers.
- No contacts, location or call logs.

Full policy: [www.deskito.app/en/privacy](https://www.deskito.app/en/privacy). Questions: [deskitoapp@gmail.com](mailto:deskitoapp@gmail.com).
