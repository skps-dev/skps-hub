<p align="center">
  <img src="images/banner.png" alt="SKPS Hub: everything you watch and listen to, saved in the original" width="100%">
</p>

<p align="center">
  <a href="https://github.com/skps-dev/skps-hub/releases/latest"><img src="https://img.shields.io/github/v/release/skps-dev/skps-hub?label=version&color=F2A93B" alt="Latest version"></a>
  <a href="https://github.com/skps-dev/skps-hub/releases"><img src="https://img.shields.io/github/downloads/skps-dev/skps-hub/total?color=2A2A2D" alt="Downloads"></a>
  <img src="https://img.shields.io/badge/Windows-10%20and%2011-2A2A2D" alt="Windows 10 and 11">
  <img src="https://img.shields.io/badge/price-free-2A2A2D" alt="Free">
</p>

<h3 align="center">
  <a href="https://github.com/skps-dev/skps-hub/releases/latest">Download SKPS Hub for Windows</a>
</h3>

<p align="center">
  Free. No ads, no account. Windows 10 and 11, 64-bit.
</p>

---

SKPS Hub saves videos, photos, stories and music from YouTube, TikTok, Instagram, Snapchat, Spotify, Apple Music and 1000+ more sites, in the quality they were uploaded in. Paste a link, pick a quality, and the file is on your PC, ready for your phone too.

## Contents

