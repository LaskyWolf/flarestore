<div align="center">

<img src=".github/assets/banner.svg" width="100%" alt="Flarestore: the Woof apps, delivered to your iPhone" />

[![iOS 26+](https://img.shields.io/badge/iOS-26%2B-black?logo=apple)](#install)
[![SideStore and AltStore](https://img.shields.io/badge/source-SideStore%20and%20AltStore-ff7a1a)](#install)

**The SideStore and AltStore source of the Woof apps.**
It installs WoofMusic, WoofPlay and WoofPhoto and keeps them up to date.

</div>

> [!WARNING]
> **Early stage.** The Woof apps are personal projects, provided as is, without any warranty. Expect bugs and missing features.

## Highlights

| | |
| --- | --- |
| 🎵 **[WoofMusic](https://github.com/LaskyWolf/WoofMusic)** | YouTube Music, native on iPhone. |
| 📺 **[WoofPlay](https://github.com/LaskyWolf/WoofPlay)** | YouTube, Twitch, your own files and torrents. |
| 🖼️ **[WoofPhoto](https://github.com/LaskyWolf/WoofPhoto)** | Your Immich library, native on iPhone. |

## Install

You need iOS 26 or later, and SideStore or AltStore on your iPhone.

1. On your iPhone, open https://woof-cloud.wolflasky.workers.dev and tap **Add to SideStore** or **Add to AltStore**.
2. Install the apps you want from the Flarestore source. Updates arrive the same way.

To add the source by hand, use this address:

```
https://woof-cloud.wolflasky.workers.dev/flarestore/source.json
```

## How it works

Each release of this repository holds one IPA. `versions.json` lists the published versions, and the Woof Cloud Worker turns it into the source.

Do not edit `versions.json` to publish a version: `scripts/publish-ipa.py` in Woof Cloud updates it.

## My projects

| Project | What it is |
| --- | --- |
| [WoofMusic](https://github.com/LaskyWolf/WoofMusic) | YouTube Music client for iPhone |
| [WoofMusic Desktop](https://github.com/LaskyWolf/WoofMusicDesktop) | YouTube Music client for Linux and Windows, the companion of WoofMusic |
| [WoofPlay](https://github.com/LaskyWolf/WoofPlay) | Video player for iPhone: YouTube, Twitch, your own files and torrents |
| [WoofPhoto](https://github.com/LaskyWolf/WoofPhoto) | iPhone client for your Immich photo server |
| **Flarestore** (this one) | SideStore and AltStore source that installs and updates the Woof apps |
| [HowlStore](https://github.com/LaskyWolf/howlstore) | Software store and system updater for Arch Linux, CachyOS, Fedora and Debian |
| [HowlPeek](https://github.com/LaskyWolf/howlpeek) | Quick file previews for KDE Plasma: select a file in Dolphin and press Space |
| [Yiff 'Em All](https://github.com/LaskyWolf/yiff-em-all) | Finds the pictures you saved on Telegram, Twitter and Bluesky on e621 and favorites them |
| [KDE Connect fork](https://github.com/LaskyWolf/kdeconnect-ios) | KDE Connect for iPhone, with media control, PC volume and screen lock |
| [Swiftgram fork](https://github.com/LaskyWolf/Telegram-iOS) | Unofficial Telegram client for iPhone, without ads and without Swiftgram's own server |
