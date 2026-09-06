# KinoPub / kino.watch — English app for Android TV

![KinoPub](kinopub.png)

An English-translated build of the [KinoPub](https://kino.watch/) Android app for watching
movies and shows on phones, tablets, and Android TV.

The original (Russian-language) app is maintained here: [kotlinbestuser/apk](https://github.com/kotlinbestuser/apk/).
This repository contains a translated build plus the tooling used to produce it.

## What's Different in This Build

- Movie/show titles, menus, and UI text translated to English (a few places are still
  untranslated, like movie plot summaries and cast lists — these come from the server and
  aren't part of the app itself)
- English audio track selected by default when available
- English audio tracks and subtitles are sorted to the top of their selection lists

## Screenshots

![Movies screen](movies.png)

![Series screen](series.png)

## Getting Started

### 1. Create an Account

Sign up at [kino.watch/user/register](https://kino.watch/user/register) if you don't
already have an account.

### 2. Install the App

#### On Phone / Tablet

1. Download [`kino-watch-en-2.01.apk`](https://github.com/viariable/kinopub/raw/refs/heads/master/kino-watch-en-2.01.apk)
   and run the installer.
2. On first launch, a code will appear on screen — enter it on the
   [device activation page](https://kino.watch/device).

#### On Android TV

**Option A — Sideload via USB:**

1. Download [`kino-watch-en-2.01.apk`](https://github.com/viariable/kinopub/raw/refs/heads/master/kino-watch-en-2.01.apk)
   on a computer, copy it to a USB flash drive, then plug the drive into your TV/streaming
   device and run the installer from there.

**Option B — Downloader app:**

1. Install **Downloader by AFTVnews** from the Google Play Store (start typing
   "downloader" and it'll be the first result).
2. Open Downloader, enter the short code `9120329` in the URL field, and press **Go**.
3. Downloader will fetch the APK, prompt you to allow installation, and install the app.

Either way, on first launch a code will appear on screen — enter it on the
[device activation page](https://kino.watch/device).

## Supported Devices

- Google Chromecast
- Google TV Streamer
- Any other Android TV device

## Should You Trust This APK?

Short answer: no, not blindly — installing an unfamiliar `.apk` from the internet is
generally a bad idea, and this one is no exception.

If you trust the KinoPub developers, you can instead download
[their original APK](https://github.com/kotlinbestuser/apk/raw/refs/heads/main/kino-watch-2.0.apk)
and translate it yourself — see below.

This repository includes a prebuilt translated APK purely for convenience — that
convenience isn't a reason to trust it any more than you'd trust any other unofficial
binary. Build your own if you'd rather verify what you're installing.

## Building Your Own Translation

This repo includes everything needed to redo the translation yourself against a fresh
original APK, using Claude Code:

1. Clone this repo and drop a new original `kino-watch-*.apk` (from
   [kotlinbestuser/apk](https://github.com/kotlinbestuser/apk/)) into the project root.
2. Open the repo in Claude Code and run:
   ```
   /translate
   ```
3. That's it — the command walks through decompiling, translating, patching, rebuilding,
   signing, and verifying the APK on its own, following the full runbook in
   [`AGENTS.md`](AGENTS.md).

`/translate` also accepts an optional path if you don't want it to guess which file is the new
APK:
```
/translate path/to/kino-watch-2.1.apk
```

