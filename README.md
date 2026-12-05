<p align="center">
  <img src="assets/logo.svg" width="80" alt="">
</p>

<h1 align="center">AdGone</h1>

<p align="center">
  <b>Blocks ads everywhere. Twitch ad breaks replaced with the live stream.</b><br>
  No account · no tracking · runs on your computer
</p>

<p align="center">
  <img src="assets/popup.png" width="320" alt="Toolbar menu: blocked today, blocked in total, ad-free days, Twitch status">
</p>

## Chrome, Edge, Brave, Opera, Vivaldi

The Chrome Web Store version is in review (a few days). Until then you can try the **preview**:

1. **Download** [adgone-chrome-edge-1.77.419.zip](https://raw.githubusercontent.com/interestingcodelol/adgone-releases/main/preview/adgone-chrome-edge-1.77.419.zip) and **unzip it** (right-click → *Extract All*). Put the folder somewhere it can stay, for example *Documents\AdGone*; the browser runs it from there.
2. Open **`chrome://extensions`** (Edge: `edge://extensions`, Brave: `brave://extensions`).
3. Turn on **Developer mode** (top right; in Edge it is on the left).
4. Click **Load unpacked** and pick the unzipped folder (the one with `manifest.json` inside).
5. Click the puzzle icon in the toolbar and **pin AdGone**.

The preview does **not** update itself. When the store version is out, remove the preview (*Remove* on the extensions page) and install from the store link that will appear here.


## Firefox

The signed version is in review at Mozilla. Regular Firefox only installs signed add-ons, so until then the **preview** needs **Firefox Developer Edition** (free, from Mozilla, installs next to normal Firefox):

1. Install [Firefox Developer Edition](https://www.mozilla.org/firefox/developer/) and open it.
2. Type **`about:config`** in the address bar, accept the warning, search **`xpinstall.signatures.required`** and set it to **false** (double-click).
3. **Download** [adgone-firefox-1.77.419-unsigned.xpi](https://raw.githubusercontent.com/interestingcodelol/adgone-releases/main/preview/adgone-firefox-1.77.419-unsigned.xpi) and drag it into the Developer Edition window. Click **Add**, then **Pin to toolbar**.

Once Mozilla signs AdGone, this install updates itself to the signed version with the next release. The setting from step 2 only affects Developer Edition; set it back to *true* if you remove AdGone.


## Before you start

**Turn off other ad blockers** (uBlock Origin, AdBlock, AdGuard, Twitch ad blockers). AdGone already includes uBlock Origin's filtering, and two blockers fight each other.

## What it does

- **Twitch:** when an ad break starts, AdGone keeps playing the live stream from an ad-free source instead. If none is available, the player waits rather than showing the ad.
- **Every other site, YouTube included:** ads, trackers and malware sites blocked with the standard filter lists.
- **One switch per Twitch channel**, if you want to support a streamer with ads.
- **Private:** no account, no telemetry. AdGone only talks to Twitch (for the ad-free stream) and, in Firefox, to the filter-list servers. [Privacy policy](PRIVACY.md).

## Source code and licence

AdGone is built on [uBlock Origin](https://github.com/gorhill/uBlock) and uBlock Origin Lite by Raymond Hill and contributors, and is licensed **GPL-3.0-or-later**. The complete source code for each version is in [`source/`](source/), next to the downloads.

AdGone is not affiliated with Twitch, YouTube, Google, Microsoft, Mozilla or the uBlock Origin project.
