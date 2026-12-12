<p align="center">
  <img src="assets/logo.svg" width="80" alt="">
</p>

<h1 align="center">AdGone</h1>

<p align="center">
  <b>Block ads and keep watching Twitch when an ad-free live source is available.</b><br>
  No account · no tracking · runs on your computer
</p>

<p align="center">
  <img src="assets/popup.png" width="320" alt="Toolbar menu: blocked today, blocked in total, ad-free days, Twitch status">
</p>

## Chrome, Edge, Brave, Opera, Vivaldi

The Chromium **preview** requires manual installation and updates. Opera and Vivaldi have not been verified.

1. **Download** [adgone-chrome-edge-1.77.423.zip](https://raw.githubusercontent.com/interestingcodelol/adgone-releases/main/preview/adgone-chrome-edge-1.77.423.zip) and **unzip it** (right-click → *Extract All*). Put the folder somewhere it can stay, for example *Documents\AdGone*; the browser runs it from there.
2. Open **`chrome://extensions`** (Edge: `edge://extensions`, Brave: `brave://extensions`).
3. Turn on **Developer mode** (top right; in Edge it is on the left).
4. Click **Load unpacked** and pick the unzipped folder (the one with `manifest.json` inside).
5. Click the puzzle icon in the toolbar and **pin AdGone**.

The preview does **not** update itself. When the store version is out, remove the preview (*Remove* on the extensions page) and install from the store link that will appear here.


## Firefox

**[⬇ Download AdGone 1.77.420](https://raw.githubusercontent.com/interestingcodelol/adgone-releases/main/xpi/adgone-1.77.420.xpi)** (signed by Mozilla)

1. Click the download link; Firefox asks to allow the install. Or drag the file into a Firefox window.
2. Click **Add**, then **Pin to toolbar**.

Firefox can automatically install newer compatible signed releases when updates are enabled. In `about:addons`, use the gear menu and **Check for Updates**. Builds older than 1.77.418 need a one-time manual installation. If your current version is newer, keep it.

**Developer Edition preview** · [Unsigned 1.77.423](https://raw.githubusercontent.com/interestingcodelol/adgone-releases/main/preview/adgone-firefox-1.77.423-unsigned.xpi) for existing unsigned development profiles only. Standard Firefox users should use the signed download above.


## Before you start

**Turn off other ad blockers** (uBlock Origin, AdBlock, AdGuard, Twitch ad blockers). AdGone already includes uBlock Origin's filtering, and two blockers fight each other.

## What it does

- **Twitch:** when an ad break starts, AdGone keeps playing the live stream from an ad-free source instead. If none is available, the player waits rather than showing the ad.
- **Every other site, YouTube included:** ads, trackers and malware sites blocked with the standard filter lists.
- **One switch per Twitch channel**, if you want to support a streamer with ads.
- **Privacy** · Diagnostics stay local. Firefox may check for extension and filter-list updates. Twitch playback uses anonymous playlist requests. [Privacy policy](PRIVACY.md).

## Source code and licence

AdGone is built on [uBlock Origin](https://github.com/gorhill/uBlock) and uBlock Origin Lite by Raymond Hill and contributors, and is licensed **GPL-3.0-or-later**. The complete source code for each version is in [`source/`](source/), next to the downloads.

AdGone is not affiliated with Twitch, YouTube, Google, Microsoft, Mozilla or the uBlock Origin project.