- [Features](#features)
- [Install](#install)
- [Check that your copy is the official one](#check-that-your-copy-is-the-official-one)
- [Update and uninstall](#update-and-uninstall)
- [Privacy](#privacy)
- [Questions](#questions)
- [Report a problem](#report-a-problem)
- [Support SKPS](#support-skps)
- [Terms and credits](#terms-and-credits)

## Features

### Every video in its original quality

Paste a link and SKPS Hub lists every quality the site keeps, up to 8K and HDR, with the real file size before you download. Cut a clip, keep only the sound, or save the cover and the profile picture.

<img src="images/download.png" alt="The Download page reading a 4K HDR video, with every quality and its size" width="100%">

### Music from every app

Paste a Spotify, Apple Music or Deezer link, or just type a song name. Save it as MP3, M4A, FLAC, ALAC or WAV, up to 24-bit, with the full-size cover and the right title, artist, album and year.

### Ready for iPhone

Turn on **iPhone ready** and videos are converted so they play and save on your iPhone, in high quality.

### 40 tools, all on your PC

Convert for iPhone, compress to fit WhatsApp or Discord, cut, join, make it vertical for TikTok and Reels, add music or your logo, burn in subtitles, make a GIF, and more. Nothing is uploaded anywhere.

<img src="images/toolbox.png" alt="The Toolbox with 40 tools for video, sound and photos" width="100%">

### Batch, schedule and clipboard

Paste a whole list of links and download them all at once, or at a time you pick. Turn on **Watch my clipboard** and every link you copy is downloaded by itself.

<img src="images/batch.png" alt="The Batch page with quality, iPhone ready, clipboard watch and Start later" width="100%">

### Follow channels and playlists

Follow a YouTube channel, a playlist, an artist or a profile. SKPS Hub checks every 6 hours and downloads only what is new.

### And also

- **Its own player** for every video, song and picture it saves, at their real quality
- **Library** with search, sorting, and title, artist, album and year editing
- **Already downloaded**: the same video from another link is recognised, so you never save it twice
- **Private download**: nothing in the history, saved in its own folder
- **Subtitles** in the languages you pick
- **Tray and Start with Windows**, with a small card when each download is done
- **Errors in plain words**, with what to do next

### Light and dark, in five languages

English, French, Spanish, Arabic and Russian. Arabic reads right to left, the whole window included.

<table>
  <tr>
    <td width="50%"><img src="images/home.png" alt="Home in dark mode"></td>
    <td width="50%"><img src="images/home-light.png" alt="Home in light mode"></td>
  </tr>
  <tr>
    <td colspan="2"><img src="images/arabic.png" alt="Home in Arabic, mirrored right to left"></td>
  </tr>
</table>

## Install

1. Go to the **[latest release](https://github.com/skps-dev/skps-hub/releases/latest)** and, under **Assets**, download `SKPS-Hub-Setup.exe`.
2. Open it. Windows may say **"Windows protected your PC"**, because the app is not code-signed (a signing certificate costs money every year). Press **More info**, then **Run anyway**.
3. Press **Install**. Setup downloads the download engines, about 250 MB, so it needs the internet. No admin rights are needed.

SKPS Hub opens when it is done, and you find it in the Start menu. Your downloads go to `Downloads\SKPS Hub`.

**What you need:** Windows 10 or 11 (64-bit), about 800 MB of space for the app and its engines, and the internet for Setup and for downloading. Nothing else: no .NET, no Python, no other installs.

## Check that your copy is the official one

Only download SKPS Hub from this page. Every release lists the SHA-256 checksum of `SKPS-Hub-Setup.exe`. To check yours, open PowerShell in your Downloads folder and run:

```powershell
Get-FileHash "SKPS-Hub-Setup.exe" -Algorithm SHA256
```

The long number must be the same as the one on the release page. If it is not, do not run the file.

## Update and uninstall

- **Update SKPS Hub**: download the new `SKPS-Hub-Setup.exe` from the latest release and install it over the old one. Your settings, logins, history and downloads are kept.
- **Update the download engines**: sites change often. If downloads stop working, open **Settings > Check for updates**. The engines also update by themselves, each one checked with a checksum and a test run, with a backup to go back to.
- **Uninstall**: **Settings > Apps > Installed apps > SKPS Hub > Uninstall**. Your downloads stay where they are.

## Privacy

- No account, no ads, and no usage data is sent anywhere.
- SKPS Hub connects only to the sites you download from, to Apple Music and Deezer to find songs and their covers, and to GitHub, Codeberg and VideoLAN to fetch and update its download engines.
- Logins you add for private content are encrypted on your PC with Windows' own protection and never leave it.

## Questions

**Is it really free?**
Yes. Every feature is free, with no ads and no account. If it saves you time, you can [support it](#support-skps).

**Is it open source?**
No. SKPS Hub is free to use, but its code is not public. See the [terms](#terms-and-credits).

**Why does Windows warn me when I open Setup?**
Windows warns about apps that are not code-signed. SKPS Hub is not signed because a certificate costs money every year. Check the [checksum](#check-that-your-copy-is-the-official-one) to be sure your copy is the official one.

**Is there a Mac, iPhone or Android version?**
Not now. SKPS Hub is for Windows. With **iPhone ready**, what you save plays on your iPhone.

**A site stopped working.**
Sites change often. Open **Settings > Check for updates**. If it still fails, [report it](#report-a-problem).

**Can I download anything?**
Download only what you have the right to keep, and follow the rules of the sites you use.

## Report a problem

Open an [issue](https://github.com/skps-dev/skps-hub/issues/new/choose) and pick **Something is not working**. It helps to add the link that failed and the error log (**Settings > Error log**).

## Support SKPS

SKPS Hub is free. If it saves you time, you can support its development:

**[Sponsor SKPS on GitHub](https://github.com/sponsors/skps-dev)**

## Terms and credits

SKPS Hub is free to use, but it is not open source. Copyright © 2026 SKPS, all rights reserved: you may not sell, change, decompile or re-upload it. Download only what you have the right to keep. See the [LICENSE](LICENSE).

SKPS Hub downloads free tools made by other people, and each keeps its own license: [yt-dlp](https://github.com/yt-dlp/yt-dlp), [FFmpeg](https://ffmpeg.org), [gallery-dl](https://codeberg.org/mikf/gallery-dl), [Deno](https://deno.com) and [VLC](https://www.videolan.org). It uses the [Fraunces](https://github.com/undercasetype/Fraunces) and [Inter](https://github.com/rsms/inter) fonts (SIL Open Font License).

<p align="center">Made by SKPS.</p>
