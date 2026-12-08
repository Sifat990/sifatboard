# SifatBoard

Sifat's own Android keyboard — built for his rooted Redmi A4 5G, because
Play Store keyboards can't be trusted with a clipboard full of pinned,
important clips.

## Features

- English QWERTY + Bengali **phonetic** typing (same compact QWERTY for
  both — `ami` → আমি, `bangla` → বাংলা), Avro-style composing engine
- **Clipboard Vault**: everything copied is kept in history; pin the
  important clips and they survive reboots — all stored only on the phone
- Stickers: built-in **মামুদ প্যাক** + add your own photo stickers
- Emoji panel, 5 themes, background photo, key sound/vibration, 3 key heights
- In-app updates from this repo's Releases (Jarvis-style updater)

## Trust model

The INTERNET permission is used **only** by the update checker, which
talks to this GitHub repo and nothing else. The keyboard and clipboard
code paths make no network calls — what you type and copy never leaves
the phone. Full source is in Sifat's workspace; the app is signed with
his own keystore.

## Updates

`version.json` in this repo + GitHub Releases drive the in-app updater:
the app compares its version with `version.json`, downloads the release
APK, and hands it to the system installer.
